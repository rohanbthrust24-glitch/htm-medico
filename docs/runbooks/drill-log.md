# Drill log

Every failover and restore drill, newest first. Legend for runbooks: a local drill proves behaviour, only a drill on UAT or production hosts proves times.

## 24/12/2026 · local, `infra/ha` · READY-PRIMARY, readiness needs a writer
New drills `mysql-ready`, `mysql-ready-stuck`, `mysql-ready-proxies`. The real API and worker run behind the two ProxySQLs, with the database as their only dependency (no Redis, no sign-in) and without TLS. A prober asks `/health/ready` and `/health/live` every 100 ms.

| Drill | What happened | First 503 after the loss | Not ready |
| --- | --- | --- | --- |
| mysql-ready, 1st run | primary killed, automatic failover | 0.09 s | API 4.20 s, worker 4.15 s |
| mysql-ready, 2nd run | the same with the roles changed | 0.06 s | 4.11 s each |
| **mysql-ready-stuck** | the replica had received only a part of the last transaction, primary killed: **nobody promoted**; by hand after 60 s, which took another 61 s (00:54:42 to 00:55:43) | 2.8 s | 1 min 58 s, 200 again 0.03 s after the end of the promotion |
| mysql-ready-proxies, 1st run | both ProxySQLs killed, started again after 5 s | API 0.01 s, worker 1.1 s | API 6.12 s, worker 5.10 s |
| mysql-ready-proxies, 2nd run | the same | API 2.1 s, worker 0.14 s | API 4.22 s, worker 6.17 s |

- `/health/live` answered 200 all the time. The slowest answer took 1.01 s.
- While nobody was promoted, ProxySQL still answered a ping on port 6033 with "mysqld is alive". `htm_medico_db_writer_up` was 0 and `htm_medico_db_replica_up` 1 in both processes: the two alerts are distinct.
- The first run of `mysql-ready-stuck` proved nothing and said so: the replica had received whole transactions and only not applied them yet, and Orchestrator promoted it normally. Only a **partly received** transaction blocks the failover. The drill now waits until everything else is applied.
- The promotion by hand took 61 s, against about 1 s in the first drill of this kind (fourth round below). Probably `STOP REPLICA` waited for the rest of the half-received transaction (not tested); this run did not time the statements one by one.

## 24/12/2026 · local, `infra/ha` · P1-07b, proof of the changed backup script
Same place, versions and method as below, from a copy of the tree of the follow-up.

| Drill | Result |
| --- | --- |
| mysql-restore | 166 MB backup, 85,003 rows, same checksum, 8 s |
| mysql-backup-failure | no half file kept |
| mysql-kill | stalled 5.68 s, 16,614 acknowledged, 0 lost |
| logs of the primary purged before they were shipped | the two missing transactions named, metric old in both runs; renewed after a new full backup, which held both writes |
| `replay` of a history without a complete shipment (file `shipped` removed by hand) | refused; with `unproven` replayed, `NOT PROVEN`, exit code 3 |

## 24/12/2026 · local, `infra/ha` · P1-07b, follow-up after the fifth review
Same place, versions and method as below. `ha.sh test` is new: 31 checks of `backup.sh` with stubs instead of servers, all passed.

| Drill | What happened | Result |
| --- | --- | --- |
| former primary returns after a network cut | writable, without replication; then `ha.sh backup` | refused, metric unchanged. After its rebuild the backup works |
| `rejoin` killed between the clone and the new server id | the server came back with its old id and without the lost writes; `rejoin` again | the second run noticed it and gave a new id. The first list of lost writes stayed; the report from the store is the same and complete |
| report with ids that end in 0x00 | an UPDATE and an INSERT, the only writes missing | both with their full 16 bytes |
| mysql-missing | 22,823 acknowledged, stalled 10.01 s, 2.79 s and 3 times 1 s | 4,200 lost; the 4,204 missing transactions listed exactly, before and after the rebuild and with the roles changed back |

Under this load `STOP REPLICA` stopped inside a transaction three times out of four in this run. That is the state in which Orchestrator promotes nobody (ADR 0016).

## 24/12/2026 · local, `infra/ha` · P1-07b, fifth round after review
Same place, versions and method as below. The report of lost writes now says `complete` only when that is proven. Before, it said `transactions=0 ... complete` when the old server could not be reached.

