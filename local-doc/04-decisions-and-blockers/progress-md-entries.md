# PROGRESS.md entries kept here (CLAUDE.md: never change `docs/`)

On 28/12/2026 my own edits to `docs/plan/PROGRESS.md` were reverted (the file now equals `integration` 389e03d).
Their content is kept below, so the lead or owner can put it into PROGRESS.md themselves. Nobody else's lines were in
the diff (3 hunks, all from this branch).

## What PROGRESS.md should say (to be entered by someone allowed to edit docs/)
- P5-02b: IN PROGRESS (Rohan Singh, 28/12/2026), catalogue part only on `feat/P5-02c-stock-codes`: migrations 0600,
  0601 and 0602 (imports). Warehouses, lots, balances, ledger and the rest still TODO and still wait for action 94.
- P5-02c: IN PROGRESS (Rohan Singh, 28/12/2026): stock codes (12 routes incl. import), worker jobs, picture purpose,
  Settings > Stock codes screen and import page. Not done: picture upload UI, warehouses, lots, levels, staff names.
- Owner action 98 (lead or owner, before the merge of `feat/P5-02c-stock-codes`): P5-02b says owner action 94 comes
  before the first inventory migration. Action 94 is about receipt notes in the ledger; the branch adds only the
  catalogue and its imports, which hold no notes. May the catalogue go first? Also: cabinet type of a cabinet stock code
  (AED module owns the list; inventory never calls the AED module, S2) is kept as checked text (60) until decided. And:
  the owner allocation (Rohan: AED, cabinets, spare parts, stock codes) differs from `WORK-LANES.md` (inventory: lane C).
- Work in flight: `feat/P5-02c-stock-codes` (Rohan Singh, not pushed yet); needs one other developer's OK in a pull
  request (migrations, infra file).

