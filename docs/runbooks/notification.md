# Runbook: notification delivery (email providers)

Status: Draft v0 · Owner: [OPS OWNER] · Plan: P3-03, design note `docs/specs/p3-notification.md`.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the plan and vendor documentation, never run on our infrastructure. As of this draft nothing below is verified on real hosts except where a line says [VERIFIED]. Every drill must flip steps to verified and date it.

On-call: primary [ON-CALL PRIMARY NAME], secondary [ON-CALL SECONDARY NAME], escalation [ESCALATION NAME], channel [CHAT CHANNEL], paging provider [PAGING PROVIDER] (names not yet known; plan §10.6 single-person risk applies). Hosts use `htm-medico-<env>-<component>` names; in production never run destructive steps without the owner.

## 1. Purpose and topology
The worker consumes `htm-medico.<env>.notification.send` (group `notification-send`), tries the enabled primary provider, then the fallback. Each provider has a circuit breaker held in memory per worker process: 5 consecutive failures open it, after 30 s one probe at a time is allowed, 2 successes close it (code defaults). A message is dead-lettered after 3 failed handler runs. Security emails depend on this path. [UNTESTED DESIGN: HTTP routes are not wired. SES and SMS adapters are not implemented.]

The group `identity-mail` turns these identity events into emails through the same service:

| Event | Email to |
| --- | --- |
| `identity.invite.requested`, `identity.password_reset.requested`, `identity.user.reactivated` | the user, with a link |
| `identity.email_change.requested` | a notice to the old address, then the link to the new one |
| `identity.password.changed`, `identity.mfa.enrolled` (only a new phone), `identity.mfa.reset`, `identity.user.locked` (not once the lock has ended), `identity.user.unlocked`, `identity.recovery_code.used`, `identity.refresh.reuse_detected` | the user |
| `identity.mfa.reset_alert`, `identity.role.privileged_granted`, `identity.session.kill_all` | every active administrator except the one who acted |

 It makes the one-time link at send time, so a replay never sends an old link. An event whose email has no template in the notification catalogue yet is not consumed; the worker logs the list at startup as `security emails are not sent for these events`. Today every event has one. Events that wait are held only by the retention of their topic and are lost after it. When consumption starts, the whole backlog that is still there is mailed at once: check the topic depth first and warn the users if it is large.

The group `customer-mail` turns `customer.export.ready` (with a link to the page `/customers/exports/<id>` of the web app) and `customer.export.failed` into an email to the administrator who asked for the export. The link grants nothing without signing in. An email that comes too late, after the 15 minutes of the file, is not sent: the administrator requests a new export. A requester who may no longer export gets no email.

Outside dev these eight topics must exist before the deployment (redpanda.md section 5a); the worker does not start without them:
- `htm-medico.<env>.customer.export.ready`
- `htm-medico.<env>.customer.export.ready.customer-mail.retry.1m`
- `htm-medico.<env>.customer.export.ready.customer-mail.retry.10m`
- `htm-medico.<env>.customer.export.ready.customer-mail.dlq`
- `htm-medico.<env>.customer.export.failed`
- `htm-medico.<env>.customer.export.failed.customer-mail.retry.1m`
- `htm-medico.<env>.customer.export.failed.customer-mail.retry.10m`
- `htm-medico.<env>.customer.export.failed.customer-mail.dlq`

Worker settings: `HTM_WORKER_CONSUMERS_ENABLED` (default on outside dev, off in dev), `HTM_APP_URL` (public https origin of the web app that links start with; required outside dev when consumers are on; in dev it may be `http://localhost:<port>` or `http://127.0.0.1:<port>`), and the same `HTM_IDENTITY_*` keys as the API. A worker with consumers on outside dev also needs `HTM_CUSTOMERS_CONTACT_RETENTION_MONTHS=12` (DEC-28; see retention.md), or it does not start and no email leaves.

