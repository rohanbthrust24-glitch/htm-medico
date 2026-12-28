# Runbook: retention jobs (purge and anonymise)

Status: Draft v0 · Owner: [OPS OWNER] · Plan: P3-05, design note `docs/specs/p3-retention.md`, PDPA inventory `docs/specs/pdpa-data-inventory.md`.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. As of this draft nothing below is verified on real hosts except where a line says [VERIFIED]. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and topology
A daily event queues one run per enabled policy. A background runner (one active, under a lease) works through them in small batches, in slices of at most 5 minutes: a slice that runs out of time ends `partial` and queues its continuation. Each slice is one `retention_run` row (mutable job state) plus one `audit_log` entry when it ends (the evidence). A failed or missing run means personal data may be kept past its period: treat it as a compliance issue, not housekeeping. The run is daily at 03:00 Singapore time (19:00 UTC the day before; owner decision 23/12/2026). The scheduler triggers it every hour, so a missed run is made up at the next hour.

The runner works in a worker with consumers enabled (`HTM_WORKER_CONSUMERS_ENABLED`, default on outside dev); its trigger needs a worker with the scheduler and one with the relay. The period of the policy `customers_contact_inactive` is `HTM_CUSTOMERS_CONTACT_RETENTION_MONTHS=12` (12 months by DEC-28; whole months, at least 1). Outside dev a worker with consumers does not start without it; in dev the policy is left out with a warning. `HTM_MEDICO_RETENTION_LIVE` must stay unset: until a legal-hold source exists the worker refuses to start with it.

## 2. Health signals
- `htm_medico_retention_policy_live{policy}`: 1 = changes data, 0 = dry run, no series = disabled.
- `htm_medico_retention_failures_total{policy}`: runs that ended `failed` or `aborted`, a hold after a failed batch, and each outage in which run state could not be read or written.
- `htm_medico_retention_last_success_timestamp_seconds{policy}`: last successful real run, read from the database at start. Without one: the first live slot, or process start if never live.
- `htm_medico_retention_rows_total{policy,action}`: `anonymise`, `purge` or `dry_run`.
- Table `retention_run` and the worker log line `retention policy finished` (policy, status, `error_kind`; no personal data).
- Warning log line `retention page stepped over` (policy, `error_kind`, size): one page failed and its `size` rows were left unchanged. The run goes on with the next page but still ends `failed`, and the next scheduled run tries the page again. The same policy and kind every day means rows that never get cleaned: treat it as §5.1.

## 3. Alerts (infra/observability/prometheus/rules/htm-medico-alerts.yml)
| Alert | Meaning | Go to |
| --- | --- | --- |
| HtmMedicoRetentionFailing (ticket) | a run ended `failed` (any `error_kind`, including `statement_refused`, `apply_unfinished`, `bad_apply` and `commit_unknown`) or `aborted` in the last hour; it clears after 1 h even if nothing was fixed | §5.1 |
| HtmMedicoRetentionStale (ticket, uat and prod) | a **live** policy had no successful run for 48 h | §5.2 |
| HtmMedicoRetentionDryRunForgotten (ticket, `priority: low`, uat and prod) | a policy has been in dry run for 30 days. Needs Prometheus to keep more than 30 days of data, otherwise it never fires | §5.3 |

Limits:
- Disabled policies have no series and never alert.
- If the scheduler or queue is down, no run starts and nothing counts as failed: only the stale alert shows it.
- Clocks: the runner refuses a trigger more than 5 minutes in its future (`retention: slot ... is in the future, check the clocks`), and the retries wait 11 minutes in all. A scheduler clock more than about 16 minutes ahead therefore sends **every** trigger to the DLQ (HtmMedicoDlqDepth). Correct the time synchronisation on the scheduler's host first, then replay (redpanda.md §5.3).

## 4. Failure modes
Policy query or update error; batch timeout; legal-hold check error; database or grant problem on `retention_run`; scheduler, relay or worker down; lease held elsewhere; policy left in dry run or under legal hold; a large backlog that needs many slices.

## 5. Recovery (all steps [UNTESTED DESIGN])
### 5.1 Job failed {#failed}
1. Read the last runs (read-only, approved access):
   ```sql
   SELECT policy, status, dry_run, skip_reason, error_kind, started_at, finished_at, batches, rows_found, rows_affected,
          child_rows, reported_rows, error_count, attempt
   FROM retention_run WHERE policy = '<policy>' ORDER BY started_at DESC, id DESC LIMIT 10;
   ```
