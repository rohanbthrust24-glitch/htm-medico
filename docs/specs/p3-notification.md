# P3-03 Notification service: design note

Status: implementation note for task P3-03 (service layer only, no HTTP routes yet). Source: MASTER-PLAN 0.4 P3-03, 9.1.1, 8.6; ADR 0013; identity spec (security email, DEC-19).

## Scope
`apps/api/internal/notification` (core, `adapter/`, `store/`) and `apps/api/internal/platform/safehttp`. Tables `notification_provider`, `notification_delivery`, `notification_template` (migrations 0310 to 0312). Queries in `apps/api/queries/notification`, generated into `gen/notificationdb`.

## Ports
- `Sender` per channel (`EmailSender`, `SMSSender`). Email adapters: SMTP, SendGrid, Mailgun (stdlib only), Amazon SES (stub returning `ErrNotImplemented`, the AWS SDK would add a dependency). The SMS gateway has a kind and a port, no adapter yet; the dispatcher reports `ErrNotImplemented`.
- `Authorizer` (permission `settings.notification.manage`), `Resolver` (recipient and variable values by ids), `Store`, `Auditor`, `FieldCrypter`, `BlindIndexer`.

## Dispatch
1. Consumer on `htm-medico.<env>.notification.send`, group `notification-send`. Payload is ids and keys only: `notification_id, template_key, channel, subject_id` (schema `contracts/events/notification.send.v1.json`; unknown fields are ignored). Retry tiers, attempt limit (`queue.MaxAttempts`) and DLQ are the queue framework's. Retryable failure returns a plain error; permanent failure (bad payload, subject gone, recipient rejected, invalid message, render failure) returns `queue.Permanent`.
2. `Deliver`: skip if already sent; `Resolver` returns address and variables at send time (the address and one-time links never sit in the queue or outbox); render; validate the message (header injection); try the enabled primary, then the fallback. Failure, timeout and open circuit fail over; a rejected recipient does not.
   A recipient counts as rejected only on an SMTP RCPT 5xx with enhanced code 5.1.1, 5.1.2, 5.1.3, 5.1.10 or 5.2.1. It is permanent: no failover, no retry.
   Any other 4xx/5xx reply to RCPT except 421 (5.7.x, a bare 550) and HTTP 400 or 422 is a refusal of unclear cause (`ErrRecipientRefused`): it fails over and is retried, but the breaker counts neither a failure nor a success, so mistyped addresses cannot stop mail for everyone.
   Dial, TLS, auth, MAIL and DATA failures, SMTP 421 at any stage (the server is closing the connection), timeouts and every other HTTP status (401, 403, 429, 5xx) are provider failures: they fail over and count against the breaker.
   Time: one call gets `AttemptTimeout` (default 12 s). `New` refuses a value where two calls plus 5 s exceed `HandlerTimeout` (default 30 s; must equal the consumer's setting). If the handler's own deadline expires, no provider is charged.
3. Idempotency: `notification_id` (derive it with `DeriveID(sourceEventID, templateKey)`). `notification_delivery.sent_notification_id` is UNIQUE and set only on the successful attempt, so a notification is marked sent at most once. The table is not partitioned by month, because MySQL requires the partition column in every unique key and that would break this one. Attempt numbers are `MAX(attempt)+1`; a number taken by a concurrent run is retried, and so is a sent marker that could not be written.
   Duplicates are possible (at-least-once), and preferred to a lost message: a provider can accept a message and then time out before answering, which counts as a failure, so the fallback or the queue retry sends it again; the same holds for a crash before the sent marker is written, and for two runs of one notification at the same time.
4. Circuit breaker per provider id, in memory (per process): closed, open after N consecutive failures, half-open after the open duration with one probe at a time, closes after M probe successes. Injected clock. Open providers are skipped and logged as `skipped / circuit_open`. `BreakerState` needs the management permission and creates nothing.

## Security
- Credentials: JSON sealed with `FieldCipher`, AAD (`notification_provider`, `credentials_enc`, row id). Read paths return `ProviderView` with `HasCredentials` only. `Credentials` prints `[redacted]` for every fmt, JSON, text and slog route. Plaintext lives only while a sender is built. The sealed value must fit the 4096-byte column.
- Destination change: an update that changes kind, host, port, tls_mode, domain, region or endpoint must bring new credentials; otherwise a settings session could send the saved password to another host through `SendTest`. Every save builds the adapter from the resulting config.
- Delivery log: result codes only (`ok, timeout, http_503, smtp_550, circuit_open`), no subject, body, address, provider text. Recipient only as HMAC blind index (purpose `notification.recipient`).
- Templates: `{{name}}` placeholders only, no language. Variable allow-list per key in code; `_url` variables must be https without credentials (exception: with `Deps.Env` = dev also http to `localhost` or `127.0.0.1`, because the local web app has no TLS; an unset environment gets https only) and never in the subject; in the HTML part a variable is plain text, or a `_url` variable is the whole quoted `href` of an `<a>`; a `_url` variable may not continue other URL text; no variable directly after `<` or `</`; the HTML part is a fragment checked against the allow-list below; HTML part escaped; line breaks in the subject refused. Versions are immutable; activate retires the previous active one. Invite, password reset and email change cannot be activated without `action_url` in both parts. One active version per key and channel is enforced by the database (`active_key`, `uq_notiftpl_active`). Without an active version the code default is used.
- HTML allow-list (everything else is refused, including comments, doctype, `html`/`head`/`body`, `script`, `style`, `iframe`, `form`, `button`, `meta`, `base`, `object`, `svg` and every `on*` attribute):
  - Elements: `a b blockquote br code div em h1`-`h6` `hr i img li ol p pre small span strong table tbody td tfoot th thead tr u ul`.
  - Attributes on any element: `align class dir lang role style`.
  - `a`: `href`. `img`: `alt border height src width`. `table`: `bgcolor border cellpadding cellspacing width`. `tr`: `bgcolor valign`. `td`, `th`: `bgcolor colspan height rowspan valign width`.
  - Values as written: `href` is a url variable or starts with `https:` or `mailto:`; `src` starts with `https://`; `style` has no parentheses, backslashes or character references (so no `url()`).
- Circuit breaker: each admitted call gets a token; an answer that arrives after the breaker changed state is ignored.
- Outbound: `safehttp` (https only, host allow-list, public IP check at connect time including NAT64, 6to4, Teredo and IPv4-compatible IPv6 forms, TLS 1.2+, no redirects, response cap, timeout). SMTP dials through the same dialer; TLS is mandatory (STARTTLS or implicit), never a plaintext fallback.
- Management methods authorize first, run in one transaction with the audit append, audit entries never carry secrets or recipients. Provider changes record the old and new non-secret config. The `SendTest` audit is written even if the request is cancelled (bounded to 5 s).

## Metrics
Registered by `NewMetrics`; every series starts at 0. Test sends are not counted.

| Name | Type | Labels |
|---|---|---|
| `htm_medico_notification_deliveries_total` | counter | `channel` (email, sms), `result` (sent, failed, rejected, refused, skipped) |
| `htm_medico_notification_provider_failures_total` | counter | `channel`, `kind` (smtp, ses, sendgrid, mailgun, sms_gateway) |
| `htm_medico_notification_provider_refusals_total` | counter | `channel`, `kind` (same values) |
| `htm_medico_notification_all_providers_failed_total` | counter; not raised when every provider refused | `channel` |
| `htm_medico_notification_breaker_state` | gauge, per process: 0 closed or no provider, 1 half-open, 2 open | `channel`, `role` (primary, fallback) |

A mixed run (one provider refused, another failed or circuit-open) counts in `all_providers_failed_total`, because the refusal may hide an outage.

The gauge is refreshed by delivery runs, so with no traffic it keeps its last value.

## Open points for the owner or other lanes
1. Permission `settings.notification.manage` must be added to the identity catalogue (lane A / identity owner).
2. A `Resolver` implementation by identity (address from the encrypted user row, raw one-time link from a short-lived store; the raw token is not stored hashed-and-readable, so identity must hand it over at send time) is not built here.
3. The breaker is per process. Several workers each learn separately; acceptable at current volume.
4. Delivery log retention is not decided (`PurgeDeliveriesBefore` exists, deletes in batches of 1000); needs a DPO retention value.
5. No HTTP routes, contracts or `cmd/worker` wiring yet (owned by other lanes).
6. SMS gateway adapter, SES adapter, per-provider send-test rate limit: later.
