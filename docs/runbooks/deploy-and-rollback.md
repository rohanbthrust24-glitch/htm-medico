# Runbook: deploy and rollback

Status: Draft v0 · Owner: [OPS OWNER] · Plan: Git workflow (tag to UAT, approved tag to production, hotfix from production tag), CodeBuild/CodeDeploy, Cloudflare in front, then the ALB (ADR 0006).
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. As of this draft nothing below is verified on real hosts except where a line says [VERIFIED]. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and flow
Dev auto-deploys from `main`. UAT deploys from a release tag. Production deploys from the same tag **after manual owner approval**. Artefacts: images `htm-medico-api:<git-sha>`, `htm-medico-worker:<git-sha>` in ECR, built once and promoted unchanged. Terraform for production is run only with the owner (plan output only otherwise). Exact pipeline wiring lives in `infra/buildspec/` and Terraform; this runbook must be reconciled with it when P1-06/R1-03 land. [UNTESTED DESIGN]

## 2. Health signals (pre, during, post deploy)
`/health/ready` and `/health/live` per instance, 5xx ratio, p95 latency, DB pool, consumer lag, DLQ depth, outbox relay lag, error logs by version. Watch the "API RED" dashboard for 30 minutes after every production deploy.

## 3. Alerts that gate or trigger rollback
HtmMedicoApi5xxRateHigh, HtmMedicoApiSloFastBurn, HtmMedicoApiP95LatencyHigh, HtmMedicoApiDown, HtmMedicoDbPoolSaturated, HtmMedicoDlqDepth within 30 min of a deploy.

## 4. Deploy (production) [UNTESTED DESIGN]
1. Preconditions: UAT passed acceptance, `make verify` green in CI, migrations reviewed (2 approvers), no active incident, backup newer than 26 h, change window agreed [OWNER INPUT].
2. Tag release `vX.Y.Z` on `main` (no force-moves of tags). CI builds and pushes images; UAT deploys.
3. Owner approves production in the pipeline.
4. Order: **migrations first and backward compatible** (expand), then workers, then API instances one by one (rolling, drain from Cloudflare origin pool / instance health check), then web assets.
   - Migrations run with `HTM_ENV` and `HTM_MIGRATE_DSN` set for the migration user and `make migrate`. In UAT and production the DSN must contain `tls=true`, or the command refuses it; a private CA goes in `HTM_TLS_CA_FILE` ([mysql.md §1a](mysql.md#1a-client-settings-tls-api-worker-bootstrap-command-and-migrations)). It applies **every** file that is not applied yet, also one numbered below the newest applied (goose `-allow-missing`): lanes reserve number ranges, so 0105 can land after 0400. Any other goose call needs the same option.
   - Rule: a migration may depend only on tables from its own range or from migrations already on `integration`, never on the order between lanes.
   - Stop grace: the stop timeout (`docker stop --time`, compose `stop_grace_period`, systemd `TimeoutStopSec`, CodeDeploy stop hook) must be at least **100 s for the worker** (5 s readiness drain + `StopBudget` 85 s + 5 s to close its servers, plus reserve) and **65 s for the API**. Docker's default of 10 s kills work in hand. On stop, readiness fails first, then the work in hand is finished.
   - The API needs `HTM_TRUSTED_PROXY_HOPS=2` in UAT and production (Cloudflare, then the ALB); it refuses to start with any other value. It decides which client address the per-IP limits use.
5. Smoke test: login, one read, one write, one queued job round-trip. Check dashboards.
6. Contract phase migrations (drop old columns) go in a later release, never the same one.

## 5. Rollback {#rollback}
Decision rule: rollback if 5xx ratio above 2% or SLO fast burn firing for 10 min after deploy and no quick fix; owner/on-call decides, record time.
1. Stop the pipeline; pin the previous good tag/image sha.
2. Redeploy previous images the same rolling way (CodeDeploy rollback or re-run with previous tag). Workers first back, so no new-format messages are consumed by old code unexpectedly; check event schema compatibility (contracts/events, backward compatible by CI).
3. Database: migrations are forward-only and backward compatible, so **do not roll the schema back**. If a migration itself is the fault, fix forward with a new migration. Restoring data is a PITR decision (mysql.md §6), owner approval required.
4. Messages produced by the bad version: check the DLQ, replay after the fix (redpanda.md §5.3).
5. Verify: dashboards back to baseline; write the incident note and update this runbook.

## 6. Hotfix
Branch from the production tag, fix, PR with 1-2 approvers per rules, tag `vX.Y.Z+1`, UAT smoke, production approval, merge back to `main` and `integration`. Never edit servers by hand.

## 7. Failure modes
Image pull failure (ECR permissions); a deploy during a MySQL outage (no new instance becomes ready: wait for the writer, mysql.md §5.1a); health check never green (config/secret missing: check SSM paths `/htm-medico/<env>/...`, do not print values); migration locks (long DDL: use gh-ost); half-rolled fleet (versions mixed: keep contracts compatible); Cloudflare cache serving stale SPA (purge by tag).

## 8. Backup/restore and upgrade
Before every production deploy confirm last backup age (alert silent). Platform/OS patching follows the same rolling pattern with a Packer-built AMI (`infra/packer`), replaced instance by instance.

## 9. Drill cadence
Rollback rehearsal in UAT on every release for the first three releases, then quarterly. Hotfix rehearsal: once before launch.
