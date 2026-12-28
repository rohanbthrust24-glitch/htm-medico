# Runbook: Redpanda (3 brokers), retry topics and DLQ

Status: Draft v0 · Owner: [OPS OWNER] · Plan: queue decision (retry tiers `.retry.1m`, `.retry.10m`, `.dlq`, outbox relay), telemetry on NVMe cluster in P9.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. **[LOCAL PROOF 24/12/2026]** = executed with `infra/ha` in containers on one laptop (`drill-log.md`). Nothing below is verified on real hosts. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and topology
Business jobs (notifications, exports, SLA timers, integration sync) and later telemetry. 3 brokers in 3 AZs, replication factor 3, `min.insync.replicas=2`, producers `acks=all`. Topics `htm-medico.<env>.<name>`, groups `htm-medico-<env>-<name>-workers`. Native metrics at `:9644/public_metrics` with consumer group metrics enabled. [LOCAL PROOF 24/12/2026 for the cluster with SASL, ACLs and replication 3; metrics not checked]

- **Licence:** since November 2026 the free edition is limited to 50 cores over all our environments and its source is closed. Do not switch on a paid feature. Decision pending: ADR 0018.
- Never start a server with `--mode dev-container`: it switches off the flush to disk.
- Each application account reaches only topics `htm-medico.<env>.` and groups `htm-medico-<env>-`; topics are not created automatically.

## 1a. Client settings (worker)
| Setting | Meaning |
| --- | --- |
| `HTM_REDPANDA_BROKERS` | `host:port` of the brokers, comma-separated; names as in the broker certificates, also in `advertised_kafka_api` |
| `HTM_REDPANDA_TLS` | default `true`; `false` is refused in UAT and production |
| `HTM_REDPANDA_SASL_USER`, `HTM_REDPANDA_SASL_PASSWORD` | SCRAM-SHA-256 user (secret, from SSM); set both or neither |
| `HTM_TLS_CA_FILE` | PEM file with the private CA of MySQL, Redis and Redpanda (mysql.md §1a) |

- Producer, consumer and admin client work with SCRAM over TLS 1.2 or newer; a wrong CA, wrong name, expired certificate, TLS 1.1 and a broker without TLS are refused. [VERIFIED 2026-12-24 on one broker v25.1.7 with a superuser in the integration tests; topic ACLs, three brokers and our own hosts are not tested]
- New certificate from the same CA: replace the files, the broker reads them by itself; clients reconnect after a broker restart. [VERIFIED 2026-12-24]
- A consumer that cannot connect reports no error, it only waits. The cause is in the readiness check `redpanda` of the worker, which uses the same settings.

## 2. Health signals
`up{job="htm_medico_redpanda"}`, `redpanda_kafka_under_replicated_replicas`, `redpanda_kafka_consumer_group_lag_max`, `htm_medico_queue_depth{group,queue}`, `htm_medico_queue_consumer_stalled{group}`, `htm_medico_queue_consumer_processed_total{group,outcome}` (`success`, `duplicate`, `in_flight` = another delivery holds the same event, put back without counting an attempt), `htm_medico_outbox_relay_active`, `htm_medico_outbox_relay_lag_seconds`, `htm_medico_outbox_poison_events`, `htm_medico_outbox_sampled_timestamp_seconds`, disk free, produce latency. Every worker samples the outbox: read lag and poison with `max`, only `relay_active` with `sum`.

## 3. Alerts
HtmMedicoRedpandaBrokerDown, HtmMedicoRedpandaUnderReplicated, HtmMedicoRedpandaConsumerLag (page), HtmMedicoDlqDepth (ticket, any message 15 m), HtmMedicoDlqDepthHigh (page, >100), HtmMedicoQueueConsumerStalled (page, stalled for 5 m), HtmMedicoOutboxRelayCount (page, not exactly one relay), HtmMedicoOutboxSampleStale and HtmMedicoOutboxMetricsAbsent (page), HtmMedicoOutboxRelayLag (page, oldest unpublished event over 120 s for 5 m; placeholder), HtmMedicoOutboxPoison (ticket, events that used up their publish attempts), HtmMedicoDiskLow.

