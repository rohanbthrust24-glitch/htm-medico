# Design note: p3-retention (purge and anonymise job framework, P3-05 part)
Status: Draft design note (platform, no business rules invented; periods come from the owning module specs).
Sources: MASTER-PLAN §0.4 P3-05, §8.6; `pdpa-data-inventory.md` (D01, D05, D25); `identity.md` (DEC-15, Q9); `customers-sites-contacts.md` (DEC-28, DEC-29, 8.4); ADR 0013 (scheduler, lease, outbox).

## 1. What it is
`apps/api/internal/platform/retention`. A module registers a `Policy`. The scheduler event `retention.run_due` only queues one run per policy; a background `Runner`, single-active under a lease, works on queued runs in bounded batches and slices. The framework knows nothing about tables, columns or periods.

## 2. Policy
| Field | Meaning |
|---|---|
| `Name` | `[a-z][a-z0-9_]{0,63}`, unique, for example `identity_session_ip` |
| `DataClass` | inventory id, `D05` |
| `Action` | `anonymise` or `purge` |
| `BatchSize` | 1..5000; size so one `Apply` holds locks for milliseconds |
| `MaxBatchDuration` | default 5 s, cap 30 s; context deadline for Find plus Apply; exceeding it counts as a failed batch with kind `timeout` |
| `MaxRunDuration` | one slice, default 5 min; on expiry the slice ends `partial`, the other policies get their turn, and a queued continuation resumes from the checkpoint |
| `Pause` | default 200 ms slept between batches (bounded load) |
| `Find(ctx, FindParams{Now, After, Limit})` | read-only; ids strictly ascending and greater than `After` (keyset on the primary key), at most `Limit`; always `LIMIT` |
| `Apply(ctx, tx, now, batch) (Applied, error)` | changes only `batch` (and its dependent rows) through `tx`; re-checks eligibility in its own `WHERE`; repeatable; returns `Applied{Rows, ChildRows}` |

