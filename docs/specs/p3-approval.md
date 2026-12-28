# P3-04 Generic approval service (design note)

Status: draft for lane A review. Not a module spec: it implements the cross-cutting rule of MASTER-PLAN section 8.7
(second-person approval for contracts, quotations, stock adjustments, invoices, credit notes, refunds). The document
modules decide where to call it. No HTTP routes yet. Code: `apps/api/internal/approval` (domain, service).

## Model (migrations 0320 to 0326, one table each)
- `approval_policies` (document_type, version, effective_from, expire_after_hrs) + `approval_policy_rules`
  (dimension `value|discount`, `min_amount` DECIMAL(19,4), `required_approvals` 1..5, `approver_permission`). `min_amount` is an
  amount for `value` and a percentage from 0 to 100 for `discount`.
  Immutable: a change inserts version N+1 (guarded by UNIQUE(document_type, version)); nothing updates or deletes
  these rows. A version applies to new requests once `effective_from` has passed. Publishing needs `approval.policy.manage`
  and is audited (`approval.policy.created`).
- `approval_requests`: pending|approved|rejected|cancelled|expired, with `creator_id`, `requester_id`, `amount` and
  `discount_percent` DECIMAL(7,4). `policy_version`, `required_approvals` (the total) and one `approval_request_requirements` row
  per approver permission (permission, count) are copied at creation, so a later policy change never alters a request.
  `open_key` (generated, 1 while pending or approved) with a unique key gives at most one live request per document.
- `approval_document_barred` (document_type, document_id, user_id): everybody who created, submitted or changed the document.
  Insert-only and kept per document, so the bar holds however an earlier request ended.
- `approval_document_locks` (document_type, document_id): holds no data. `SubmitTx` and `DocumentChangedTx` lock the row first, so
  they run one after the other for a document, also when it has no live request.
- `approval_decisions`: append-only, UNIQUE(request_id, approver_id), UNIQUE(request_id, decision_no). `decision_no` is assigned
  under the request row lock and is the history order. `eligible_mask` records which requirements the approver could satisfy. No UPDATE or DELETE query exists
  (`appendonly_test.go` scans `queries/approval`, also for REPLACE and ON DUPLICATE KEY UPDATE). Recommended extra hardening in
  infra: the application DB user gets INSERT and SELECT only on this table and on `approval_document_barred` (sqlc cannot parse triggers, so no trigger is used).

## Rules
- Evaluation: a rule matches when the measured amount (document value, or discount percentage for a discount rule) is >= `min_amount`.
  Matching rules combine per approver role, meaning per `approver_permission`: the highest number within one role, added across
  roles (decision 4). Two rules may share a limit when they name different roles.
  `ErrNotRequired`: a policy is in force and no rule matches; only then may the document proceed. `ErrNoPolicy`: no policy is
  in force; callers must treat the document as blocked.
- One person never satisfies two requirements: approvers are distinct over the whole request. When someone holds several
  permissions the service assigns approvers by bipartite matching, so the order of approvals does not matter. An approval
  that cannot fill an open requirement is refused with `ErrNotNeeded`; that person can still reject.
- Approver must hold the permission of at least one snapshotted requirement (`PermissionChecker`, implemented by identity; this module never imports it).
  Permissions, not role names, e.g. `approval.invoice.approve`. The document's creator and its
  submitter can neither approve nor reject, whoever did what; one decision per approver.
- The same holds for everybody who created, submitted or changed the document earlier, after a withdrawal, an expiry, a
  rejection, a change or a drop below the limits alike. `SubmitTx` and `DocumentChangedTx` record them, also when they return
  `ErrNotRequired` or `ErrNotSubmitted`, so the caller must commit on those two.
- `ErrNotEnoughApprovers`: too few people hold the permissions once the barred ones are left out (one person counts once), so
  the request could never be approved. The submission or change is refused and rolled back; it works once somebody independent
  holds the permission. People who lose a permission after the submission are not foreseen: see question 9.
- `DiscountPercent` is required; send `0` for no discount. An empty value is refused.
- Reject by any one authorised approver is final. Approve needs `required_approvals` distinct approvers.
- Expiry: approve and reject are refused with `ErrExpired` at or after `expires_at`, checked in Go, in the guarded UPDATE and
  again after the row lock is held.