2. Act on `error_kind`:
   | error_kind | Check |
   | --- | --- |
   | `find_failed`, `apply_failed` | MySQL health, recent migration on the policy's tables, grants, locks |
   | `timeout` | slow query or missing index, or a slice that made no progress; ask the module owner to reduce the batch size |
   | `bad_find`, `panic` | code defect: hand to the module owner |
   | `bad_apply` | the policy reported an impossible row count (`reported_rows`); that batch was rolled back. Code defect: disable the policy (step 4) until fixed |
   | `statement_refused` | the policy sent a statement the framework does not allow (only a single SELECT, INSERT, UPDATE, DELETE or WITH); the batch was rolled back and the run ended. Code defect in the policy: it fails again on every run until it is fixed. Disable the policy (step 4) and tell the module owner; its data stays past its period meanwhile |
   | `apply_unfinished` | the policy returned with an open result set or a statement still running; the batch was rolled back and the run ended. Same handling as `statement_refused` |
   | `commit_unknown` | the connection broke during COMMIT. The row in `retention_run` is exact; the metric may be one batch short. Check MySQL health and failover |
   | `crashed`, `cancelled` | worker killed, shut down or lost its lease. A `cancelled` run continues by itself; so does a crashed one, unless it crashed before its first checkpoint |
   | `hold_check_failed` | the legal-hold source; nothing was changed (fail safe) |
   | `store_failed` | access to `retention_run` and `audit_log` (mysql.md §10), begin or commit errors. If those are healthy, suspect the policy: a result row it never scanned or closed also ends as `store_failed`; hand it to the module owner |
3. A `failed` run is not retried; the next scheduled run tries again. There is no manual trigger command yet [OWNER INPUT]. Do not delete or anonymise rows by hand.
4. If a policy is changing the wrong data, stop it: add its name to `HTM_MEDICO_RETENTION_DISABLED` and restart the worker. This stops a legal duty and silences its alerts, so record the DPO's approval and a date to re-enable it. **Then check that it worked:** after the restart the policy must have no `htm_medico_retention_policy_live` series on any worker. A misspelt variable name is ignored without a message, and the policy goes on; a misspelt policy name stops the worker at startup.
5. Close only when the newest run is `succeeded` with `dry_run = 0`.

### 5.2 Job overdue {#overdue}
1. Run the query in §5.1 and match the newest row:
   | Newest row | Meaning |
   | --- | --- |
   | none, or older than the last slot | the job did not run: check the worker, `HTM_WORKER_SCHEDULER_ENABLED`, the outbox relay (redpanda.md §5.4) and consumer lag |
   | `dry_run = 1` | not named in `HTM_MEDICO_RETENTION_LIVE`, so it changes nothing; going live is the DPO's decision |
   | `skipped` / `legal_hold` | expected under a hold; confirm the hold with the DPO |
   | `skipped` / `disabled` | the policy is in `HTM_MEDICO_RETENTION_DISABLED` |
   | `skipped` / `unregistered` | the policy no longer exists in the code: confirm with the module owner that this was intended |
   | `partial` | ran out of time; the next run resumes. Repeated: raise with the module owner |
   | `aborted` | shutdown, lost lease or crash; the next run resumes |
   | `running` for over an hour | the process probably died; the next run closes it as `crashed` |
2. Log `retention run skipped: another instance holds the lease` on every worker: find the holder before restarting anything.
3. If data was kept past its period, tell the DPO with policy name, data class and dates (no personal data). Use `breach-response.md` only if data was exposed.

### 5.3 Forgotten dry run {#dry-run}
Review `rows_found` of the last runs with the module owner, then ask the DPO to decide: go live by adding the name to `HTM_MEDICO_RETENTION_LIVE` (each policy by name, `*` is refused) and restarting the worker, or keep the dry run and record why. Until it is live, data past its period is **not** removed.

## 6. Backup/restore
After any MySQL restore, erased data is back: run the retention policies before reopening (mysql.md §6). Never edit `retention_run`.

## 7. Upgrade
Ship every new policy in dry run first and review `rows_found`; going live is the DPO's decision. If a metric is renamed, update the rules and `tests/alerts_test.yml` together.

## 8. Drill cadence
Before launch and yearly in UAT: make one policy fail with fictional data and confirm the ticket arrives.