```go
Find  func(ctx context.Context, p retention.FindParams) ([]ids.ID, error)
Apply func(ctx context.Context, tx retention.Tx, now time.Time, batch []ids.ID) (retention.Applied, error)
```
**Transaction rule.** The framework opens one transaction per batch, passes it as `tx` and commits the checkpoint (cursor and counters) with the changed rows. `tx` is a guard around the transaction, not a `*sql.Tx`: it has no Commit or Rollback, and it refuses everything except a single `SELECT`, `INSERT`, `UPDATE`, `DELETE` or `WITH` statement (DDL and `COMMIT` would commit rows without their checkpoint). Comments and letter case are understood; version comments (`/*! */`) and text after a semicolon are refused. It also refuses what a rollback cannot undo or what leaves the database: `INTO OUTFILE`, `INTO DUMPFILE`, `LOAD_FILE`, `GET_LOCK`, `RELEASE_LOCK` and `RELEASE_ALL_LOCKS` (outside string literals and comments; the function names also in backticks, because MySQL calls them that way). Prepared statements are always refused (`PrepareContext` exists only for sqlc's interface): one still executing when `Apply` returns could not be stopped or counted. A refusal rolls the batch back and ends the run with kind `statement_refused`, even if the policy ignores the error. `tx` fits every sqlc package (`customersdb.New(tx)`; the generated `WithTx` wants a `*sql.Tx` and is not needed), `outbox.Writer.Add` and `audit.Writer.Append`.
**End of use.** `tx` stops working the moment `Apply` returns, so a goroutine left behind cannot change rows before the COMMIT; the checkpoint is written outside the guard. If a statement is still running or a `*sql.Rows` from `tx.QueryContext` is still open at that moment, the batch is rolled back and the run ends with kind `apply_unfinished`. Limitation: `database/sql` does not show an unscanned `*sql.Row`; if it blocks the checkpoint, the run ends `store_failed` (also rolled back).
**Review point.** One way out remains that the framework cannot see: a `*sql.DB` (or a store built on one) captured by the `Apply` closure. Statements sent through it survive a rollback and are not counted. Every review of a policy checks that `Apply` uses only `tx`.
**Work outside MySQL** (files in S3, the Meilisearch index, Qdrant, caches) must not be done in `Apply`: it cannot be rolled back, and it would hold row locks during a network call. Write an outbox event in `tx`; its idempotent consumer does the external work after the commit.
**Counts.** `Rows` is at most `len(batch)`. Dependent rows of other tables go into `ChildRows`. A `Rows` above the batch size, or a negative count, rolls the batch back and ends the run (`bad_apply`).

**Cutoff.** Policies compute it with `retention.Cutoff(now, months)` and compare with `<`. It counts calendar months back and clamps to the last day of the target month; `time.AddDate` rolls over at month end and would erase early. It uses the earlier of the UTC and the Singapore calendar result, so nothing is due early by either (up to three days later around month ends). `months` below 1 makes nothing due.

The retention period is the module's configuration, read inside `Find`/`Apply` (no hard-coded period, customers spec 8.4). `Find` returns ids only: the framework never sees personal data.

## 3. Runner behaviour
1. **Trigger.** `Runner.Handle` (queue consumer) decodes the event and inserts one `queued` row per enabled policy, then returns. It never calls Find or Apply, so it fits the consumer's 30 s handler timeout. It is idempotent on (policy, slot): a redelivery queues nothing. A policy that still has an open run is left alone (runs do not pile up). A store error is returned so the queue redelivers; a malformed event is permanent.
   **Schedule (decided by the owner on 23/12/2026): daily at 03:00 Singapore time, which is 19:00 UTC the day before.** The scheduler only knows UTC multiples of an interval, so `retention.Job()` triggers every hour and the consumer maps each trigger to the latest 03:00. The trigger at 03:00 queues the run; the other 23 find it queued and do nothing. If the scheduler was down at 03:00, the first trigger afterwards makes the run up, during the day if need be; a trigger more than 5 minutes ahead of the runner's clock is an error and is retried, so a fast scheduler clock cannot start the next day's run early; the same happens on the first start of a new installation.
2. **Background work.** `Runner.Start` waits `StartDelay` (1 min), then holds the `retention` lease and polls every 30 s. Each round gives every policy one slice, in name order, until nothing is queued. The lease is required: without it a live run could be mistaken for a crashed one.
3. **Slices.** A slice ends at `MaxRunDuration`. Its final status, its audit record and the queued continuation (`attempt` + 1, `cursor_id`, `resumed_from`, failed-batch count) are one transaction. A slice that made no progress ends `failed` (`timeout`) instead of queueing itself forever.
4. **Batch.** Hold check, Find, then one transaction: lock the run row (it must still be `running`, else `not_owner` and the runner stops), Apply, checkpoint, commit; then pause. A cancelled or timed-out batch, a lost lease or a dead process rolls everything back, so rows changed and rows recorded never differ. After a broken connection the server side of the batch is killed, because MySQL would otherwise finish waiting for a lock first.
   **Ambiguous commit.** If the connection breaks during COMMIT, the checkpoint is read back: moved means committed, not moved means rolled back (`store_failed`). If it cannot be read, the run ends `commit_unknown` and its result and log line say `count_uncertain`; the row in MySQL is exact in any case, because it committed with the data or not at all.
5. **Failed batch.** A page that fails for a reason of its own (data error, timeout, panic) is stepped over so it cannot block the rows behind it (log line `retention page stepped over` with policy, error kind and size), and the run goes on, but it ends `failed` (never `succeeded`, also across slices) and alerts. The next scheduled run starts from the beginning and tries the page again. A lost connection ends the run at once, and so does the 100th failed page of a slot. A Find error, or a page that is not strictly ascending after the cursor (`bad_find`), ends the run: there is no safe next position. Limitation: the whole page is stepped over, so good rows in it also wait until the cause is fixed.
6. **Recovery.** Before each round, under the lease, the runner settles the open rows of **every** policy, also disabled and unregistered ones, without calling Find or Apply. A `running` row belongs to a dead process, or its final write failed: it is closed `aborted`/`crashed`, audited and counted. If its policy is enabled it is continued at its checkpoint (not when it crashed before the first one, so it cannot crash the worker in a loop). `queued` rows of a policy that is not enabled are cancelled (`skipped`, reason `disabled` or `unregistered`), so enabling it again starts from the beginning.
7. **Shutdown or lost lease** ends the run `aborted` with a continuation. This counts as a failure.
8. **Dry run** (the default, §4): Find runs, counts and the cursor advances, `Apply` is never called. It never updates the last-success gauge. A continuation queued in dry run restarts from the beginning, without its error count, when the policy is live by then.
9. Panics in Find, Apply and the hold check are recovered.
10. `RunAll` queues and works in the calling goroutine. It is for tests and manual runs, never for a queue handler.

## 4. Configuration (kill switch, going live)
Read by `retention.ConfigFromEnv(os.Getenv)`; comma-separated policy names. **Every policy is report-only (a dry run) until it is switched on by its exact name.** Decided by the owner on 23/12/2026: at go-live every policy is report-only and `HTM_MEDICO_RETENTION_LIVE` is not set; the DPO switches real deletion on, one policy at a time. Names that match no registered policy are rejected at `NewRunner`.
- `HTM_MEDICO_RETENTION_LIVE=name1,name2` policies that really change data. `*` is rejected: each policy is switched on by itself, on the DPO's instruction. If this setting is missing, its variable name is misspelt or another separator is used, nothing is deleted; a misspelt policy name stops the runner at startup (tested).
- `HTM_MEDICO_RETENTION_DISABLED=name1` or `*` never runs these; wins over `LIVE`. **A misspelt variable name is ignored here, so the policy keeps running, and a live one keeps deleting** (a misspelt policy name stops the runner at startup). After using the switch and restarting, the operator checks `htm_medico_retention_policy_live`: a disabled policy has no series; if it still shows 0 or 1, the switch did not work.
`HTM_MEDICO_RETENTION_DRY_RUN` of the first draft no longer exists (not listed in `LIVE` means dry run). These variables are read by the retention package itself; deployment (Terraform/SSM) adds them to the worker task when wiring.

## 5. Legal hold
`HoldChecker.Held(ctx, policy, dataClass) (bool, error)`, required in `NewRunner`. There is no default: running without hold protection means passing `retention.NoHold{}`, visible in review. It is asked before **every** batch: a hold ends the run `skipped` (`legal_hold`); an error, timeout (5 s) or panic ends it `failed` (`hold_check_failed`). At most the batch already in progress completes after a hold is set. A held run is not continued; the next slot asks again.
The check is per policy. A hold on one subject is the owning module's job: its `Find` must exclude held subjects. **Decided by the owner on 23/12/2026: the DPO places and lifts holds.** Where a hold is recorded is still open (§11).

## 6. Run state, audit, metrics
**Decision (2026-12-22): `retention_run` is mutable job state; `audit_log` is the immutable evidence.** The alternative was a mutable checkpoint table plus an insert-only run log. It needs a second table and a second write for each run and still depends on the audit chain for tamper evidence, so the simpler option was chosen. What prevents rewriting finished runs:
- Every UPDATE names the open status it expects (`queued` or `running`); a finished row matches none of them. There is no DELETE. A test scans the queries for both.
- The audit entry is written in the same transaction as the final status and holds the full outcome (policy, slot, attempt, data class, action, dry run, status, skip reason, counters, error kind, start and end). It stands without the row, and a row changed by hand no longer matches it.
- Limit: MySQL grants cannot restrict UPDATE by row status, so direct SQL with the application account could still change a finished row. The hash-chained `audit_log` reveals that.

Required grants for the application account: `retention_run` SELECT, INSERT, UPDATE, **no DELETE**; `audit_log` SELECT, INSERT only; `audit_chain_head` SELECT, UPDATE (its only row is inserted by migration 0113; same as `docs/runbooks/mysql.md` §10).

**The application account must not have the global `FILE` privilege** (`SELECT ... INTO OUTFILE`, `LOAD_FILE`). The guard refuses these in a policy, but the privilege is the real barrier, also for every other module. Check with `SHOW GRANTS`.

Table `retention_run` (migration 0330): one row per policy, slot and attempt. Status `queued|running|succeeded|partial|failed|aborted|skipped`. No personal data: `error_kind` is a closed set (`find_failed apply_failed bad_find timeout hold_check_failed store_failed panic crashed cancelled bad_apply statement_refused apply_unfinished commit_unknown`; `not_owner` appears only in the log) and error text from a policy is never stored or logged. `error_count` includes failed pages of the attempts a row continues. `child_rows` counts dependent rows; `reported_rows` holds the impossible number of a `bad_apply` batch. Times are truncated to milliseconds, so the row and its audit entry agree exactly.
Audit entry: actor `system`, action `retention.run.finished`, entity `retention_run`.

Metrics (disabled policies have only the failure series):
- `htm_medico_retention_rows_total{policy,action}` action is `anonymise`, `purge` or `dry_run`.
- `htm_medico_retention_last_success_timestamp_seconds{policy}` end of the last successful real run, **seeded from the store at start**, so restarts do not hide an overdue policy. Without any success: the policy's first live slot; never live: process start. `NewRunner` fails if it cannot read this.
- `htm_medico_retention_policy_live{policy}` 1 = the policy changes data, 0 = dry run. Lets the stale alert apply to live policies only.
- `htm_medico_retention_failures_total{policy}` one per run that ended `failed` or `aborted` (shutdown, lost lease, crash), per hold after a failed batch, and per outage in which run state could not be read or written. The series exists at 0 from `NewRunner`, and `StartDelay` keeps it there for the first scrapes (15 s interval), because `increase()` does not see a series that is born at 1.
- A trigger event that cannot be stored is not counted here: the queue retries it and then dead-letters it, which has its own metrics.

## 7. Wiring (owner of `cmd/` and `internal/routes`; not done in this slice)
```go
reg := retention.NewRegistry()
// each module: for _, p := range identity.RetentionPolicies(deps) { must(reg.Register(p)) }
m, err := retention.NewMetrics(metricsRegistry)
runner, err := retention.NewRunner(retention.Options{Registry: reg, Store: &retention.SQLStore{DB: db, Audit: auditWriter},
    Config: retention.ConfigFromEnv(os.Getenv), Clock: clk, Log: log, Metrics: m,
    Holds: holds, // the legal-hold source; retention.NoHold{} only as a recorded owner decision
    Lease: lease, LockName: scheduler.LockName(env, retention.LeaseName)})
// scheduler:      Jobs = append(Jobs, retention.Job())
// queue consumer: Topics = the topic of retention.JobEventType, Handler = runner.Handle   (only queues runs)
// background:     go runner.Start(ctx)                                                    (does the work)
```
Both the consumer and `Start` must be wired: without `Start` runs stay `queued` and the stale alert fires. `Start` holds one database connection while it owns the lease.

## 8. How identity and customers register (their files are not touched here; their owners add these)
Each module adds a `retention.go` exposing `RetentionPolicies(...) []retention.Policy`, with SQL in its own `queries/<module>` (sqlc) and the period from its own config.
- identity, session network data (DEC-15, D05, D25): `identity_session_ip`, `anonymise`, `Find` = `sessions WHERE created_at < now-12 months AND (client_ip_enc IS NOT NULL OR user_agent <> '') AND id > ? ORDER BY id LIMIT ?`; `Apply` = `UPDATE sessions SET client_ip_enc = NULL, user_agent = '' WHERE id IN (...) AND created_at < ?`. The login-audit IP/user agent is covered the same way if the audit design stores them in a separable column; `audit_log` rows themselves are never edited (append-only chain).
- identity, expired sessions and tokens (Q9): `identity_expired_credentials`, `purge`, on `ix_sess_expiry` (`absolute_expires_at < now`) and the expired `user_tokens`/`refresh_tokens`, one policy per table.
- identity, deactivated users: only after the owner confirms the [PROPOSED] 12 months; `anonymise`.
- customers, contacts (DEC-28, D01): `customers_contact_inactive`, `anonymise`, `Find` = Q17 (`contacts WHERE active=0 AND deactivated_at < ? AND anonymised_at IS NULL AND id > ? ORDER BY id LIMIT ?`, index `ix_contacts_inactive`); `Apply` = the contact's existing anonymise transaction for each id (overwrite `contact_pii`, set `anonymised_at`), guarded by `WHERE active=0 AND anonymised_at IS NULL` so a reactivated contact is left alone; emits `contact.anonymised.v1` through the outbox in that transaction. Customer and site records are kept (DEC-29): no policy.
Every policy needs a test using a fake clock and a real MySQL row set, and its `DataClass` must exist in the inventory.

## 9. Alert rules
`HtmMedicoRetentionFailing` and `HtmMedicoRetentionStale` live in `infra/observability/prometheus/rules/htm-medico-alerts.yml` (tests beside them, runbook `docs/runbooks/retention.md`). They depend on the names, labels and zero initialisation in §6.
The stale rule applies to live policies only:
```
(time() - max by (env, policy) (htm_medico_retention_last_success_timestamp_seconds{env=~"uat|prod"}) > 2 * 86400)
  and on (env, policy) (max by (env, policy) (htm_medico_retention_policy_live) == 1)
```
Disabled policies have no last-success or live series, so they never alert as stale; a crashed run of theirs still counts as a failure.

## 10. Generated code
`apps/api/sqlc.yaml` has the `retention` block; `SQLStore` uses `gen/retentiondb`. The event contract is `contracts/events/retention.run_due.v1.json`.

## 11. Owner decisions
Decided on 23/12/2026:
1. The run is daily at 03:00 Singapore time (§3).
2. At go-live every policy is report-only; no policy is live (§4).
3. The DPO places and lifts legal holds (§5) and switches real deletion on (§4).

Still open:
1. Where holds are recorded and how the DPO sets them. Until then only `NoHold{}` exists. Report-only runs change nothing, but this must be settled before the first policy goes live.
2. How a DPO instruction to switch a policy on is recorded. The setting is a deployment variable, so somebody else applies it.
3. Retention of `retention_run` rows themselves (no personal data; kept until decided).
4. Retention periods for the OPEN rows in the inventory (D06, D09 to D15, D17, D19, D20): policies are written only after the owner decides each period.
5. Inventory section 4 names the table `retention_job_run`; it is `retention_run`. The inventory should be updated by its owner.