- Concurrency: `UPDATE approval_requests SET ... WHERE id=? AND status='pending' AND version=?`; 0 rows means conflict and the
  decider re-reads (up to 10 times): `ErrNotPending` if the request became final, `ErrConcurrentUpdate` (retryable) if it is
  still pending after the last attempt. The guarded update runs before the decision insert so racing deciders queue on the
  row lock. Exactly one transition produces a final status and exactly one final event.
- **Document change (`DocumentChangedTx`)**: the document module calls it, in the transaction that changes the document, for every
  change after submission. It locks the live request, cancels it even when approved (event `cause` `document_changed`) and
  creates a new request without decisions under the policy in force now. Outcomes: the new request; `ErrNotRequired`
  (cancelled, the changed document is below every limit); `ErrNotSubmitted` (no live request: the change is recorded, and a
  request past its expiry that was not swept yet is closed as expired). A decision that
  commits first is cancelled with the request; a later one gets `ErrNotPending`. If the transaction rolls back, both the document
  and its approval stay as they were. `SubmitTx` on a document with a live request returns `ErrOpenRequestExists`, also when
  the new values are below every limit, so a change cannot slip past it.
- **Stale events**: `approval.approved` can arrive after the change that cancelled it. The document module stores the id of the
  current request and ignores events for any other request id.
- Cancel (withdraw): requester only, pending only. `ExpireDue` (scheduled job, to be wired by the worker owner) expires up to `limit`
  requests, continues past a failing row, returns all errors joined, and tries at most `limit + 100` rows per run.
- A pending request that is past its expiry but not yet swept does not block a new submission: `SubmitTx` expires it (status,
  event, audit) in the same transaction and then creates the new request.
- `approver_permission` must be `approval.<doctype>.approve` with a known document type. It may name another document type than
  the policy's own.
- **Rule for callers: lock the document row first.** `SubmitTx` and `DocumentChangedTx` join the document module's transaction;
  there is no variant without one. In that transaction the module first locks its document row (`SELECT ... FOR UPDATE`, or an
  UPDATE guarded by the version) and reads amount, discount and creator under that lock, never before. Otherwise a colleague's
  change can commit in between, and the document ends up with an approval for its old values. The service cannot detect this.
  Its own lock only guarantees that a submission sees who changed the document.
  1. `db.WithTx`; allocate numbers if needed.
  2. Lock and read the document row; check its status; write the change.
  3. Call `SubmitTx` or `DocumentChangedTx` with the values the row has now.
  4. Store the request id; write the module's audit entry last.
  Each document module needs a test with a change and a submission in both orders, like `TestChangeAndSubmissionInBothOrders`.
- Lock order: numbers, document row, approval, audit (`p3-shared-mechanics.md` section 1). Run both
  `SubmitTx` and `DocumentChangedTx` inside `db.WithTx`, which repeats the transaction after a deadlock.

## Who may read
`CreatorID` is required and comes from the document module's own table; a missing id is refused. Every public read takes the
actor. `RequesterID`, `ApproverID` and every actor argument come from the session, never from the
request body.
- `Get`, `Decisions`: the requester, a holder of any requirement's permission, or `approval.request.read`.
- `EffectivePolicy`, `PolicyVersion`: a holder of any permission named in the policy, `approval.policy.read` or
  `approval.policy.manage`.
Everyone else gets `ErrForbidden`. `Decide` checks the permission before the state, so a person without it never learns that a
request is final or expired. Routes on one request pass errors through `approval.ConcealForbidden`, which turns `ErrForbidden`
into `ErrNotFound`: "not yours" and "does not exist" get the same answer.

## Reason codes: fixed list, no free text
The decision history, the audit log and events are append-only, so a free value could leave personal data there for good.
`ValidReasonCode` accepts only this list [PROPOSED]; the event schemas carry the same enums. An empty code means no reason given.

| decision | codes |
| --- | --- |
| approve | `within_policy`, `exception_accepted` |
| reject | `over_budget`, `price_too_high`, `incorrect_details`, `missing_documents`, `not_justified`, `duplicate`, `other` |

Adding a code is an additive schema change. If the product later needs comments, add an encrypted column using
`crypto.FieldCipher` (AAD = request id) in a new migration; never plain text, never in events or audit.

