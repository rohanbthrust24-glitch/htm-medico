# Runbook: MySQL (primary, replica, Orchestrator, ProxySQL)

Status: Draft v0 · Owner: [OPS OWNER] · Plan: §8.10 (Backup/DR), MySQL failover decision (Orchestrator + ProxySQL), RPO 5 min / RTO 1 h.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. **[LOCAL PROOF 24/12/2026]** = executed with `infra/ha` in containers on one laptop (`drill-log.md`): it proves the behaviour, not the times of real servers. Nothing below is verified on real hosts. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and topology
Primary + replica in different AZs (day one: one replica; plan §8 scale), 3 Orchestrator nodes (raft) across AZs, ProxySQL pair routing writes to the primary and reads to replicas, semi-synchronous replication, binlogs shipped continuously to S3 (`htm-medico-<env>-mysql-backup-<account-id>`, KMS encrypted, versioned), daily full backup to the same bucket. [LOCAL PROOF 24/12/2026 for replication, Orchestrator, ProxySQL and backups in `infra/ha`; nothing exists on AWS. Tools and reasons: ADR 0016 and 0017, both Proposed.]

Rules that keep one writer, all in `infra/ha`:
- Every server starts read-only (`mysql/my.cnf`). Only Orchestrator makes one writable. Never put `read_only=OFF` in a configuration file, never let the service manager restart a dead primary by itself.
- Clients reach MySQL only through ProxySQL: port 6033 is the primary (`HTM_DB_DSN`), port 6034 the replica (`HTM_DB_READ_DSN`). The connection for `GET_LOCK` leases goes direct (ADR 0013).
- A failed primary is deleted from ProxySQL and comes back only through a rebuild.
- Orchestrator uses TLS for every server (`MySQLTopologyUseMutualTLS`). With its automatic TLS detection it once decided wrongly, could not log in to the replica, and would not have failed over. **After every change check that it sees both servers** (§5.1 step 1).

## 1a. Client settings: TLS (API, worker, bootstrap command and migrations)
| Setting | Meaning |
| --- | --- |
| `HTM_DB_DSN`, `HTM_DB_READ_DSN`, `HTM_MIGRATE_DSN` | must contain `tls=true` in UAT and production. `false`, `skip-verify`, `preferred`, a missing value and `allowFallbackToPlaintext` stop the process at startup |
| `HTM_TLS_CA_FILE` | PEM file with the private CA (one or more certificates) of MySQL, Redis **and** Redpanda. Only these authorities are then trusted for the three services. Empty: the system roots. It does not change public HTTPS calls. A damaged entry stops the process, with one exception: a certificate that lost both its first and its last line looks like text and is skipped. So count the certificates after every change of the file: `grep -c "BEGIN CERTIFICATE" <file>`. Read at startup: restart after a change |

- **Behind ProxySQL the application talks TLS to ProxySQL, not to MySQL:** ProxySQL needs its own certificate from the same CA, with the name used in the DSN. The connection from ProxySQL to MySQL is a second one (`use_ssl=1`); ProxySQL has to check that certificate itself. `infra/ha` proves neither: there the clients connect without TLS. [UNTESTED DESIGN]
- The host in the DSN must be a name in the server certificate. TLS 1.2 is the minimum. [VERIFIED 2026-12-24 on mysql:8.4.11 in the integration tests, primary and replica DSN with their own users; not tested through ProxySQL or on our own hosts]
- **Every server outside dev must run with `require_secure_transport=ON`** (primary, replicas, and a new primary after a failover). The client checks cannot cover other tools, or a tunnel that makes a real server look local; the server then refuses them. Check: `SELECT @@require_secure_transport;` is 1. [VERIFIED 2026-12-24 that our clients work with it; not set on our own hosts yet]
- New server certificate from the same CA: replace the files, then `ALTER INSTANCE RELOAD TLS;`. Clients reconnect by themselves. MySQL refuses to load an expired certificate (error 3888). [VERIFIED 2026-12-24] By its manual it then keeps the old one.
- New CA: first a file with the old **and** the new CA on every host and a restart, then the server certificates, then a file with only the new CA. [UNTESTED DESIGN]
- Migrations: `make migrate` checks `HTM_MIGRATE_DSN` with the same rules before goose starts, needs `HTM_ENV`, and passes `HTM_TLS_CA_FILE` to goose as `-certfile`. [VERIFIED 2026-12-24 on mysql:8.4.11] With `HTM_ENV=dev` a DSN without `tls=true` is accepted only for a server on this computer (loopback address, `localhost` or Unix socket). A direct goose call skips the check: use `tls=true` in the DSN and `-certfile <CA file>`.

## 2. Health signals
- `mysql_up`, `mysql_slave_status_seconds_behind_source`, `mysql_slave_status_replica_{io,sql}_running`, `mysql_global_status_threads_connected` vs max_connections, `mysql_global_status_rpl_semi_sync_source_status`. [VERIFIED 2026-12-22 on mysql:8.4.11 with mysqld_exporter v0.21.0: the prefix is still `mysql_slave_status_`. While the IO thread is connecting the lag reads 0; when it is stopped the lag series disappears.]
- `htm_medico_db_pool_in_use / htm_medico_db_pool_max_open` from the API.
- ProxySQL: `stats_mysql_connection_pool` shows exactly one ONLINE writer.
- `htm_medico_db_writer_up` from every API and worker instance: 0 while it reaches no MySQL server that takes writes. `/health/ready` answers 503 for the same reason, see §5.1a.
- Orchestrator: raft leader exists, cluster shows no problems. Dashboard: "HTM Medico MySQL Redis Redpanda".