| Drill | What happened | Stalled | Acknowledged | Result |
| --- | --- | --- | --- | --- |
| **mysql-missing** | as in the fourth round, plus a report while the old server is down | 10.01 s, 3.36 s and 1 s | 22,086 | **4,561 lost.** Old server down: `INCOMPLETE`, exit code 3. Old server up, after its rebuild, and as primary again: exactly the 4,565 missing transactions, complete |
| | first run, stopped by its own check | 10.01 s, 2.16 s | 24,117 | 4,276 lost. **The report named a wrong key:** byte 0x0C was shown as 0x66. Fixed; all 256 byte values are now tested against real output |
| report on changed copies of the store | log ends 1,001 transactions too early; log ends inside a transaction; `before.gtids` with transactions that no log holds | | | all three `INCOMPLETE`, with the missing transaction numbers |
| mysql-backup-failure | now also checks that the backup failed for the intended reason | | | no half file kept |
| mysql-restore | larger data | | | 247 MB backup, 165,266 rows, same checksum, 14 s |
| mysql-kill, mysql-partition, mysql-switch | now also check that **both** ProxySQLs name only the new primary | 3.47 s; 7.52 s; 0.79 s | 17,289; 27,528; 12,033 | 0 lost each. After the network cut the old primary was still writable; neither ProxySQL knew it any more |
| mysql-proxy | now kills the ProxySQL that has the clients | 0.09 s | 11,279 | 0 lost |
| mysql-no-proxy | both ProxySQLs dead, then the primary killed | until repaired | | `NOT FENCED` logged, no promotion |
| redis-kill, redis-partition | now also check that another server became master | 6.42 s; 7.14 s | 19,336; 29,999 | 0 lost each |

Replication stopped inside a transaction again in one of these runs (a plain `STOP REPLICA` under load); the drill noticed and tried again.

## 24/12/2026 · local, `infra/ha` · P1-07b, fourth round after review
Same place, versions and method as below. **The automatic replay of lost writes (`recover`) is removed;** the `mysql-recover` results below are history. `ha.sh missing` only reports.

| Drill | What happened | Stalled | Acknowledged | Result |
| --- | --- | --- | --- | --- |
| **mysql-missing** | replication stopped for 25 s, primary killed, old server rebuilt; two of four changed rows were changed again on the new primary | 10.01 s, then 3.18 s | 26,180 | **5,156 lost.** The report lists exactly the 5,160 missing transactions (5,156 inserts, 2 UPDATE, 2 DELETE) and marks the 2 rows changed since; same with the rebuilt server as primary; `gtid_executed` of the primary unchanged by the report |
| | full backup and the old logs in a side instance | | | the lost UPDATE and DELETE are visible there |
| **mysql-missing**, first run | replication was stopped in the middle of a transaction, then the primary killed | until promoted by hand (about 7 min, with the search for the cause) | 7,711 | **no automatic failover:** `no drainable candidate replica`. Way out: `mysql.md` §5.1 step 4. The drill now stops replication between two transactions |
| mysql-kill | primary and one Orchestrator killed | 3.42 s | 19,177 | 0 lost |
| mysql-backup-failure, mysql-restore | changed backup script | | | no half file kept; 164 MB backup, 85,000 rows, same checksum, 17 s |

## 24/12/2026 · local, `infra/ha` · P1-07b, third round after review
Same place, versions and method as below. Changed: `recover` compares before it applies, a rebuilt server gets a new id, backups are flushed to disk, Redpanda's admin API needs a login.

| Drill | What happened | Stalled | Acknowledged | Result |
| --- | --- | --- | --- | --- |
| **mysql-recover** | 4,912 writes lost, plus an UPDATE and a DELETE of rows that the new primary changed later | | 25,632 | all: **refused, nothing changed**, both rows and transactions listed; the rest, with the rebuilt server as primary again: 4,912 back, newer values kept, writes paused for 13 s |
| | the same recovery again; recovery after a `CREATE TABLE` | | | refused, nothing changed |
| | first run (its last step asked for the wrong transactions and was corrected) | | | 5,123 back, pause 17 s |
| mysql-kill | after two role changes and with a new server id | 2.86 s | 19,279 | 0 lost |
| mysql-no-proxy | both ProxySQLs dead, then the primary killed | until repaired | | `NOT FENCED` in the hook log, no promotion; repaired by the drill |
| mysql-backup-failure, mysql-restore | same as in the second round, final script | | | no half file kept; 122 MB backup, 85,000 rows, same checksum, 8 s |
| redpanda-kill | broker leading 3 of 6 partitions killed, admin API with login | 29.74 s | 5,491 | 0 lost |

