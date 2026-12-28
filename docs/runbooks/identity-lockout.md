# Runbook: sign-in lockout and Redis outage (503)

Status: Draft v0 · Owner: [OPS OWNER] · Plan: P2-03, `docs/specs/identity.md` P7 and 9.4 (DEC-9, DEC-25).
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. As of this draft nothing below is verified on real hosts except where a line says [VERIFIED]. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and topology
Sessions, pre-authentication state and failed-login counters live in Redis. If Redis fails, sign-in and session checks answer **503 `service.unavailable`** on purpose (fail closed). Locks are also stored in MySQL (`users.locked_until`), so they survive a Redis restart. A locked user sees the normal "invalid credentials" answer (`auth.invalid_credentials`), never a lock message and never a 503.

## 2. Health signals
- `redis_up`; API 5xx ratio; `GET /health/ready` (503 when Redis fails, no MySQL server that takes writes is reachable (mysql.md §5.1a), or the encryption keys are not checked yet; the failing name is only in the log `readiness check failed`).
- API log `identity dependency failed`, field `op`: `lockout reserve`, `lockout check`, `lockout record`, `lockout complete` and `preauth issue` point to Redis; `user lookup` and `factor lookup` point to MySQL.
- `audit_log` action `identity.login.failure`.

## 3. Alerts
HtmMedicoRedisDown (page), HtmMedicoRedisMetricsAbsent (page), HtmMedicoApi5xxRateHigh (page). No alert exists for a rise in lockouts: the lockout code exposes no metrics (gap).

## 4. Failure modes
Redis down or unreachable; failover to an address the API does not use; one user locked; many users locked (attack or a broken client); password-hash queue full (503 while Redis is healthy); Redis data lost.

## 5. Recovery (all steps [UNTESTED DESIGN])
### 5.1 Sign-in returns 503 {#sign-in-503}
1. Check `op` in the log. MySQL: go to mysql.md §5. Redis: continue.
2. Restore Redis (redis.md §5). Every API instance fails readiness during the outage, so the load balancer may show no healthy targets: do not replace API hosts for this.
3. An API configured for Sentinel (`HTM_REDIS_SENTINEL_MASTER`, `HTM_REDIS_SENTINEL_ADDRS`; redis.md §1a) follows a failover by itself. One with only `HTM_REDIS_ADDR` does not: confirm that the address reaches the new master, if not correct it, and restart API instances one at a time.
4. 503 on sign-in with Redis and MySQL healthy and no `identity dependency failed` line: the password-hash queue is full. Look for a login flood and check CPU.
5. Never bypass the check, and never `FLUSHALL` in production without owner approval (it signs everyone out).
6. Verify: `/health/ready` is 200, a test account can sign in, the 5xx ratio falls.

If Redis data was lost: everyone signs in again and failure counters restart at zero. Existing locks still apply from MySQL. Tell support.

### 5.2 One user locked {#user-locked}
1. Rule: 5 consecutive failures in 15 minutes lock the account for 15 min, then 1 h, then 24 h for repeats. The level resets 24 h after the last lock ended.
2. Confirm identity by the support procedure before discussing the account. Do not confirm to an unverified caller that it is locked.
3. Wait for expiry, or an administrator unlocks the user (`POST /v1/users/{id}/unlock`, permission `user.unlock`, reason required, no step-up; the lockout level is kept).
4. Deleting the Redis key does not unlock (MySQL still holds the lock). Do not edit `users` by hand: it bypasses the audit log.

### 5.3 Many users locked {#mass-lockout}
Treat as a possible attack. Compare failure times and request ids, apply edge rate limits, and do not mass-unlock while it continues. Escalate, and use `breach-response.md` if any account was accessed.

### 5.4 Redis Cluster is not supported {#redis-cluster}
Do not move identity to Redis Cluster mode. The session revoke script (`internal/identity/session/store.go`) is passed only the user's index key and deletes a session key it reads from that index. In Cluster mode that key can be on another node, so the script can fail and **a session may stay live after revocation**. Session writes also change both keys in one transaction, which Cluster refuses across slots. Use a single master with replicas; Cluster needs a code change first (for example shared hash tags) and tests.

### 5.5 The only administrator lost phone and recovery codes {#admin-mfa-break-glass}
Only when no other active administrator exists (otherwise use `POST /v1/users/{id}/mfa/reset`). Needs approved server access and the owner's knowledge; the reason is audited.
1. On the deploy console with the instance role (same environment as the API keys): `HTM_BREAKGLASS_MODE=mfa_reset HTM_BOOTSTRAP_EMAIL=<their address> HTM_BREAKGLASS_REASON="<why, ticket, at least 15 characters>" htm-medico-bootstrap`. Put values in the environment, never in arguments.
2. A locked administrator is not an active one: while the lock lasts the command refuses. After the lock time has passed, one correct password sign-in (it stops at the second factor) makes the account active again; then run the command. The command refuses an address that is not an active administrator or when another active administrator exists, and prints no address or secret. Exit codes: 0 the factor is reset and all sessions ended; 2 bad input (reason under 15 characters, bad address, missing variables); 3 refused (not an active administrator, or another active administrator exists); 4 the reset is already done and audited but ending the live sessions failed (Redis): run the same command again; 1 failure, see the error log.
3. The administrator signs in with their password and registers a new phone. They receive a notice by email; the other administrators get an alert; the audit log holds `identity.breakglass.mfa_reset`.
4. Check the audit entry and the outbox events were produced. Never edit `mfa_factors` by hand. [UNTESTED DESIGN on real hosts]

## 6. Backup/restore
Restoring an old Redis snapshot can bring back sessions revoked since it was taken. Prefer starting empty; otherwise get the security owner's approval.

## 7. Upgrade
Follow redis.md §7. Afterwards test sign-in, sign-out and refusal of a revoked session in UAT.

## 8. Drill cadence
With the Redis failover drill (before launch and quarterly): stop Redis in UAT, confirm sign-in gives 503 and never succeeds, restore, confirm recovery.