## 3. Alerts (infra/observability/prometheus/rules/htm-medico-alerts.yml)
| Alert | Meaning | Go to |
| --- | --- | --- |
| HtmMedicoMysqlDown (page) | exporter reports mysql down | §5.1 |
| HtmMedicoMysqlReplicationLag / Stopped (page) | replica behind or threads stopped | §5.2 |
| HtmMedicoMysqlReplicationMetricsAbsent (page) | no server in the environment reports replica status for 30 m: no replica configured, or metric names changed | §5.2 |
| HtmMedicoMysqlSemiSyncOff (ticket) | semi-sync degraded to async on the writable primary (`read_only` = 0), RPO at risk. A replica with the plugin loaded is ignored | §5.3 |
| HtmMedicoDbWriterUnreachable (page) | for 1 m one or more API or worker instances reach no server that takes writes. Not the same as a missing replica | §5.1a |
| HtmMedicoDbReplicaUnreachable (ticket) | an API or worker instance cannot reach the read replica; its reads use the primary | §5.2 |
| HtmMedicoPurgeStale (ticket) | expired platform rows not removed for 3 h | §5.5 |
| HtmMedicoAuditPartitionsLow (ticket) / Exhausted (page) / MetricAbsent (ticket) | the job that adds monthly partitions to `audit_log` fails or does not run; Exhausted: next month has none | §5.6 |
| HtmMedicoMysqlSemiSyncMetricsAbsent (ticket) | the semi-sync source plugin is not loaded on any server | §5.3 |
| HtmMedicoDbPoolSaturated (page) | pool above 85% | §5.4 |
| HtmMedicoBackupTooOld / BinlogShippingStale (page) | backups or binlog shipping stale | §6 |

## 4. Failure modes
Primary host/instance loss; MySQL crash; network partition (split-brain risk); replica lag or broken replication; semi-sync timeout fallback to async; disk full; ProxySQL pair member loss; Orchestrator quorum loss; runaway query or pool exhaustion; bad migration; operator error (dropped data).

## 4a. What can be lost {#loss}
| Situation | Writes stop for (laptop) | Acknowledged writes lost |
| --- | --- | --- |
| Primary process dies | 2.9 to 6.5 s, 6 runs | none |
| Primary unreachable, still running | 7.9 to 23.9 s, 5 runs | none, provided it is fenced within 10 s (measured: 5.9, 7.0 and 7.6 s, a thin margin, see ADR 0016) |
| Primary process restarts within seconds | 2.4 s; the replica took over | none |
| Planned switch | 0.8 s, writes fail with error 1290 | none |
| Replica dies | 10 s once, then normal | none, but from then on there is no second copy |
| One ProxySQL dies | under 0.1 s | none |
| Both ProxySQLs unreachable, then the primary dies | until somebody acts: no failover on purpose | none |
| **Replication broken for more than 10 s, then the primary dies** | 1.9 to 3.1 s | **every write since second 10**: 4,200 to 5,305 in the drills. They are still on the disk of the old primary: §5.1 steps 5 to 7 |
| **The replica holds only a part of the last transaction when the primary dies** | **until somebody promotes by hand** (§5.1 step 4); about 7 min in the first drill, with the search for the cause; in the second one the promotion itself took 61 s | none beyond the row above: the replica never confirmed that transaction |
| Both servers lost | until the restore is done | everything since the last shipped binary log |

A write that got an error may still have been stored (seen in the drills). Clients must repeat with the same idempotency key.

## 5. Recovery ([LOCAL PROOF 24/12/2026] for 5.1 steps 1, 2, 5 and 6 (without its last paragraph), the writer check in step 3, the promotion by hand in step 4 and the report and side instance in step 7; everything else is [UNTESTED DESIGN])
### 5.1 Primary down {#primary-down}
1. Confirm in Orchestrator UI/API whether it already started a failover (do not start a second one): `/api/audit-recovery`, and `/api/cluster/alias/<cluster>` must list both servers. Note times in UTC and SGT.
2. Auto-recovery expected: Orchestrator promotes the most advanced replica; its hook script (a) deletes the old primary from both ProxySQLs before the promotion, (b) makes the new primary the writer. **Missing: stopping the old instance through the AWS API.** Until that exists, stop the old instance by hand now: a client that reaches it without ProxySQL, or through a ProxySQL that is cut off together with it, could still write there.
3. A ProxySQL that was down during the failover still names the old primary as writer in its own file. Before it takes clients again, compare its `mysql_servers` with the other one. [UNTESTED DESIGN]
   Verify: ProxySQL shows the new primary as the single ONLINE writer; `SELECT @@read_only` is 0 only on the new primary; **a real write works**: sign in with the test account and change a test record; error ratio falls. `/health/ready` is 200 again on every API and worker instance (§5.1a): this proves that a writable server is reachable, not that it is the right one.