## 4. Failure modes
Broker loss; two-broker loss (writes stop, `min.insync`); disk full; consumer stuck or crash loop; poison message flooding DLQ; outbox relay stalled (MySQL has events, topic has none); rebalance storms; clock or partition skew.

## 4a. What can be lost {#loss}
| Situation | Publishing (laptop) | Acknowledged events lost |
| --- | --- | --- |
| One broker dies | stalls for 29 to 30 s, 4 runs; the brokers choose new leaders after about 5 s, our client takes the rest | none |
| One broker unreachable | stalls for 38 s of the 40 s cut, 1 run | none |
| Two brokers die for 30 s | stops for 35 s | none |

During a stall single events still get through. Events wait in the MySQL outbox, so users notice late notifications and exports, not errors. The stall is mostly our client waiting for the dead broker: with shorter request timeouts a test run took 14 s (follow-up P1-07e).

## 5. Recovery
### 5.1 Broker down {#broker-down}
1. `rpk cluster health` and `rpk cluster info`. One broker down: publishing stalls for about half a minute (§4a), then goes on; restart it or replace the host (Terraform), data re-replicates. Watch under-replicated count return to 0.
2. Two brokers down: writes block. Restore at least one first; producers must buffer in the outbox (confirm outbox grows, no loss). Do not force-delete partitions.
3. Disk full: add disk or reduce retention on non-critical topics (`rpk topic alter-config`); never delete segments by hand.
Restarting stopped brokers is [LOCAL PROOF 24/12/2026]; replacing a host, the outbox check and step 3 are [UNTESTED DESIGN].

### 5.2 Consumer lag {#consumer-lag}
1. `rpk group describe <group>`. If consumers are alive but slow: scale workers, check downstream (MySQL pool, provider outage).
2. If crash looping on one message: check logs by trace id, the retry tiers should divert it; if not, see DLQ.
3. Lag on the SLA-timer consumer (P6) delays SLA timers: treat as page-level. HtmMedicoSlaTimerLag returns in P6, when the application exports the metric.

### 5.3 DLQ {#dlq}
1. Inspect: `rpk topic consume htm-medico.<env>.<name>.<group>.dlq -n 5` (each consumer group has its own DLQ topic, `<topic>.<group>.dlq`). Payloads may contain personal data: do not paste into chat or tickets; use ids.
2. Fix the cause (code or data) first. Then replay to the group's first retry topic, from a worker container with the worker's normal settings:
   ```
   /htm-medico-worker dlq-replay -group <group> -types <type,...> -max 100
   /htm-medico-worker dlq-replay -group <group> -types <type,...> -max 100 -execute -actor-id <your user uuid> -ticket <ref>
   ```
   The first line is a dry run: it prints how many events wait and changes nothing. The second replays them and writes an audit entry before and after; without the audit entry nothing moves. `<ref>` is a ticket number (letters, digits, `-`, `_`), never free text. Consumers are idempotent, so an event replayed twice is safe. Repeat until the depth is 0.
3. Messages that can never succeed: record id, reason and owner decision. There is no discard command; they leave with the topic retention. No ad hoc deletion.

### 5.3a Consumer stalled {#stalled}
HtmMedicoQueueConsumerStalled (page): a consumer could neither handle a record nor put it on a retry topic or the DLQ, so it stopped and tries again (up to 15 s apart). Nothing is lost and nothing is skipped, but every record behind it on that partition waits.
1. Worker log line `queue consumer stalled, retrying` (`group`, `err`) names the cause. Usual ones: brokers (§5.1), a missing retry or DLQ topic (§5a), ACLs, or Redis (the dedupe claim; redis.md §5).
2. Fix the cause; the consumer goes on by itself and the gauge returns to 0. A restart does not help while the cause remains.