## The reverted diff, verbatim
```diff
diff --git a/docs/plan/PROGRESS.md b/docs/plan/PROGRESS.md
index 8c931d4..4f5e048 100644
--- a/docs/plan/PROGRESS.md
+++ b/docs/plan/PROGRESS.md
@@ -140,8 +140,8 @@ Open tasks come first, in the order in which each lane should take them. A task
 | --- | --- | --- | --- |
 | P5-01 | Spec inventory | DONE (23/12/2026) | approved by the project owner |
 | P5-02a | Contract: stock codes, warehouses, balances, movements, reservations, adjustments, imports, permissions, events (lane A) | DONE (24/12/2026) | P5-01, P4b-02a. 49 operations, 6 events, with DEC-12 to DEC-26. In `integration` since 24/12/2026 by decision of the owner, after AI review; no second person has approved it. Its open points stand in the follow-ups of this file |
-| P5-02b | Database: catalogue, warehouses, lots, balances, partitioned ledger, adjustments, reservations, levels, checkpoints, imports, sequences | TODO | P5-02a; CONTRACT-OPEN (inventory part), **owner action 94 before the first migration** |
-| P5-02c | Backend: stock codes, warehouses, lots, levels, stock-code import | TODO | P5-02b, audit log, P1-04, P3-02 files (pictures) |
+| P5-02b | Database: catalogue, warehouses, lots, balances, partitioned ledger, adjustments, reservations, levels, checkpoints, imports, sequences | IN PROGRESS (Rohan Singh, 28/12/2026): catalogue part only, on `feat/P5-02c-stock-codes` | P5-02a; CONTRACT-OPEN (inventory part), **owner action 94 before the first migration**. Catalogue part done: `0600_stock_items`, `0601_seed_stock_item_permissions` (owner action 98: may it go first?). Warehouses, lots, balances, ledger and the rest still TODO and still wait for action 94 |
+| P5-02c | Backend: stock codes, warehouses, lots, levels, stock-code import | IN PROGRESS (Rohan Singh, 28/12/2026), `feat/P5-02c-stock-codes` | P5-02b, audit log, P1-04, P3-02 files (pictures). Done: `internal/inventory` (module.go `Items`: ItemsByID, ItemByCode, MarkItemUsed), 7 routes: list, summary, get (levels empty until levels exist), create, patch, deactivate, reactivate; screen Settings > Stock codes (`apps/web/src/features/inventory`). Tests: domain unit, 3 integration tests on MySQL (flow, negative authorisation, concurrent create), 13 web tests. Not done: stock-code import, pictures (no file purpose is registered yet: a picture is refused with 422), warehouses, lots, levels, staff names in `createdBy`. `make verify` not run (golangci-lint not installed here); `make verify-fast`, migrate-lint, contract test, web lint, typecheck and tests green |
 | P5-02d | Backend: ledger, receive, issue, transfer, reserve, export, reconciliation job, module interface | TODO | P5-02c; owner action 93 |
 | P5-02e | Backend: adjustments with approval, opening-balance import | TODO | P5-02d, P3-04b; owner action 95 |
 | P5-02f | Backend: AED module uses the warehouse list and stock codes; report of codes that match nothing | TODO | P5-02c, P4b-02f |
@@ -266,6 +266,7 @@ The review of 21/12/2026 found eight defects in the safety hooks. They were fixe
 95. Inventory, opening count: the approved count could not be posted and was cancelled. May the same file be loaded again, although DEC-14 allows one count per stockroom? Recommended: yes, because nothing was counted.
 96. AEDs: may a technician or salesperson who has left be named for work done in the past? The draft accepts only active staff. Recommended: yes, for dates before the person left.
 97. Shared branch: should changes to the safety checks themselves (`.claude/**`, `Makefile`, `.golangci.yml`, `.gitleaks*`) also need the OK of one other developer before `integration`? Recommended: yes, because they decide what everybody else may do.
+98. Inventory, **lead or owner, before the merge of `feat/P5-02c-stock-codes`:** P5-02b says owner action 94 comes before the first inventory migration. Action 94 is about receipt notes in the ledger; the branch adds only the catalogue (`stock_items`) and its permissions, which hold no notes. May the catalogue go first? Also: the cabinet type of a cabinet stock code is "a value from the cabinet type list", which the AED module owns (`asset_lookups`), while inventory never calls the AED module (S2). The branch keeps it as checked text (60) until that is decided. And: the new owner allocation (Rohan: AED, cabinets, spare parts, stock codes) differs from the lanes in `WORK-LANES.md` (inventory in lane C).
 
 ## Later phases (task lists in MASTER-PLAN §0.4)
 P1 Platform skeleton, P2 Identity, P3 Shared mechanics, P4a Customers/sites/contacts (release 1), P4b AED register, P5 Inventory, P5.5 Procurement, P6 Service/SLA/helpdesk, P7 Contracts/billing, P7.5 Reports, P8 Partner platform, P8.5 Omnichannel AI intake, P9 Telemetry, P10 Hardening, P11 SAP.
@@ -311,7 +312,9 @@ Older entries describe the state on their day. The tables above are the current
 - 2026-12-21: Plan approved by owner. Archive branch and work branch created, plan and this tracker saved in repo.
 
 ## Work in flight
-Nothing. On 24/12/2026 all finished branches were joined in `integration`, except `feat/P3-05b-pdf-worker` (see its row). Results of the checks: message of the merge commit.
+- `feat/P5-02c-stock-codes` (Rohan Singh, 28/12/2026, not pushed yet): stock-code catalogue, backend and Settings screen; see rows P5-02b and P5-02c and owner action 98. Needs the OK of one other developer in a pull request (migrations). Next: stock-code import, then the AED register core (P4b-02c).
+
+Before 28/12/2026: nothing. On 24/12/2026 all finished branches were joined in `integration`, except `feat/P3-05b-pdf-worker` (see its row). Results of the checks: message of the merge commit.
 
 ## Follow-ups from the reviews (23/12/2026)
 Small points, none blocks a task. The lane that owns the files takes them with its next change.
```