4. **"NOT FENCED" in `/var/lib/orchestrator/hook.log`:** no ProxySQL confirmed that it dropped the old primary, so the hook stopped the failover on purpose. Stop the old instance, bring a ProxySQL back, then fail over by hand. If the old primary only lost its process, starting it again is simpler: `SET GLOBAL read_only=OFF` on it, then start the ProxySQLs (`ha.sh drill mysql-no-proxy` shows it). [LOCAL PROOF 24/12/2026] No alert reads this log yet (P1-07c); the first sign is `HtmMedicoMysqlDown`.
   If no automatic failover after [OWNER INPUT: 3] minutes: `orchestrator-client -c graceful-master-takeover-auto` is for planned moves only; for a dead primary use `-c force-master-failover -i <cluster>`. Owner approval required in prod.
   **Orchestrator lists the failover as failed with `no drainable candidate replica`:** the replica received only a part of the last transaction. Orchestrator 4.32.1 waits 30 s for the missing part, gives up and promotes nobody. It happened in two of our drills (24/12/2026); in the first, `RESET REPLICA`, an acknowledgement and `force-master-failover` did not help. Promote by hand (owner approval in prod). Steps (c) and (d) together took about 1 s in the first drill and 61 s in the second. [LOCAL PROOF 24/12/2026]:
   (a) the old primary is stopped, and `hook.log` shows `pre ... ok` for the ProxySQLs;
   (b) on the replica, `SELECT GTID_SUBTRACT(RECEIVED_TRANSACTION_SET, @@gtid_executed) FROM performance_schema.replication_connection_status` is empty: everything complete is applied, and the cut transaction was never confirmed by this replica.
      Not empty: `START REPLICA SQL_THREAD;`, wait, check again. If `Last_SQL_Error` in `SHOW REPLICA STATUS\G` is not empty, **do not promote**: go to §5.2; [UNTESTED DESIGN]
   (c) on the replica, three separate statements. **Enter the next one only after the one before says `Query OK`:** the client goes on after an error, and a server that is still a replica must not become writable. First note the answer of `SELECT @@hostname, @@server_uuid;`.
      1. `STOP REPLICA;` **This can take 60 s or more: do not interrupt it.** Probably it waits for the rest of the half-received transaction (not tested).
      2. `RESET REPLICA ALL;`
      3. `SET GLOBAL read_only=OFF;`
      Interrupted, connection lost, or an error: do not go on yet. **After every new connection compare `SELECT @@hostname, @@server_uuid;` with your note:** a server that never was a replica also shows no rows, and the wrong one would become writable. Then look at `SHOW REPLICA STATUS\G`. `Replica_IO_Running` or `Replica_SQL_Running` is not `No`: enter statement 1 again and wait. Both are `No`: repeat (b), then statement 2; if you started the thread again in (b), begin at statement 1. No rows at all: statement 2 is done, go on with statement 3. [UNTESTED DESIGN]
   (d) in the Orchestrator container that ran the failover: `ORC_SUCCESSOR_HOST=<replica> /usr/local/bin/failover-hook post`, then verify as in step 3.
   A second automatic failover is blocked for one hour until somebody acknowledges the first: `/api/ack-all-recoveries?comment=<text>`.
5. **Compare and save, before anything is rebuilt.** Start the old server without letting clients reach it (it starts read-only) and **do not let it follow the new primary**: it would then hold the newer transactions too, and the report could no longer tell newer changes from old ones (it says `NOT COMPARED`).
   Compare: `SELECT GTID_SUBTRACT(@@gtid_executed, '<gtid_executed of the new primary>')` on the old one. Empty: nothing is lost, go to step 6. A few extra transactions are normal: they were never acknowledged. **More than a handful means that replication was broken before the failure (§5.3), and these are acknowledged writes with no other copy.** Keep the disk, run `ha.sh binlog`, note the folder it prints (`<server id>/<start>`), and make the report of step 7.1 now. Record an incident; run the breach-assessment question in `breach-response.md` only if personal data was exposed.
6. **Rebuild the old primary as a replica** (`ha.sh rejoin` shows every command). Nothing extra: it follows the new primary. Otherwise `ha.sh rejoin <server> discard`: it ships the logs, proves that the store holds everything, closes the history, and only then runs `CLONE INSTANCE` from the new primary. The clone deletes what only the old primary had, its binary logs included. **The rebuilt server needs a new id** (the script deletes `auto.cnf`): with the old id it would later use the numbers of the lost transactions again, and the lost ones would look as if they were there. If `rejoin` was interrupted, run it again: it finds a server whose data were replaced but not its id, and renews the id first. Until then the shipper may report expired logs for this server by mistake. [LOCAL PROOF 24/12/2026] The lists of lost writes stay in `infra/ha/.local/missing-<server>-<server id>-<start>.txt`; keep them until step 7 is done.
   Turn `rpl_semi_sync_source_enabled` on again on the new primary (the script does it): the failover turned it off, so that writes do not wait for a replica that does not exist.
   **`rejoin` refuses with `NOT PROVEN`:** do not force it. Stop the old server, keep its data directory (volume) under another name, for example `mysql-1-<server id>`, start the server on a **new, empty** one and clone into that. The old volume is then the only copy of the missing writes: no server may start on it except a side instance without a network, and it is deleted only when the owner releases it. [UNTESTED DESIGN]