### 5.4 Outbox stalled {#outbox-stalled}
| Alert | Meaning |
| --- | --- |
| HtmMedicoOutboxRelayLag | events wait: go through the steps below |
| HtmMedicoOutboxRelayCount, value 0 | no worker holds the relay lease, nothing is published: steps 2 and 3 |
| HtmMedicoOutboxRelayCount, value 2 or more | two relays run, so events of one entity can overtake each other. A few seconds during a handover is normal. Stop the worker that does not hold the lock (step 2) |
| HtmMedicoOutboxSampleStale | that worker cannot read the outbox, its lag and poison values are old: check its log line `outbox sample failed` and MySQL (mysql.md §5.1) |
| HtmMedicoOutboxMetricsAbsent | no worker is running or scraped in that environment |

1. Backlog: `SELECT COUNT(*), MIN(created_at) FROM outbox_events WHERE published_at IS NULL;` (UTC).
2. The relay must be enabled (`HTM_WORKER_RELAY_ENABLED`) and one worker must hold its lease. Holder: `SELECT IS_USED_LOCK('<lock name>');` on the primary, with the name from `scheduler.LockName(<env>, "outbox-relay")`.
3. Check the worker log, then broker health (§5.1), topic existence and ACLs; then restart the worker. Events are published at least once, consumers dedupe.

### 5.5 Outbox poison events {#outbox-poison}
Events that failed permanently 10 times (`DefaultMaxAttempts`) are no longer tried. The worker logs `outbox poison event` with id and type. Fix the cause (missing topic contract, oversized or malformed event) with the module owner, then give the events a new set of attempts:
```
/htm-medico-worker outbox-requeue -id <event uuid>
/htm-medico-worker outbox-requeue -all -max 100
```
Both are dry runs that list the events. Add `-execute -actor-id <your user uuid> -ticket <ref>` to requeue; each event is requeued together with its audit entry. Do not edit `outbox_events` by hand. [UNTESTED DESIGN]

## 5a. Topic provisioning
Business topics too: outside dev the worker refuses to start when the topic of one of its event types is missing. The list is `eventTypes()` in `apps/api/cmd/worker/eventtypes.go`: 86 since 24/12/2026, 38 of them new with the contracts of P4b, P5 and P6. Create new ones before the version that needs them is deployed.

Retry and DLQ topics per consumer group, named `<topic>.<group>.retry.1m`, `<topic>.<group>.retry.10m` and `<topic>.<group>.dlq`, must be created by Terraform/automation before a consumer for that group starts; consumers must not auto-create topics (`auto_create_topics_enabled=false`) and should fail startup if one is missing. Proposal: partitions equal to the source topic (keeps key ordering on replay); replication factor 3 with `min.insync.replicas=2`; retention retry tiers 1 day, DLQ 14 days (long enough for triage and replay; DLQ payloads may hold personal data so do not extend without DPO input). Values to be confirmed by the owner. [UNTESTED DESIGN]

## 6. Backup/restore
Business topics are reproducible from the MySQL outbox for recent history; replication across 3 AZs is the primary protection. Tiered storage / topic archive to `htm-medico-<env>-redpanda-archive-<account-id>` is a design option, decision pending ADR (telemetry loss tolerance set separately, plan §8.10). Restore drill: rebuild one broker from scratch and verify rebalance. [UNTESTED DESIGN]

## 7. Upgrade
Rolling, one broker at a time, wait for zero under-replicated partitions between brokers; upgrade `rpk` and check client compatibility; pin versions (`infra/ha` uses v26.3.2, local compose v26.2.2 until REDPANDA-26.3). [UNTESTED DESIGN]

## 8. Drill cadence
Local, any time: `infra/ha/ha.sh drill redpanda-kill`, `redpanda-partition`, `redpanda-two`. Broker-kill: before launch and quarterly. DLQ-and-replay: part of P1 done-criteria, repeated each quarter. Telemetry node-loss drill: P9-08.