## 2. Health signals
- Metrics (`internal/notification/metrics.go`): `htm_medico_notification_deliveries_total{channel,result}` (`sent`, `failed`, `rejected` = the message is at fault, `refused` = the provider refused this recipient, `skipped` = breaker open), `htm_medico_notification_provider_failures_total{channel,kind}`, `htm_medico_notification_provider_refusals_total{channel,kind}` (not charged to the breaker), `htm_medico_notification_all_providers_failed_total{channel}` and `htm_medico_notification_breaker_state{channel,role}` (0 closed or no provider, 1 half-open, 2 open).
- The breaker gauge is per worker process and changes only when that worker sends something: after the last mail of the day it keeps its last value.
- The queue framework gives `htm_medico_queue_consumer_failed_total{group,outcome}` for the groups `notification-send`, `identity-mail` and `customer-mail` and `htm_medico_queue_depth` for its DLQ.
- Table `notification_delivery` (one row per attempt, codes only) and the worker log line `notification attempt failed` (`provider_id`, `kind`, `code`).

## 3. Alerts
The series exist only while a worker runs with consumers enabled. Rules are tested with promtool only.

| Alert | Meaning | Go to |
| --- | --- | --- |
| HtmMedicoNotificationAllProvidersFailed (page) | at least 5 delivery runs in 15 m delivered nothing because providers failed or were circuit-open: password resets and invitations stop. One notification makes at most 3 runs, so at least two are affected | §5.2 |
| HtmMedicoNotificationAllRefused (page) {#all-refused} | at least 30 refusals in 30 m and nothing sent, for 10 m: the relay refuses everyone (sender, relay permission or account), not a few mistyped addresses (at most 6 refusals each). Check `result_code` with the query in §5.1 | §5.1 |
| HtmMedicoNotificationBreakerOpen (ticket) | a provider's breaker open for 15 m; the fallback may be carrying the traffic | §5.3 |
| HtmMedicoNotificationFailureRatioHigh (ticket) | over 20% of attempts failed in 30 m, with at least 10 attempts (placeholder thresholds) | §5.1 |
| HtmMedicoDlqDepth (ticket), HtmMedicoDlqDepthHigh (page) | messages that used up their retries | §5.1, redpanda.md §5.3 |
| HtmMedicoQueueConsumerStalled (page) | a record can be neither handled nor stored on a retry or DLQ topic, so delivery waits: check the brokers, the DLQ topic, its access rights and Redis | redpanda.md §5.3a |

Gap: with **no enabled provider** nothing is counted as failed. Only the DLQ alerts and the log line `no enabled provider` show it.

## 4. Failure modes
One provider down (fallback carries traffic); all providers down; breaker open; credentials rotated or revoked; field-encryption key wrong; no enabled provider; egress, DNS or TLS failure; bad recipient or template (permanent, straight to the DLQ).

## 5. Recovery (all steps [UNTESTED DESIGN])
### 5.1 Triage {#delivery-failing}
Summarise the last hour (read-only, approved access). Do not select `recipient_bidx`.
```sql
SELECT LOWER(HEX(provider_id)) AS provider, provider_kind, result, result_code, COUNT(*) AS n, MAX(created_at) AS latest
FROM notification_delivery WHERE created_at > UTC_TIMESTAMP(3) - INTERVAL 1 HOUR
GROUP BY provider_id, provider_kind, result, result_code ORDER BY n DESC LIMIT 50;
```
| result_code | Go to |
| --- | --- |
| `http_5xx`, `http_429`, `smtp_421`, `timeout`, `dial_failed`, `tls_failed`, `transport_failed` (HTTPS: DNS, connection, TLS or a refused redirect) | §5.2 |
| `greeting_failed`, `ehlo_failed`, `mail_failed`, `rcpt_failed`, `data_failed` | the SMTP connection broke at that step without a reply: §5.2 |
| `starttls_unavailable` | the server offers no STARTTLS and nothing was sent. Check host, port and TLS mode (port 465 needs `tls`) |
| `circuit_open` | §5.3; find the earlier non-`circuit_open` code first |
| `http_401`, `http_403`, `auth_failed`, `smtp_535`, `credentials_unreadable` | §5.4 |
| `http_402`, `http_404`, `http_413` and other HTTP statuses | charged to the provider. 402: account or billing. 404: sending domain or region wrong. 413: message too large, check the template. Others: provider documentation |
| `smtp_4xx`/`smtp_5xx` in reply to MAIL or DATA | charged to the provider: sender address not accepted, quota, or content refused. The code does not show the step: `provider_failures_total` rises here, `provider_refusals_total` for a reply to the recipient |
| `request_invalid`, `error` | the request could not be built, or a failure without a code: a defect on our side, tell the developers |
| `config_error`, `not_implemented` | provider settings wrong, or an adapter that does not exist |
| `recipient_rejected`, `invalid_message` | the message, not the provider; not retried |
| `http_400`, `http_422`, `smtp_4xx` (not 421)/`smtp_5xx` in reply to the recipient | cause unclear; fails over and is retried, breaker not charged. A few messages: probably bad addresses. Every message and nothing `sent`: the provider refuses us (blocklist, sender not verified, relaying denied), check its account and sender settings |

No rows while the queue grows: check the worker, and the log for `no enabled provider`.

### 5.2 Provider outage {#provider-outage}
1. Check the provider's status page, then egress, DNS and TLS from the worker host.
2. One provider down: confirm the fallback shows `sent`. No action is needed beyond watching it.
3. All down: messages move to the DLQ after the 1 m and 10 m retries. Tell support that invitation, reset and lockout emails are delayed.
4. After recovery, replay the DLQ of the three groups (redpanda.md §5.3): `-group notification-send -types notification.send`, `-group customer-mail -types customer.export.failed,customer.export.ready`, and `-group identity-mail -types identity.email_change.requested,identity.invite.requested,identity.mfa.enrolled,identity.mfa.reset,identity.mfa.reset_alert,identity.password.changed,identity.password_reset.requested,identity.recovery_code.used,identity.refresh.reuse_detected,identity.role.privileged_granted,identity.session.kill_all,identity.user.locked,identity.user.reactivated,identity.user.unlocked`. Messages already marked sent are skipped. A crash between provider acceptance and the log write can still send twice. A replayed invite, reset or email change gets a fresh link if its request is still open. Otherwise nothing is sent: have the user request a new one.

### 5.3 Breaker open {#breaker-open}
The breaker is a symptom. Fix the cause; it probes again after 30 s by itself. Each worker has its own state, so results can differ between workers. Restarting a worker resets its breakers but does not fix the provider.

### 5.4 Credentials rotated or unreadable {#credentials}
1. `credentials_unreadable`: decryption failed. Check that the worker has the correct field-encryption key version. Do not re-enter credentials until that is ruled out.
2. Other codes: the provider refused the credentials. The new secret must be saved through the notification settings function, which encrypts and audits it. Its HTTP route does not exist yet [OWNER INPUT: interim procedure].
3. Never write `credentials_enc` with SQL: the value is sealed to its row. Never paste secrets into tickets, chat or a shell.
4. The provider row is read on every delivery, so no restart is needed after saving. Send a test message, then confirm `sent` rows and replay the DLQ.
5. For planned rotation, keep the old secret valid until the test message succeeds. If a secret leaked, revoke it first and follow `breach-response.md`.

## 6. Backup/restore
Providers and the delivery log are in MySQL (mysql.md §6). Restored credentials need the matching field-encryption key and may predate a rotation: send a test message after any restore.

## 7. Upgrade
After an adapter change, test each provider in UAT, including failover with the primary disabled.

## 8. Drill cadence
Before launch and every six months in UAT: disable the primary, confirm failover, then rotate a test credential.