7. **Lost writes: report, look, enter again by hand.** No script writes them back: MySQL would not notice that an old change destroys a newer value. What nobody enters again is lost for good.
   1. **Report:** `ha.sh missing <server id>/<start>`, before the rebuild or after it, but never while the old server follows the new primary with its old id. It lists every transaction that the new primary lacks, with table, primary key and `NEWER` where something changed the same row (or the same unique value) since. It writes to no database and shows no other values; a text key is shown as `(text)`. `unknown`, `CANNOT BE READ` and `NOT COMPARED` mean exactly that: check these by hand. [LOCAL PROOF 24/12/2026]
      **Trust the list only when the last line says `report=complete`** (exit code 0). `INCOMPLETE` (exit code 3) with `NOT PROVEN` means that more can be missing than is listed, even when it says `transactions=0`: the last writes before a crash are the last to be shipped. Start the old server, without letting clients reach it and without letting it follow the new primary, and run the report again. If it cannot start, keep its disk: its binary logs are the only copy. After `rejoin ... discard` the report no longer needs the old server, because `rejoin` first proves that the store holds everything, then closes the history (`final.gtids`), and only then replaces the data.
   2. **Look at the values:** restore the last full backup from before the failure into a side instance (§6), then `backup.sh replay <server id>/<start>` without an end time. It then shows the data as the old primary had it. It holds personal data: same access rules as production, and remove it when the repair is done. [LOCAL PROOF 24/12/2026]
   3. **Before entering anything twice,** check what already left the system: e-mails, events to other systems, and document numbers that a customer or partner has seen. The new primary may have given the same number to something else.
   4. **Enter it through the application,** row by row, after the owner has decided. Never with SQL: audit, numbering and stock rules would be skipped. [UNTESTED DESIGN]
   5. **Audit:** the new entries carry the time and the user of the repair, not the original ones. Each must name the incident; where a screen has no field for that, list the entries in the incident record.
   6. **Keep the evidence:** the shipped logs of the old primary are the only record of the original audit entries. Exclude their folder, and the full backup they start from, from the normal deletion until the owner releases them; the key must stay available as long.
   7. **The same `chain_seq` then exists twice with different content:** once in the old logs, once on the new primary. An audit export or a signed checkpoint (`audit-checkpoint.md`) made before the failover can therefore disagree with the live log without any tampering: HtmMedicoAuditLogMismatch then pages. Do not start a new series of checkpoints before the report of step 7.1 explains every missing row. Note the last `chain_seq` that both servers share in the incident record, and tell whoever holds such an export.

### 5.1a No writer reachable {#no-writer}
The API and the worker ask through `HTM_DB_DSN` whether the server there takes writes (`read_only` is `OFF`), with a query that ProxySQL cannot answer itself. All probes of a process share one query at a time and one result, at most 2 s old; a query ends after 1 s. So `/health/ready` can stay 200 for up to 2 s after the loss, and the first 503 comes at most 3 s after it. The check has a connection of its own: each process opens up to `HTM_DB_MAX_OPEN` + 1 connections to the primary. Without ProxySQL it works the same way. [LOCAL PROOF 24/12/2026: times in `drill-log.md`]

`/health/live` never asks the database: **do not restart or replace instances for this alert**, it would not help.
1. The cause is in the log, once per change: `no MySQL writer reachable`, later `MySQL writer is back`.
   | Text in the log | Meaning |
   | --- | --- |
   | `Error 9001` or `context deadline exceeded` | ProxySQL has no writer: no failover, or it has not ended. §5.1 step 2, then step 4 |
   | `read-only` | the address leads to a server that takes no writes: a primary that was restarted (every server starts read-only), or a ProxySQL with an old list (§5.1 step 3). Never set `read_only=OFF` before §5.1 has settled which server is the primary |
   | `connection refused`, `no such host`, `i/o timeout` | ProxySQL itself is not reachable from this instance |
   | `Access denied`, `x509:` | account or certificate: §10, §1a |
2. Only some instances report 0: compare the two ProxySQLs (§5.1 step 3).
3. **What users see:** every signed-in request reads the session from the primary, so without a writer the application answers errors anyway, also for lists that come from the replica. When all instances are not ready, an AWS load balancer sends the requests to all of them (fail-open), so users get the 503 of the application. That holds only while the instances live: **the Auto Scaling group must not use the load balancer's health check to replace instances**, or it would replace all of them in a database outage. [UNTESTED DESIGN on AWS; owner action 78]