**What a client sees behind ProxySQL 3.0.14 when servers are gone** (`mysql-proxy-answers` and one manual test; for READY-PRIMARY and the branch `feat/REPLICA-FALLBACK-primary`):

| Situation | Ping | `SELECT 1` |
| --- | --- | --- |
| primary dead, no failover, port 6033 | **"alive"** | error 9001 after 10 s |
| both servers dead, port 6034 | **"alive"** | error 9001 after 10 s |
| hosts up, port 3306 refused, 6033 and 6034 | not tried | error 9001 after 10 s |
| both servers frozen (`docker pause`), port 6034 | not tried | **no answer at all** within 140 s, then the test was stopped: a client needs its own deadline |

- Error 9002 never came. That does not prove that it cannot.
- On port 6034 `SELECT 1` and a list query go to the same hostgroup (20): 6 of 6 each. In three sessions both were answered by the same server.
- A server that returns stays `SHUNNED` until a query needs it. `ha.sh status` can show that although all is well.

## 24/12/2026 · local, `infra/ha` · P1-07b, second round after review
Same place, versions and method as the first round below. Changed since then: backup script, failover hook, reader rules in ProxySQL, and the drill tool now fails when no write is acknowledged in the last 5 s.

| Drill | What happened | Stalled | Acknowledged | Result |
| --- | --- | --- | --- | --- |
| mysql-kill | primary and one Orchestrator killed | 4.46 s | 19,094 | 0 lost |
| mysql-partition | primary cut off for 40 s; fenced after 7.0 s | 9.16 s | 27,044 | 0 lost |
| mysql-switch | planned switch | 0.72 s | 15,253 | 0 lost |
| mysql-degraded | replication stopped for 25 s, then the primary killed | 10 s, then 3.05 s | 25,860 | **5,110 lost** |
| **mysql-recover** | same, then binary logs shipped, old primary rebuilt, shipped again, lost writes put back | | 25,804 | 5,108 lost, **all back** |
| | second run | | 27,441 | 5,289 lost, **all back** |
| | third run, final backup script | | about 26,900 rows | 5,305 lost, **all back**, and 2 that were never acknowledged |
| mysql-no-proxy | both ProxySQLs dead, then the primary killed | until repaired | | replica **not** promoted, `NOT FENCED` logged |
| mysql-stale-reads | replication stopped on the replica | | | reads on port 6034 moved to the primary and back |
| mysql-backup-failure | XtraBackup killed half way; ended without its success line | | | exit code 1, no file, no metric |
| mysql-restore | final scripts: full backup of 134 MB, 5,000 more rows, `DELETE` of all rows, back to the moment before | | | 85,000 rows, same checksum, **8 s** |
| redpanda-kill | broker leading 4 of 6 partitions killed | 29.96 s | 5,405 | 0 lost |

Checked by hand: replay refuses a missing file number and a folder whose earlier transactions the server lacks; a cut-off full backup fails and leaves nothing readable in the restore folder; with one server dead, `binlog` still copies the other, exits 1 and does not refresh the metric of the dead one.

Found and fixed in this round:
- A backup that died half way got a normal name. The same test against the old script left such a file.
- `CLONE` keeps the server id (since the third round the script replaces it) and restarts the binary logs at `binlog.000001`, so the next copy would have overwritten the only copy of lost writes.
- The first binary log after a clone does not say which transactions the clone brought. The first version of the gap check missed this; `gtid_purged` is now stored with every history.
- After a failover port 6034 had no server until the old primary was rebuilt.

## 24/12/2026 · local, `infra/ha` · P1-07b
Where: Docker Desktop on one arm64 laptop, 4 CPUs and 8 GB for all containers, other work running (load 17 to 30). Everything on one disk and one network, so no real latency between zones and no real host failure. By: Claude for the project owner.
Versions: MySQL 8.4.13, Orchestrator 4.32.1 (ProxySQL), ProxySQL 3.0.14, Redis 8.12.2, Redpanda v26.3.2, XtraBackup 8.4.0-8, age 1.4.0.
Method: `apps/api/tools/hadrill` writes with 4 parallel writers through the application's own client packages, gives up on a write after 5 s, and afterwards looks for every acknowledged write. "Stalled" is the longest time without an acknowledged write; for Redpanda it is the sum of all such times over 1 s.

