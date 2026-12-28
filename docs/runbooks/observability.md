# Runbook: observability stack (Prometheus, Alertmanager, Grafana, Loki, Tempo)

Status: Draft v0 · Owner: [OPS OWNER] · Config: `infra/observability/`. Absent-series alerts (30 m) catch exporters that never reported; SLO burn alerts (fast 14.4x, slow 6x, ticket 1x) have a zero-traffic guard · Plan: §8.10 Observability, tracing decision.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. As of this draft nothing below is verified on real hosts except where a line says [VERIFIED]. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and topology
Prod/UAT: monitoring runs on its own EC2 instance group in a separate AZ from what it watches (plan risk: no shared failure domain), plus one **external uptime probe outside AWS** and an external dead-man check fed by the always-firing `HtmMedicoWatchdog` alert. Loki and Tempo listeners are private-subnet only, with security-group ingress limited to the app/worker (and Prometheus/Grafana) groups. Loki and Tempo store in S3 (`htm-medico-<env>-loki-<account-id>`, `htm-medico-<env>-tempo-<account-id>`, placeholders). Local: `GRAFANA_ADMIN_PASSWORD=<local value> docker compose -f infra/observability/docker-compose.yml up -d` (bound to 127.0.0.1). Metrics prefix `htm_medico_`, jobs `htm_medico_*`. Logs: JSON with request id and trace id, **no personal data**; spans carry no personal data.

## 2. What was verified (config syntax only)
- [VERIFIED 2026-12-22] `promtool check config`, `promtool check rules`, `promtool test rules` (prom/prometheus:v3.17.0; includes tests for absent(), SLO burn windows, zero-traffic guard, TLS probe, alert delivery), `amtool check-config` (v0.35.1), blackbox `--config.check` (v0.30.0), Loki `-verify-config` (3.7.11), Tempo local config starts and returns a pushed trace (3.1.2), Tempo S3 config parses (no credentials tested), `docker compose config`.
- [UNTESTED DESIGN] everything else: dashboards against real metrics, exporter metric names (except the MySQL replication names, mysql.md §2), alert thresholds, the S3 paths, Alertmanager delivery, dead-man check.

## 3. Health signals
`up` for every `htm_medico_*` job; Prometheus TSDB size and WAL; Loki ingestion rate; Tempo ingester errors; Alertmanager notification failures; Watchdog arrives at the external check every 5 min.

## 4. Alerts and what to do
| Alert | Action |
| --- | --- |
| API p95 / 5xx / SLO burn {#api-latency} {#api-5xx} {#slo-burn} | Open the "API RED" dashboard, find route and time; correlate with deploys (deploy-and-rollback.md); jump from a slow trace in Tempo to logs in Loki via trace_id; check DB pool and DLQ panels. |
| Disk {#disk} | Find growth (`du`), Prometheus/Loki retention, MySQL binlog/backup spool, Redpanda segments. Expand EBS volume (online) via Terraform; never delete data stores' files by hand. |
| Certificates {#certificates} | Cloudflare edge cert and any origin/internal cert: renew via the owning process (Cloudflare origin cert or ACM/Let's Encrypt, [OWNER INPUT: which]); verify with `openssl s_client`. |
| SLA timer lag {#sla-timer-lag} (no alert until P6: the application does not export the metric yet) | Check the scheduler lease lock holder and worker health, consumer lag on the SLA topic (redpanda.md 5.2), MySQL health. Late timers must catch up in order; verify breaches computed after recovery are recorded correctly. |
| Backups (mysql.md §6) | Run the backup script manually, check S3 permissions and KMS key. |
| Alert delivery failing {#alert-path} | HtmMedicoAlertDeliveryFailing means Alertmanager cannot notify: check receiver secret files, egress, and provider status; use the dead-man check as backup. If Alertmanager itself is down the Watchdog check pages externally. |
| Retention failing / stale | retention.md §5. |
| File scan waiting | files.md §3. |
| MonitoringTargetDown / TlsProbeFailing | Check exporter service, SG rules, then host. |

Network notes: Loki, Tempo and OTLP ports are private-subnet only (never public; SG limited to app and monitoring hosts). `/metrics` is served **only** on the separate metrics listener, for the API and the worker alike: set `HTM_METRICS_ADDR` to a non-loopback address (for example `0.0.0.0:<port>`, security group open to Prometheus only) and point the scrape targets at that port. Unset means no metrics at all, and HtmMedicoApiDown or MonitoringTargetDown fires. `HTM_WORKER_HTTP_ADDR` (default `127.0.0.1:8081`) serves only `/health/live` and `/health/ready`; set it to a non-loopback address only so that health checks can reach the worker. Alert scoping: `env` is a static per-target label (dev|uat|prod). Backup alerts match `env="prod"`; absent() alerts for API, MySQL and Redis match `env=~"uat|prod"`, so dev never pages (dev has no backups and may run partial stacks). Cert alerts require a passing TLS probe (`probe_success == 1`); a failing probe is handled by HtmMedicoTlsProbeFailing.

## 5. Failure modes and recovery
- Prometheus host loss: no alerting. Mitigation design: second Prometheus (2 × m6i.large per plan) scraping the same targets, Alertmanager pair clustered. Recovery: Terraform rebuild, history in TSDB lost unless EBS survives. [UNTESTED DESIGN]
- **Deploy gate:** the UAT/prod deploy must fail if any `.invalid` receiver URL remains in the rendered Alertmanager config (CI/deploy check, e.g. `grep -q "\.invalid" rendered.yml && exit 1`). [UNTESTED DESIGN, to be added to the pipeline by the buildspec owner]
- Alertmanager receivers are placeholders: **no alert reaches a human until real receivers are rendered from Secrets Manager** (`/htm-medico/<env>/alertmanager/*` via `url_file`). Gate for launch. Test with `amtool alert add` against a test receiver and record the date.
- Loki/Tempo S3 errors: check instance role policy and KMS grants; ingestion buffers briefly then drops: acceptable, metrics unaffected.
- High cardinality: remove offending label in the app; never put ids or user data in labels.

## 6. Backup/restore
Dashboards and rules are in git (source of truth; Grafana provisioning is read-only). Prometheus TSDB is not backed up by default (retention [OWNER INPUT: for example 15 d]); S3 data for logs/traces uses bucket versioning and lifecycle. Restore = redeploy from git.

## 7. Upgrade
Bump pinned versions in `infra/observability/docker-compose.yml` and the host config, rerun the validation commands in section 2, canary in dev, then UAT, then prod; read Loki/Tempo release notes for schema changes. Exporter upgrades: diff metric names against the alert rules.

## 8. Drill cadence
Alert-path test (fire a test page end to end): monthly. Dead-man check test: quarterly. Monitoring host rebuild: yearly.