### 5.2 Replication lag or stopped {#replication-lag}
1. `SHOW REPLICA STATUS\G`: check Last_IO_Error/Last_SQL_Error. Lag with a long transaction: wait or kill the heavy reporting query on the replica.
2. SQL error: do not blindly skip. Identify the GTID, compare with the primary, rebuild the replica if data diverged.
3. Pause reporting/export workers pointed at the replica while lag > 30 s. ProxySQL gives a replica that is more than 30 s behind, or not replicating, no reads; port 6034 then answers from the primary (`max_replication_lag`, checked every 10 s). [LOCAL PROOF 24/12/2026, `mysql-stale-reads`, for stopped replication; not for real lag.] Reads that need freshness must use port 6033. Lists always read from the replica when it answers, see step 5.
4. **Replica lost** (HtmMedicoDbReplicaUnreachable): the API and the worker move their list reads to the primary by themselves. A refused or broken connection moves at once; a frozen server within about 3 s. The log says `read replica is down, reads use the primary` once per process, and `read replica is back` when it has been free of failures for 30 s. Nothing to restart. Watch the primary's load: each process still opens at most `HTM_DB_MAX_OPEN` connections to it, but lists and writes now share them (and one more for the check of §5.1a). On the replica each process opens at most `HTM_DB_MAX_OPEN` + 1 connections: the extra one runs the check (`SELECT 1`), so count it in `max_connections` and in the user limits. [VERIFIED 2026-12-24 in the integration tests with one replica on mysql:8.4.11, killed, frozen and restarted]
   - Behind ProxySQL: its errors for a lost server (9001, 9002, 2002, 2003, 2005, 2006, 2013, 2026) count as a lost replica, and reads return only when `SELECT 1` gets through, because ProxySQL answers pings itself. Its query rules must send `SELECT 1` to the same servers as the lists. A replica that ProxySQL replaces with another server is no failure for the application. [LOCAL PROOF 24/12/2026 on ProxySQL 3.0.14 that a query gets 9001 after 10 s while the ping still says "alive" (`mysql-proxy-answers`); the other codes are from the source of v3.0.2, tested only against a fake server]
   - The audit log is always read from the primary and does not depend on the replica.
5. **The application does not measure lag.** A replica that answers is used. Behind ProxySQL step 3 limits this to about 30 s plus the 10 s between two checks; without ProxySQL there is no limit: after a long outage keep the replica away from the application until `Seconds_Behind_Source` is near 0, or lists show old data. Question 67 in PROGRESS.md asks for a smaller limit.

### 5.3 Semi-sync fallback {#semi-sync}
Cause: replica down or slow beyond `rpl_semi_sync_source_timeout` (10 s), or a failover that left one server. Restore the replica; confirm `Rpl_semi_sync_source_status = ON`. While OFF, RPO is not guaranteed: tell the owner.

### 5.4 Pool saturation {#pool-saturation}
1. `SHOW FULL PROCESSLIST`, slow-query log (200 ms threshold): kill runaway queries (`KILL <id>`).
2. Check recent deploys; roll back if correlated (deploy-and-rollback.md).
3. Never raise pool size past MySQL max_connections / instance count; use ProxySQL multiplexing.

### 5.5 Purge overdue {#purge}
HtmMedicoPurgeStale (ticket): one worker, under a lease, removes expired rows of `outbox_events`, `idempotency_keys` and `scheduler_job_slots` every hour; for one table that has not succeeded for 3 h. Check the worker log lines `purge failed` (table, error) and `htm_medico_purge_failed_total{table}`: usual causes are a missing DELETE grant (§10), a lock wait or no running worker. Do not delete rows by hand: the backlog is worked off over the next runs.

### 5.6 Audit log partitions {#audit-partitions}
The worker job `audit_partitions` keeps three whole months after the current one (UTC) as partitions `pYYYYMM` of `audit_log`, by splitting the last partition `pmax`. It runs at every start of the worker that holds the lease `module-jobs`, and then every 24 h; on most days it finds nothing to do. It never drops a partition. It must run in production before 01/03/2027, because migration 0004 only goes up to March 2027.

Settings: the worker with `HTM_WORKER_SCHEDULER_ENABLED=true` needs `HTM_DB_PARTITION_DSN` (Secrets Manager; same server and database as `HTM_DB_DSN`, the account of §10, `tls=true`). Outside dev it does not start without it, or when both settings use one account.
Behind ProxySQL the DSN names port 6033, and **both** ProxySQLs must know this account (`mysql_users`, hostgroup 10); otherwise the job fails with 1045. Never point it at one MySQL server: after a failover that is the wrong one. `infra/ha` does not have this account yet. [UNTESTED DESIGN]

Without the job nothing is lost: rows go to `pmax` and the hash chain stays valid. But every later split must copy those rows while audit writes wait, and old months can no longer be dropped quickly.