## Money
DECIMAL strings end to end. `domain.Decimal` is a scaled big.Int (4 fraction digits), no float, rejects signs, exponents,
more than 4 fraction digits, more than 15 integer digits. Percentages use the same type (`ParsePercent`, 0 to 100): `12.5` is
12.5 percent, not `0.125`. The module cannot detect a caller that sends a fraction.

## Events (outbox) and audit
Ids and codes only. Audit entries (same transaction): `approval.policy.created`, `approval.request.created`,
`approval.request.approve|reject|cancelled|expired`. The policy entry holds every rule with its threshold.

Schemas: `contracts/events/approval.{requested,approved,rejected,cancelled,expired}.v1.json`, aggregate_type `approval_request`,
aggregate id = request id. `approval.requested` lists every requirement (permission and count) and the
creator; `approval.cancelled` carries a `cause`: `withdrawn` or `document_changed`. Every closing transition emits exactly
one event, in the same transaction as the status change. `TestEventsMatchTheirSchemas` compares the stored payloads with them.

## Owner decisions (23/12/2026)
1. The creator of a document can never approve it, also when a colleague submitted it. Neither can the submitter.
2. A change to the document after submission cancels the approval and it starts again.
3. Discount limits are percentages.
4. When several rules match: the highest number of approvers within one approver role, added across roles. One person counts
   once. Example: 1000 -> 1 and 10000 -> 2 of role A plus 10000 -> 1 of role B ask for 3 people at 20000.

How the code reads them, where the decision leaves room:
- "Can never approve" also covers rejecting.
- After a change, the person who made the change is the new submitter, and earlier submitters stay barred as well, for the life
  of the document. There is no way to lift the bar.
- People who approved the old content may decide again on the new one.

## Owner decisions still needed
The code uses the behaviour described under "today" until the owner decides. Numbers continue the earlier list.
5. Is one rejection final? Today yes: any eligible approver ends the request and the requester must submit again.
   Recommendation: keep; it is simple and leaves a clear history.
6. Is a maximum of 5 approvers per rule enough? Today the code and a database check enforce 5. Recommendation: keep.
7. Who can cancel a request? Today only the requester. If the requester is away, the document stays blocked until the request
   expires or is rejected, and a policy without an expiry never releases it. Recommendation: keep requester only, and require
   an expiry on every policy.
8. Which policy applies when several are in force? Today the highest version whose `effective_from` has passed, even if an older
   version has a later `effective_from`. Backdating is accepted and affects new requests only. Recommendation: keep highest version
   wins, and refuse an `effective_from` in the past.
9. Does an approval still count after the approver loses the permission? Today yes: it was valid when given and history is not
   rewritten. Recommendation: keep; for a compromised or dismissed approver, reject or cancel the open requests by hand.
10. Are the reason codes above [PROPOSED] right, and must a rejection carry one? Today it may be empty. Recommendation: require one on reject.
11. Which approver roles exist? Today a role is a permission `approval.<doctype>.approve`, so two roles on one document type, for
   example manager and director for invoices, can only be told apart by borrowing another document type's permission.
   Recommendation: name the roles, then add a level to the permission, for example `approval.invoice.approve_senior`.
12. Are people who edit a draft before its first submission also barred from approving it? Today no: the module reports only the
   creator, the submitter and whoever changes the document after a submission. Recommendation: keep no.

## Wiring still needed by others
- Permissions: migration 0114 (identity lane) adds `approval.policy.manage`, `approval.policy.read` and `approval.request.read` and
  grants them to the administrator role only. It adds no approver permission: each document module seeds its own
  `approval.<doctype>.approve` and grants it to roles. Until then every submission that needs approval gets
  `ErrNotEnoughApprovers`.
- Identity provides `approval.Deps.Perms`: `HasPermission`, and `PermissionHolders(ctx, tx, permission, limit)`, which lists active users
  holding a permission and reads through the given transaction. Neither exists yet.
- `approval.New(approval.Deps{DB, Tx: *db.DB, Perms, Audit: *audit.Writer, Events: *outbox.Writer, Clock})` in main.
- Spec gate: document owners must approve the default thresholds; none are seeded by this task.
