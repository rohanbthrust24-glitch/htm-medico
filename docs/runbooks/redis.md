# Runbook: Redis with Sentinel

Status: Draft v0 · Owner: [OPS OWNER] · Plan: §8.10 (Redis: sessions and cache rebuildable, persistence for warm-up), Sentinel chosen.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. **[LOCAL PROOF 24/12/2026]** = executed with `infra/ha` in containers on one laptop (`drill-log.md`). Nothing below is verified on real hosts. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and topology
Sessions, rate limits, cache of slow-changing reference data, and (P9) latest device state. One master + **2 replicas** + 3 Sentinels across AZs, key prefix `htm-medico:<env>:`. AOF everysec and RDB snapshot enabled for warm-up. Redis is not the system of record for business data. [LOCAL PROOF 24/12/2026]

Two replicas are needed, not one: `min-replicas-to-write 1` makes a master that is cut off refuse writes after about 5 s, and with a single replica it would also stop all writes after every failover.

Accounts (`infra/ha/redis/users.acl.tmpl`): the application uses `default`, limited to its key prefix and without administrative commands, because these files were written before the application had a setting for a user name (`HTM_REDIS_USERNAME`, §1a). A named user is the better choice outside this local stack. The API and worker tests have not run with these limits yet.

## 1a. Client settings (API and worker)
| Setting | Meaning |
| --- | --- |
| `HTM_REDIS_SENTINEL_MASTER` | master name, for example `htm-medico-<env>-redis` |
| `HTM_REDIS_SENTINEL_ADDRS` | `host:port` of every sentinel, comma-separated |
| `HTM_REDIS_SENTINEL_PASSWORD` | only when the sentinels themselves require a password (secret, from SSM) |
| `HTM_REDIS_USERNAME`, `HTM_REDIS_PASSWORD` | ACL user and its password (secret, from SSM). Without a user name the password is that of the `default` user. Used for Redis only, not for the sentinels |
| `HTM_REDIS_TLS` | `true`: TLS 1.2 or newer to Redis **and** to the sentinels, certificate and host name verified. Required in UAT and production |
| `HTM_TLS_CA_FILE` | PEM file with the private CA of MySQL, Redis and Redpanda (mysql.md §1a) |

- Set either `HTM_REDIS_ADDR` (one server) or the two Sentinel settings, never both: the process refuses to start.
- TLS to one Redis server (ACL user) and through one sentinel works, and is refused with a wrong CA or a wrong name. For Redis itself an expired certificate, TLS 1.1 and a server without TLS are refused too. [VERIFIED 2026-12-24 on redis:7.4.12 in the integration tests; a failover over TLS and our own hosts are not tested]
- With TLS the sentinels must hand out host names, not IP addresses, or the certificate check fails: `sentinel resolve-hostnames yes`, `sentinel announce-hostnames yes`, and the monitored master given by the name in its certificate. Sentinel and replication use TLS only with `tls-replication yes`.
- New certificate: replace the files, then `CONFIG SET tls-cert-file <file> tls-key-file <file>`. Clients reconnect by themselves. [VERIFIED 2026-12-24]
- `no answer over TLS` in the readiness log: the port is unreachable, or it is the port without TLS (Redis does not answer a TLS handshake there).

## 2. Health signals
`redis_up`, `redis_connected_slaves`, `redis_memory_used_bytes / redis_memory_max_bytes`, `redis_evicted_keys_total`, `redis_connected_clients`, `redis_master_repl_offset` lag, Sentinel `sentinel_masters`, quorum OK. Dashboard: "HTM Medico MySQL Redis Redpanda".

## 3. Alerts
HtmMedicoRedisDown (page), HtmMedicoDiskLow / DiskFillingSoon (AOF growth), HtmMedicoMonitoringTargetDown. Add alerts for memory above 80% and evictions once real traffic exists (gap).

## 4. Failure modes
Master loss (Sentinel failover), Sentinel quorum loss, memory exhaustion/eviction of sessions, AOF disk full, replica resync storm, client storms after failover, split-brain with min-replicas disabled.

## 4a. What can be lost {#loss}
Redis answers before a replica has the write, so **the last writes before a failure can be lost**, usually less than a second. The drills lost none of 19,003 and 28,199 writes; that is not a guarantee. For us:
- A logout or a revoked session: safe. The API checks every session in MySQL as well.
- A new session: the user signs in again.
- Counters for failed sign-ins and rate limits: can fall back by a few.
- Marker of a handled event: the event can be handled twice; handlers must accept that (ADR 0013).

## 5. Recovery {#redis-down}
1. Check Sentinel: `redis-cli -p 26379 sentinel get-master-addr-by-name htm-medico-<env>-redis`. Sentinel promotes automatically after `down-after-milliseconds` (5 s) plus election. [LOCAL PROOF 24/12/2026: writes stopped for 6.4 s when the master died and 7.2 s when it was cut off the network; one run each]
2. The API and the worker follow the new master by themselves when they are configured for Sentinel (§1a); in the integration test, which waits only 1 s before it calls a master dead, the client was back about 2.4 s after a failover. If an instance does not recover, check that its settings name all sentinels and the right master, then restart instances one at a time. An instance with only `HTM_REDIS_ADDR` does **not** follow: correct the address and restart it. Then check `/health/ready` is 200 and login works. Sign-in answers 503 until Redis is back. Do not switch to Cluster mode.
3. Old master returns as replica automatically; if it does not, `REPLICAOF` the new master. Do not delete its data dir first.
4. If total loss: start empty Redis. Effects: all users logged out, caches cold (DB load rises; watch pool saturation), rate-limit counters reset. This is acceptable by design; inform support.
5. Memory pressure: identify big keys (`redis-cli --bigkeys` on a replica), check TTL discipline; do not `FLUSHALL` in prod without owner approval (logs everyone out).

## 6. Backup/restore
RDB copied daily to S3 (`htm-medico-<env>-redis-backup-<account-id>`, KMS) for convenience only. Restore: stop Redis, place `dump.rdb`, start, verify `DBSIZE`. Sessions contain no personal data beyond ids (verify in P1 review). Drill: restore from RDB to a temp host once before launch. [UNTESTED DESIGN]

## 7. Upgrade
Replica first, wait for sync, Sentinel `failover`, then upgrade old master. Check client library compatibility. Local compose runs 8.12.2; the Go integration tests passed on it on 2026-12-22. UAT and production stay on the 7.4 line until an ADR says otherwise. [UNTESTED DESIGN]

## 8. Drill cadence
Local, any time: `infra/ha/ha.sh drill redis-kill` and `redis-partition`. Master-kill failover: before launch and quarterly (combine with MySQL drill day). Sentinel-quorum-loss tabletop: yearly.