Low, Exhausted: look for the log line `job failed` with `"job":"audit_partitions"` (`htm_medico_job_failed_total{job="audit_partitions"}` counts them).
| Error | Meaning and action |
| --- | --- |
| 1142 (command denied) | the partition account lacks ALTER on `audit_log`: §10 |
| 1045 or 1044 (access denied) | wrong password, host or database in `HTM_DB_PARTITION_DSN`; or the grant is missing, without which the account cannot open the database |
| `x509: ...` | the certificate of MySQL is refused. This account uses the CA of `HTM_TLS_CA_FILE` like every other connection of the worker (§1a), so the other connections normally fail too |
| 1205 (lock wait timeout) | a transaction kept `audit_log` open during all five attempts (1 s each, 10 s apart). Find it: `SELECT * FROM sys.schema_table_lock_waits;` and `SELECT trx_mysql_thread_id, trx_started FROM information_schema.innodb_trx ORDER BY trx_started;`. **Leave the walks of the audit checks alone** (`audit_checkpoint`, `audit_full_walk`, `audit-checkpoint-start`): they read `audit_log` in short parts with statements that begin `SELECT id, created_at, actor_type`, are a harmless cause, and give way by themselves. End another one if it is safe. The job tries again within 24 h, or when the worker restarts |
| `too much data in partition pmax` | the job was down until after the last month, and pmax holds more than 10,000 rows or 64 MiB of `before_json` and `after_json` (one row may hold 128 KiB). Split by hand, see below |
| `more than 24 months are missing` | the clock of the worker is wrong, or an old database was restored. Correct the clock first |
| `must end with a month and then pmax`, `not the start of a month`, `is not a date` | somebody changed the partitions by hand. Compare with `SHOW CREATE TABLE audit_log` and ask the backend owner |
| `the application account does not see the added partitions` | the two settings point to different databases. The first run adds the months to the wrong one; later runs show the same text with error 1517 (duplicate partition name). Correct `HTM_DB_PARTITION_DSN` and restart the worker; the extra empty months in the other database do no harm. With 1517 and equal databases, somebody gave a partition the name of another month: compare with `SHOW CREATE TABLE audit_log`. Another cause: `HTM_DB_DSN` was answered by a **replica that lags** and does not have the split yet. Then `SHOW CREATE TABLE audit_log` on the primary shows the months, and a later run ends without an error; correct the ProxySQL routing, because `HTM_DB_DSN` must always reach the primary |
| `rows in pmax` with `invalid connection` | the job sums the size of at most 10,001 rows and gives up when the answer takes longer than 30 s (read timeout of the connection). That much data is also too much to split: treat it like `too much data in partition pmax`. If pmax is small, the connection itself broke: the next run tries again |

MetricAbsent: no worker with the scheduler runs, or its account cannot read the list (needs SELECT on `audit_log`).

**Split by hand** (owner approval in production). All audited changes wait until it ends. Measured on a laptop: 10,000 rows of 1 KB in 0.05 to 0.4 s, 500 rows with 60 MB in 0.5 s; try it on a restored copy first. Stop the worker and choose a quiet hour. Name every missing month up to three months ahead, each with the first instant of the next month. **Enter the statements one by one, not as one block:** look at the two numbers first, and start `ALTER TABLE` only after `SET SESSION` says `Query OK`, in the same connection (start the client with `--skip-reconnect`; after a new connection enter `SET SESSION` again); without that limit it would wait for the table for up to a year (default of `lock_wait_timeout`) and block every audited change meanwhile.
```sql
SELECT partition_name, partition_description FROM information_schema.partitions
 WHERE table_schema = DATABASE() AND table_name = 'audit_log' ORDER BY partition_ordinal_position;
-- application account; reads every row of pmax. The mysql client has no limit of 30 s, the job has one.
SELECT COUNT(*) AS n, ROUND(COALESCE(SUM(COALESCE(JSON_STORAGE_SIZE(before_json), 0) + COALESCE(JSON_STORAGE_SIZE(after_json), 0)), 0) / 1048576) AS mib
  FROM audit_log PARTITION (pmax);
SET SESSION lock_wait_timeout = 1;                    -- partition account; on error 1205 repeat later
ALTER TABLE audit_log ALGORITHM=INPLACE, LOCK=SHARED, REORGANIZE PARTITION pmax INTO (
  PARTITION p202704 VALUES LESS THAN ('2027-05-01 00:00:00.000'),
  PARTITION p202705 VALUES LESS THAN ('2027-06-01 00:00:00.000'),
  PARTITION pmax    VALUES LESS THAN (MAXVALUE));
```
A client that disconnects does not end the statement: check `SHOW PROCESSLIST` before you repeat it. Replicas repeat the copy and lag for as long. Then start the worker and check that the alert clears.

[VERIFIED 23/12/2026 on mysql:8.4.11 in a container, by `apps/api/internal/platform/audit/partitions_integration_test.go`: rights, two jobs at once, a blocked table, an outage of months, rows moved out of pmax, chain valid.] [UNTESTED DESIGN: everything with replicas, ProxySQL and production volumes.]