| Drill | What happened | Stalled | Acknowledged | Lost |
| --- | --- | --- | --- | --- |
| mysql-kill | primary and one Orchestrator killed | 6.49 s | 11,221 | 0 |
| | | 4.96 s | 16,482 | 0 |
| | | at most 4.65 s (1) | 14,544 | 0 |
| | | 5.72 s | 12,822 | 0 |
| mysql-partition | primary cut off for 40 s, came back still writable, got no writes | 23.87 s (2) | 17,385 | 0 |
| | | 8.01 s | 19,932 | 0 |
| | | 7.90 s | 15,776 | 0 |
| | | 8.39 s | 21,702 | 0 |
| mysql-restart | primary killed and started at once | 2.40 s | 12,091 | 0 |
| mysql-switch | planned switch | 0.79 s | 13,917 | 0 |
| mysql-replica-loss | replica killed | 10.01 s | 15,945 | 0 |
| mysql-proxy | one ProxySQL killed | 0.07 s | 9,745 | 0 |
| **mysql-degraded** | replication stopped for 25 s, then the primary killed | 10 s (3) | 23,049 | **4,527** |
| | same again | 10.01 s, then 2.15 s for the failover | 25,424 | **4,506** |
| redis-kill | master killed | 6.43 s | 19,003 | 0 |
| redis-partition | master cut off for 40 s | 7.15 s | 28,199 | 0 |
| redpanda-kill | broker leading 2 of 6 partitions killed | 29.38 s | 4,816 | 0 |
| | same, first run (4) | about 29 s | 5,344 | 0 |
| redpanda-partition | broker leading 3 of 6 partitions cut off for 40 s | 37.76 s | 9,292 | 0 |
| redpanda-two | two of three brokers killed for 30 s | 35.4 s | 8,886 | 0 |

1. The longest gap began before the kill, so the failover itself took no longer than this.
2. Orchestrator needed 16 s for one step, stopping replication on the replica while that still tried to reach the lost primary. The old primary was already fenced after 7.6 s.
3. This is the semi-sync timeout after replication stopped, not the failover. In both runs the number of transactions that only the old primary had was exactly the number of lost writes.
4. Before the tool added up the gaps: six gaps of 4.4 to 5.2 s.

Restore (`mysql-restore`): full backup 95 MB, taken in 3 s from the running replica; 5,000 rows more; `DELETE` of all rows; restore to the moment before. 85,000 rows with the same checksum. Unpack and prepare 7 s, start 3 s, replay 5 s, **total 15 s**. In that run only the full backup was checked for the header of `age`, and the store was searched for one table name. Since the second round the drill checks the header of every backup file.

Session check (`mysql-session`): time zone, isolation level and lock wait time of the application arrive through ProxySQL; a `GET_LOCK` lease stays exclusive; reads on port 6034 go to the replica.

Found and fixed during the drills:
- The first restore stopped at a transaction over 64 MB (`max_allowed_packet`).
- Orchestrator could not log in to the replica after its automatic TLS detection had decided wrongly.
- The failover hook waited 3 s for the dead server (failover 9.2 s before the fix, two runs).
- Rebuilding the old primary would have deleted the only copy of lost writes; `rejoin` now refuses until told.
- One Redpanda partition run cut off a broker that led no partition and proved nothing. The drill now picks a leader.

Not covered in either round: hosts and zones of AWS, stopping the old primary through the AWS API, S3, verified TLS certificates, a full disk, slow networks, ProxySQL restart during a failover, loss of the Orchestrator majority, data of real size, the API and worker themselves under a failover.

Last round of P1-07b on 24/12/2026 (tree `657efe60`): `mysql-missing` with 25,316 acknowledged writes and 5,062 lost; the list named exactly the 5,066 missing transactions before the rebuild, after it and after switching back. Emergency backup with both ProxySQLs stopped: made in 3 s, restored with the same checksum (1 row only). `ha.sh binlog`: exit codes 0, 4 and 1 as documented. Two earlier tries were stopped because the disk was nearly full.