## 6. Backup and restore {#backups}
- Tools: ADR 0017 (Proposed). Script: `infra/ha/backup/backup.sh`.
- Daily full: XtraBackup from the replica, refused unless it follows the server that ProxySQL names as the writer and is at most 60 s behind (a former primary that returns after a network cut has old data and looks like a primary), compressed, encrypted with `age` before it is written. [LOCAL PROOF 24/12/2026; no schedule, no upload to S3 yet]
- **Emergency, no replica to copy** (one server left after a failover, or both ProxySQLs down): `ha.sh backup <server> is-the-primary` copies the named server itself. No script can check this, so **a person must first confirm that it is the primary**: the last `post` line in `hook.log` on the Orchestrators names it, the other server is stopped or was made a replica, and `gtid_executed` contains the newest writes. It refuses when a ProxySQL that answers names another writer, and when the server follows another one. It costs the primary disk and network load. Return to the normal backup as soon as the replica is back. **[VERIFIED] on 24/12/2026** on the local stack with both ProxySQLs stopped: the primary was copied in 3 s and restored with the same checksum (1 row); the replica was refused. Its message then wrongly says that the server "does not follow the primary"; it means that the server is a replica
- Binary logs: `mysqlbinlog --raw` from **both** servers, encrypted, in `binlog/<server id>/<start>/`, so nothing changes after a failover. A rebuilt server gets a new id and so a new folder. When the logs of a server start again at `binlog.000001` for another reason, it gets a new `<start>` folder. A shipped file is never overwritten. Run it every 60 s; alert at 4 min. [LOCAL PROOF of one run; no schedule, no S3]
- Both write `htm_medico_backup_last_success_timestamp_seconds{kind="mysql_full"|"mysql_binlog"}` (binary logs: one per `server`, so one dead server is not hidden by the other) as files for the node_exporter textfile collector. Not yet scraped.
- **"logs expired before they were shipped"** (exit code 4 of `backup.sh binlog` and `ha.sh binlog`; exit code 1 means that a server was not shipped at all): the shipped logs of this server have a hole, and a restore from them cannot pass it. The replica writes the same transactions to its own logs, which are shipped too; whether these can close the hole was not tested. **Take a new full backup now.** The metric `mysql_binlog` stays old and `HtmMedicoBinlogShippingStale` goes on until that backup exists; the newer logs are shipped all the same. If the server is a former primary, the report of lost writes says `NOT PROVEN` for good. [LOCAL PROOF 24/12/2026]
- **The private key** opens every backup and is not on the database hosts. It belongs in Secrets Manager plus one offline copy with a named person: [OWNER INPUT]. Without it no backup can be read.
- Retention: fixed and short (plan: erasure and backups); value [OWNER INPUT: for example 35 days]. After any restore, **re-apply erasures** (anonymisation jobs) before reopening. The audit check then reports a mismatch, because newer rows are gone: `audit-checkpoint.md` section 5.
- **Restore drill** (quarterly, first one before launch; run on a temporary instance, never over production):
  1. Launch a temp host via Terraform in UAT account scope, tag `Project=htm-medico`, `Env=uat`.
  2. `backup.sh restore <file>` decrypts, unpacks and prepares; start MySQL without a network on the result; `backup.sh replay <server id>/<start> '<UTC time>'` replays the binary logs. It refuses a time later than the last complete shipment, and logs whose shipment was never complete. If these are all there is: `backup.sh replay <server id>/<start> '<UTC time or empty>' unproven` replays what is there, says `NOT PROVEN` and ends with exit code 3: writes after the last log are missing without a list. It stops when a file number is missing or the restored server lacks transactions from before that folder.
     **Which folder:** the newest one of the server that is primary now. It also holds what it received as a replica. If that server was itself rebuilt after the full backup, replay stops and names what is missing: replay the newest folder of the other server from before that rebuild first. [One folder: LOCAL PROOF. Two in a row: UNTESTED DESIGN]
     [LOCAL PROOF 24/12/2026: full backup of 122 MB with 80,000 rows plus 5,000 rows from the binary logs, back to the moment before a wrong DELETE, same checksum, 8 s. Real data will take longer: measure it]
  3. Record elapsed time (RTO target 60 min total) and the gap between last binlog and the restore point (RPO target 5 min).
  4. Row-count and checksum a sample of tables against the primary; run the API smoke test against it.
  5. Destroy the host; log results in `docs/runbooks/drill-log.md` (to create at first drill).
- **PITR:** restore full backup, then replay binlogs with `mysqlbinlog --stop-datetime='<UTC time>' | mysql` (or GTID ranges) to just before the bad event. Use UTC. Set `max_allowed_packet=1G` on the client **and** the restored server: with the default, one transaction over 64 MB stopped our first restore. Prefer restoring to a side instance and copying back the affected rows rather than rewinding production. Owner approval required. [LOCAL PROOF 24/12/2026]

## 7. Upgrade
Minor: rolling, replica first, then planned `graceful-master-takeover`, then the former primary. Major (8.4 to next LTS): test restore of production backup on the new version, `mysqlsh util.checkForServerUpgrade`, upgrade replica, switchover, upgrade old primary. Schema changes via gh-ost/pt-osc only (plan §8). Check exporter metric names after any upgrade. [UNTESTED DESIGN]

## 8. Drill cadence
Local, any time: `infra/ha/ha.sh` (one drill takes one to three minutes; `mysql-ready*` show what `/health/ready` says meanwhile). Record results in `drill-log.md`.
Failover drill: before launch (release gate) and quarterly; restore drill: before launch and quarterly; PITR rehearsal: twice a year; ProxySQL member and Orchestrator leader loss: each at the first failover drill and yearly.

## 9. Open items
[OWNER INPUT] approve ADR 0016 and 0017, a second replica or not, retention days, holder of the offline backup key, on-call names. [OPS] stop the old instance from the hook, S3 upload and schedule, verified TLS, all with AWS access.

## 10. Least-privilege grants {#grants}
Accounts of the data tier, one per job, TLS required, only from the private network: `htm_medico_repl` (replication and clone), `htm_medico_orchestrator`, `htm_medico_monitor` (ProxySQL), `htm_medico_backup`, `htm_medico_binlog`. Exact grants: function `accounts` in `infra/ha/ha.sh`. [LOCAL PROOF 24/12/2026: none of them can read an application table with SELECT.] Three are still powerful, protect their passwords like the one of root: `htm_medico_repl` and `htm_medico_binlog` receive every change through the binary log, and `htm_medico_repl` can also clone the whole server (`BACKUP_ADMIN`); `htm_medico_orchestrator` can change global settings, make any server writable and redirect replication (`SYSTEM_VARIABLES_ADMIN`, `REPLICATION_SLAVE_ADMIN`).

Application account:
[UNTESTED DESIGN] Grants for the application user on the protected tables, checked by reading the migrations, `apps/api/queries` and the Go SQL on 2026-12-22. Not run against a server.

| Table | Grant | Never | Why (source) |
| --- | --- | --- | --- |
| `audit_log` (migration 0004) | SELECT, INSERT | UPDATE, DELETE | the writer inserts, the chain verifier selects (`platform/audit`) |
| `audit_chain_head` (migration 0113) | SELECT, UPDATE | INSERT, DELETE | needed by every audit write: `SELECT ... FOR UPDATE`, then UPDATE. 0113 asks for INSERT, but only the migration inserts |
| `approval_decisions` (migration 0322) | SELECT, INSERT | UPDATE, DELETE | `InsertDecision`, `ListDecisions` (`queries/approval/decisions.sql`) |
| `approval_document_barred` (migration 0325) | SELECT, INSERT | UPDATE, DELETE | who may not approve a document: insert, list, count (`queries/approval/requests.sql`) |
| `approval_document_locks` (migration 0326) | SELECT, INSERT, UPDATE | DELETE | one lock row per document, taken first by a submission and a change (`queries/approval/requests.sql`) |
| `encryption_key_checks` (migration 0115) | SELECT, INSERT | UPDATE, DELETE | one check value per encryption key and version, written once and compared at every start of the API, the worker and `htm-medico-bootstrap` (`queries/identity/key_checks.sql`). No other account needs it |
| `retention_run` (migration 0330) | SELECT, INSERT, UPDATE | DELETE | insert, latest, checkpoint and finish (`queries/retention/retention_run.sql`, `retention/store.go`) |

```sql
-- Placeholders: <db>, <env>, <app-host>. Run as the DBA after migrations; production needs the owner's approval.
-- Each line needs its migration first: a table grant on a missing table fails with error 1146. Check goose_db_version.
GRANT SELECT, INSERT         ON `<db>`.`audit_log`          TO 'htm-medico-<env>-app'@'<app-host>';   -- needs 0004
GRANT SELECT, UPDATE         ON `<db>`.`audit_chain_head`   TO 'htm-medico-<env>-app'@'<app-host>';   -- needs 0113
GRANT SELECT, INSERT         ON `<db>`.`approval_decisions` TO 'htm-medico-<env>-app'@'<app-host>';   -- needs 0322
GRANT SELECT, INSERT         ON `<db>`.`approval_document_barred` TO 'htm-medico-<env>-app'@'<app-host>'; -- needs 0325
GRANT SELECT, INSERT, UPDATE ON `<db>`.`approval_document_locks` TO 'htm-medico-<env>-app'@'<app-host>'; -- needs 0326
GRANT SELECT, INSERT         ON `<db>`.`encryption_key_checks` TO 'htm-medico-<env>-app'@'<app-host>'; -- needs 0115
GRANT SELECT, INSERT, UPDATE ON `<db>`.`retention_run`      TO 'htm-medico-<env>-app'@'<app-host>';   -- needs 0330
SHOW GRANTS FOR 'htm-medico-<env>-app'@'<app-host>';
```
- **Do not also grant UPDATE or DELETE on `<db>.*` or `*.*`.** MySQL adds privileges together, so a schema-wide grant defeats these table grants. Grant every other table by name, and add new tables with their migration.
- Migrations need DDL rights: use a separate migration user, never the application user.
- Partitions of `audit_log` (§5.6) have an account of their own, with one right on one table. The application account gets nothing new. [Rights VERIFIED 23/12/2026 on mysql:8.4.11 in a container]
  ```sql
  CREATE USER 'htm-medico-<env>-partition'@'<worker-host>' IDENTIFIED BY '<from Secrets Manager>' REQUIRE SSL WITH MAX_USER_CONNECTIONS 2;
  GRANT ALTER ON `<db>`.`audit_log` TO 'htm-medico-<env>-partition'@'<worker-host>';   -- needs 0004
  ```
  Behind ProxySQL MySQL sees the ProxySQL hosts as the client: `<worker-host>` and `<app-host>` are then their addresses, for both ProxySQLs, and `MAX_USER_CONNECTIONS` counts the connections that ProxySQL keeps open. [UNTESTED DESIGN]
  It cannot read, add, change or delete rows, nor drop or empty a partition (that needs DROP). What remains: ALTER also allows changing or dropping a **column** of `audit_log`, and MySQL has no smaller right for partitions. Give the secret only to the worker. Never add DROP, and grant nothing on `<db>.*`.
- Verify in UAT: as the application user, `UPDATE audit_log SET action = action WHERE 1 = 0` and `DELETE FROM retention_run WHERE 1 = 0` must both fail with error 1142; then run the API and worker tests.
