# Spec: identity
Status: Approved · Approved by/date: project owner, 22/12/2026 (accepting the three listed risks), see section 21

Module `identity` (P2). Sources: MASTER-PLAN §0 P2-01..P2-06, §3 cross-cutting decisions, §8.5 (MFA for everyone), §8.6, §9.2, ADR 0005, ADR 0008, `docs/specs/pdpa-data-inventory.md` row D05, `docs/standards/*`. The owner said roles start FRESH: nothing is copied from the old 8 roles in the prototype.

Legend: **[PLAN]** = stated in the plan or an ADR. **[PROPOSED]** = architect proposal, not a business rule, owner confirms or changes. **[OPEN Qn]** = needs an owner answer (section 20; none remain). **[DECIDED by owner 22/12/2026]** = owner decision recorded in section 18 (Decisions log). **[DECIDED by lead, owner may override]** = lead engineer decision, not yet seen by the owner. Nothing marked PROPOSED may be built as final until the owner approves this spec. The spec as a whole is still Draft; the owner has not approved it.

**Scope change warning:** decision DEC-1 (customer users sign in) goes beyond the master plan, which said the customer portal is not covered. See section 17. The architect has not edited MASTER-PLAN or PROGRESS.

## 1. Scope
In:
- Staff accounts: invite, activate, deactivate, unlock, anonymise.
- Customer user accounts (`user_type = customer`) [DECIDED by owner 22/12/2026]: created only by staff invite, linked to exactly one customer company, same MFA, session and lockout policy as staff. Identity provides the account type, the `customer_id` link and the row-scoping primitive only. Customer portal screens and endpoints are separate module specs (see section 8.1).
- Login with password plus TOTP MFA (required for everyone, staff and customers), recovery codes, password reset, admin MFA reset (by any administrator alone, with mitigations, section 9.3).
- Cookie sessions (web) and access plus rotating refresh tokens (future native app).
- Roles (exactly one per user), permission catalogue, role assignment, the permission middleware and the `authz` policy used by every other module.
- Field encryption and blind index primitives for identity data (the shared library is `platform/crypto`; the design is fixed here and in ADR 0011).
- Identity audit events (the writer itself is P2-04 in `platform`), identity outbox events, `GET /v1/me`.
- UI: sign-in, MFA, recovery, reset, invite acceptance, profile and sessions, user and role admin, no-access page, menu built from permissions.

Out (own specs or later):
- Partner users. Partners use client credentials (P8). Customer portal screens and customer-facing endpoints (not the customer account type, which is in scope) are separate module specs. Self-registration of customers is not built [DECIDED by owner 22/12/2026].
- SSO, WebAuthn/passkeys (ADR 0005 "not chosen now"; out of scope for release 1, revisit later; the factor table shape stays extensible) [DECIDED by lead, owner may override, DEC-28].
- Feature flags table and kill-switch UI. P2-04 owns the table; this spec only defines the permissions `settings.*` and `feature_flag.manage`.
- Generic approval service (P3-04). Not used for MFA reset: any administrator resets alone [DECIDED by owner 22/12/2026, section 9.3]. Approval rules for contracts, quotations, stock adjustments, invoices, credit notes and refunds (plan 8.7) arrive with their modules.
- NRIC/FIN. Identity stores none, ever.
- Email transport. The notification module (P3) sends; identity only emits events. Security email goes through the primary and fallback email providers configured in P3 (client-configured); there is NO SMS fallback; if both providers are down an administrator can regenerate an invite or reset link and hand it over securely, audited [DECIDED by owner 22/12/2026, DEC-19].

## 2. Business rules
Plan-stated rules:
- R1 MFA (TOTP authenticator app) is required for every user, web and native, with recovery codes and an audited admin reset [PLAN §8.5, ADR 0005]. MFA is required for customer users too, and customer sessions follow the same policy as staff (R2, R3) [DECIDED by owner 22/12/2026].
- R2 Sessions: 30 minutes idle timeout, 12 hours absolute maximum, revoked on password change [PLAN §3, P2-03]. This is the WEB session. The native app session has a different absolute limit of 30 days with fresh MFA for sensitive actions [DECIDED by owner 22/12/2026, DEC-10], with the extra controls in section 9.7.
- R3 Lockout after 5 failed logins [PLAN P2-03]. Duration and unlock [DECIDED by owner 22/12/2026, DEC-9]: automatic unlock after 15 minutes, an administrator can unlock sooner; escalation for repeated lockouts 15 min, 1 h, 24 h [DECIDED by lead, owner may override, DEC-25] (P7, 9.4).
- R4 Passwords hashed with Argon2id; breached-password check on set and change [PLAN §8.6, P2-03]. The check uses an online k-anonymity range service [DECIDED by owner 22/12/2026], requirements in section 9.1.
- R5 Email and login identifier are field-encrypted with an HMAC blind index. TOTP secret encrypted. Recovery codes, invite and reset tokens, refresh tokens hashed [PLAN §8.6, D05].
- R6 Web: opaque session id in HttpOnly Secure SameSite=Lax cookie, Redis-backed; CSRF by custom header plus Origin check; no JWT in the browser. Native: short-lived access token plus rotating refresh token, stored hashed [PLAN §3, §9.2].
- R7 Authorisation uses a permission catalogue defined in code (`resource.action`); roles are rows that grant permissions; checked in the service layer through one `authz.Can(ctx, perm, resource)`; never by role name; record-level scope is a query filter built by the policy [PLAN §3].
- R8 Every change in identity is audited; actor ids survive anonymisation; audit is append-only [PLAN §8.6, D05, D19].
- R9 Single company, no tenant column [PLAN §9.2].
- R10 Invite and reset use single-use, short-lived tokens stored hashed [`security.md` rule].

Owner decisions (22/12/2026):
- R11 Two user types: `staff` and `customer`. Customer users exist only by staff invite; there is no self-registration endpoint [DECIDED by owner 22/12/2026].
- R12 A customer user has exactly one `customer_id` (one customer company per user). A staff user has none. Enforced by a database check and by the service [DECIDED by owner 22/12/2026].
- R13 Every user holds exactly one role. No several roles, no union of permissions. A person needing a mix gets a purpose-made role. Changing a user's role is audited, step-up protected, and applies on the next request [DECIDED by owner 22/12/2026].
- R14 Starter roles: `administrator`, `office_staff`, `technician`, `auditor`, `customer`, `manager`. Roles are data; others are added later in Settings [DECIDED by owner 22/12/2026]. Details in 6.3.
- R15 Customer users must never see internal notes, other customers, costs or staff data. Every customer-facing endpoint is row-scoped by the user's `customer_id` with negative authorisation tests (section 8.1, 15) [DECIDED by owner 22/12/2026].
- R16 Any administrator may reset another user's MFA alone, with no second approver, subject to the mitigations in 9.3 [DECIDED by owner 22/12/2026]. The residual risk is in section 17.
- R17 `authenticated` is an allowed `x-permission` value alongside `public`, treated as explicit by the route linter [DECIDED by lead, owner may override].
- R18 List responses use keyset cursor pagination `{items, nextCursor}`; `nextCursor` is omitted on the last page [DECIDED by lead, owner may override].

Architect proposals (owner confirms; values are starting points, all configurable in settings or constants as noted):
- P1 Login identifier is the email address; one account per email.
- P2 Authentication never reveals whether an account exists, is locked or deactivated: login failures return one generic error; forgot-password always returns 202.
- P3 A user can never grant a permission they do not hold, can never edit their own roles, and the last active holder of `role.manage` plus `user.update` cannot be deactivated, locked out of roles or have MFA reset (last-administrator guard).
- P4 An admin cannot reset their own MFA or password through the admin path; they use the self-service flows. An administrator who loses both phone and recovery codes needs an out-of-band procedure by operations (section 9.3) [DECIDED by lead, owner may override, DEC-24].
- P5 Step-up: sensitive actions require a successful MFA code within the last 10 minutes (web and native) [10 minutes: DECIDED by lead, owner may override, DEC-26]. The list of sensitive actions [DECIDED by lead, owner may override, DEC-26] is fixed in section 9.7 (changing password, email or MFA; role changes; user administration; revealing masked personal data; exports; approvals; partner-credential settings). That a defined list of sensitive actions forces fresh MFA is [DECIDED by owner 22/12/2026, DEC-10].
- P6 Password rule: minimum 12 characters, no composition rules, maximum 128, breached-password check, not equal to email local part. No password history and no forced expiry [DECIDED by owner 22/12/2026, DEC-11]: a password is changed only on suspected compromise (user self-service, or an administrator sets `must_change_password`). MFA is always required.
- P7 Lockout [DECIDED by owner 22/12/2026, DEC-9]: lock after 5 consecutive failures within 15 minutes, automatic unlock after 15 minutes, an administrator can unlock sooner (`user.unlock`), user notified by email. Escalation [DECIDED by lead, owner may override, DEC-25]: repeated lockouts within a day lengthen the wait: 1st lockout 15 min, 2nd 1 h, 3rd and later 24 h; the escalation level resets after 24 h with no failures. The administrator unlock clears the lock but not the escalation level (so an attacker cannot reset it). Every lockout and unlock is audited and the user is notified by email.
- P8 Token lifetimes: invite 72 h, password reset 30 min, pre-auth (password OK, MFA pending) 5 min, web access = session, native access token 15 min, native refresh token 30 days sliding window but never beyond the native session absolute limit of 30 days [DECIDED by owner 22/12/2026, DEC-10]. Refresh rotation has no grace window [DECIDED by owner 22/12/2026, DEC-12].
- P9 Recovery codes: 10 codes, 80-bit random each, shown once, single use, regeneration invalidates all.
- P10 A role change takes effect on the user's next request (no waiting for session expiry).

## 3. States and transitions

Backend rejects any transition not listed (409 `identity.invalid_transition`).

### 3.1 User account (`users.status`)
| From | Event | To | Guard |
|---|---|---|---|
| (none) | admin invites (`user.create`) | `invited` | email not in use (blind index), exactly one role whose audience matches the user type; a `customer` user must name an existing customer (checked through the customer module interface), a `staff` user must not |
| `invited` | accept invite (valid token, password set, MFA enrolled) | `active` | token unused and unexpired; password passes R4/P6; TOTP confirmed |
| `invited` | invite expires | `invited` | token expired only; admin may resend (new token supersedes old) |
| `invited` | admin cancels | `deactivated` | `user.deactivate` |
| `active` | lockout threshold | `locked` | R3 |
| `locked` | auto-unlock time passes or admin unlock | `active` | `user.unlock` for admin; reset of password also unlocks |
| `active`/`locked` | admin deactivates | `deactivated` | `user.deactivate`, last-admin guard (P3); revokes all sessions and refresh tokens |
| `deactivated` | admin reactivates | `active` | `user.deactivate` (corrected from `user.update`, Contract alignment 22/12/2026); forces password reset email |
| `deactivated` | anonymise (erasure) | `anonymised` | `user.anonymise` or purge job; terminal |

### 3.2 Login ceremony (one per attempt, state in Redis, not in MySQL)
`START` -> (password ok) `PASSWORD_OK` (pre-auth token, 5 min, single use, bound to client type) ->
- if factor `active`: -> (valid TOTP or recovery code) `MFA_OK` -> `SESSION_ISSUED`.
- if no active factor (first login, or after admin reset): -> `MFA_ENROL_REQUIRED` -> (scan secret, confirm code) -> `MFA_OK` -> `SESSION_ISSUED`.
- if `must_change_password`: `PASSWORD_CHANGE_REQUIRED` precedes MFA, then returns to `PASSWORD_OK` with a fresh pre-auth token.
Any failure stays in the same state and counts toward lockout; pre-auth token expiry returns to `START`. Five TOTP failures on one pre-auth token kill it.

### 3.3 MFA factor (`mfa_factors.status`)
`pending` (secret generated, not confirmed; expires 15 min, purged) -> `active` (first valid code) -> `revoked` (admin reset, user re-enrol, deactivation). Only one `active` TOTP factor per user.

### 3.4 Session (`sessions.status`, Redis is the live truth, MySQL is metadata)
`active` -> `expired_idle` | `expired_absolute` | `revoked` (by user, admin, password change, role change that removes access, reuse detection) | `logged_out`. Terminal states are final.

### 3.5 Refresh token family (native)
Each login creates a family. Token states: `current` -> `rotated` (a new `current` is issued on every refresh) | `revoked`. There is NO grace window [DECIDED by owner 22/12/2026, DEC-12]: presenting a `rotated` token at any time, even a moment after rotation, is reuse (a client that lost the rotation response must log in again): the whole family is revoked, the session ends, an audit event `identity.refresh.reuse_detected` is written and the user is notified by email.

### 3.6 One-time tokens (`user_tokens`, purpose `invite` or `password_reset`)
`issued` -> `consumed` | `expired` | `superseded` (a newer token for the same user and purpose is issued). Lookup is by hash; consume is a single guarded `UPDATE ... WHERE consumed_at IS NULL AND expires_at > now` and the rows-affected check decides the winner.

## 4. Data model

Conventions: `id BINARY(16)` UUIDv7 from Go, `DATETIME(3)` UTC, `version INT` where edited, utf8mb4, InnoDB, no ENUM, status as checked VARCHAR. The module owns these tables; other modules call the Go interface only (`identity.Authz`, `identity.Users`).

### 4.1 Tables
`users` (authentication state, no personal data other than the encrypted email)
- `id`, `user_type VARCHAR(16)` (`staff`|`customer`), `customer_id BINARY(16) NULL` (set if and only if `user_type='customer'`, enforced by a CHECK constraint; no foreign key because the customer module owns that table, existence is checked through its Go interface), `role_id BINARY(16) NOT NULL` (exactly one role per user [DECIDED by owner 22/12/2026]), `email_enc VARBINARY(512)`, `email_bidx BINARY(32)`, `key_ver SMALLINT` (encryption key version), `bidx_ver SMALLINT`, `password_hash VARCHAR(255) NULL` (Argon2id PHC string, NULL until invite accepted), `password_changed_at`, `must_change_password TINYINT(1)`, `status VARCHAR(16)`, `locked_until DATETIME(3) NULL`, `lockout_level SMALLINT` (escalation level 0 to 3, P7 [PROPOSED]), `last_lockout_at DATETIME(3) NULL`, `authz_version INT` (bumped when roles or role permissions change), `last_login_at`, `anonymised_at`, `created_at`, `updated_at`, `created_by BINARY(16)`, `version`.
- Unique `uq_users_email_bidx (email_bidx)`; key `ix_users_status_id (status, id)`; key `ix_users_role (role_id, id)`; key `ix_users_customer (customer_id, id)` (list a customer's users, deactivate them when the customer is deactivated).

`user_profiles` (separable personal data, 1:1, own grant, erased by anonymisation)
- `user_id PK`, `display_name_enc VARBINARY(512)`, `key_ver`, `updated_at`. Encrypted, so no sort or search on name: administrators cannot search users by name; they find users by exact email (blind index), role, customer and status only, and no name search mechanism is built [DECIDED by owner 22/12/2026, DEC-17].

`roles`
- `id`, `code VARCHAR(48)` (stable machine code), `name VARCHAR(80)`, `description VARCHAR(255)`, `audience VARCHAR(16)` (`staff`|`customer`; a user may only hold a role of its own audience; the `customer` role is the customer audience) [PROPOSED], `is_system TINYINT(1)` (cannot be deleted, permissions of the administrator role cannot be reduced below the identity-admin set), `status` (`active`/`retired`), `created_at`, `updated_at`, `version`. Unique `uq_roles_code (code)`.

`permissions` (mirror of the code catalogue, synced at startup; code is the source of truth)
- `id`, `code VARCHAR(64)` (`customer.read`), `module VARCHAR(32)`, `description VARCHAR(255)`, `audience VARCHAR(16)` (`staff`|`customer`; only `customer`-audience permissions can be granted to a customer-audience role, so staff-only permissions are unreachable by construction; "consider a separate audience" recorded in DEC-1) [PROPOSED], `sensitive TINYINT(1)` (requires step-up), `scopes VARCHAR(64)` (which scopes the permission supports, for example `all,assigned`), `deprecated_at NULL`. Unique `uq_permissions_code (code)`. A code in the table but not in code is marked deprecated, never deleted while any role references it.

`role_permissions`
- `role_id`, `permission_id`, `scope VARCHAR(16)` (`all` | `assigned` | `own` | `customer`, see section 8), PK `(role_id, permission_id)`, key `ix_rp_permission (permission_id, role_id)`.

No `user_roles` table: exactly one role per user is `users.role_id` [DECIDED by owner 22/12/2026]. Role changes are recorded in the audit ledger (before and after role id, actor, reason), not in a history table.

`mfa_factors`
- `id`, `user_id`, `type VARCHAR(16)` (`totp` only), `secret_enc VARBINARY(256)`, `key_ver`, `status` (`pending`/`active`/`revoked`), `last_used_step BIGINT NULL` (replay guard: a TOTP time step is accepted once), `confirmed_at`, `revoked_at`, `created_at`. Unique `uq_mfa_user_active (user_id, active_flag)` using a generated column `active_flag = IF(status='active',1,NULL)` so only one active factor exists. Key `ix_mfa_user (user_id, status)`.

`recovery_codes`
- `id`, `user_id`, `code_hash BINARY(32)` (HMAC-SHA256 with server pepper from Secrets Manager; codes carry 80-bit entropy so a fast keyed hash is adequate), `used_at NULL`, `batch_id`, `created_at`. Key `ix_rc_user_unused (user_id, used_at)`. Match is by user, constant-time compare over at most 10 rows.

`user_tokens` (invites and password resets)
- `id`, `user_id`, `purpose VARCHAR(16)`, `token_hash BINARY(32)` (SHA-256 of a 256-bit random token), `expires_at`, `consumed_at NULL`, `superseded_at NULL`, `created_by`, `created_at`. Unique `uq_ut_hash (token_hash)`; key `ix_ut_user (user_id, purpose, consumed_at)`.

`sessions` (metadata for listing and revocation; live state in Redis)
- `id` (equals the session record id, not the cookie secret), `user_id`, `client_type` (`web`/`native`), `created_at`, `last_seen_at` (written at most once a minute), `idle_expires_at`, `absolute_expires_at`, `ended_at NULL`, `end_reason NULL`, `user_agent VARCHAR(255)` (truncated), `client_ip_enc VARBINARY(128) NULL` (IP and user agent are kept 12 months from session creation, then `client_ip_enc` is set NULL and `user_agent` cleared by the purge job; the row stays [DECIDED by owner 22/12/2026, DEC-15]), `device_label VARCHAR(80) NULL` (native), `device_id BINARY(16) NULL` (native: random id generated by the app at install and bound to the refresh token family, see 9.7), `last_sensitive_mfa_at DATETIME(3) NULL` (native; the live value is in Redis `mfa_at`), `revoked_by BINARY(16) NULL` (user id of the actor who ended it, for the audit view). Key `ix_sess_user (user_id, ended_at, absolute_expires_at)`, key `ix_sess_expiry (absolute_expires_at)` for the purge job.

`refresh_tokens` (native)
- `id`, `session_id`, `family_id BINARY(16)`, `token_hash BINARY(32)`, `status` (`current`/`rotated`/`revoked`), `issued_at`, `rotated_at NULL`, `expires_at`. Unique `uq_rt_hash (token_hash)`; key `ix_rt_family (family_id, status)`; key `ix_rt_session (session_id)`.

Audit: identity writes through `platform/audit` in the same transaction as the change. Expected columns are owned by P2-04: `occurred_at`, `actor_type`, `actor_id`, `action`, `target_type`, `target_id`, `request_id`, `reason`, `before_masked`, `after_masked`, `prev_hash`, `hash`; monthly partitions, no UPDATE or DELETE grant.

Redis (no PII in keys, all prefixed `htm-medico:`):
- `sess:<sha256(session_id)>` hash: `user_id`, `sid`, `authz_version`, `mfa_at`, `abs_exp`; TTL = idle timeout, refreshed on use, never beyond `abs_exp`.
- `authz:<user_id>` effective permission set with `authz_version`, TTL 5 min; invalid when version differs.
- `preauth:<sha256(token)>`: ceremony state, 5 min TTL.
- `rl:login:ip:<ip_hash>`, `rl:login:acct:<email_bidx>`, `lock:<user_id>`, counters with TTL.
- `native:at:<sha256(access_token)>`: same shape as a session record, TTL 15 min.

### 4.2 Queries and expected indexes (each gets `EXPLAIN FORMAT=TREE` in the PR)
| # | Query | Frequency | Expected plan |
|---|---|---|---|
| Q1 | login lookup `SELECT ... FROM users WHERE email_bidx = ?` | every login | const lookup on `uq_users_email_bidx`, 1 row |
| Q2 | effective permissions `users u JOIN role_permissions rp ON rp.role_id = u.role_id JOIN permissions p ON p.id = rp.permission_id WHERE u.id = ?` | cache miss only | const on `users` PK, PK range on `role_permissions`, eq_ref `permissions`; no filesort |
| Q3 | list users `WHERE status = ? AND id > ? ORDER BY id LIMIT 50` (keyset) | admin | range on `ix_users_status_id`, no filesort |
| Q4 | users by role `users WHERE role_id = ? AND id > ? ORDER BY id LIMIT 50` | admin | range on `ix_users_role` |
| Q4b | users of a customer `users WHERE customer_id = ? AND id > ? ORDER BY id LIMIT 50` | staff admin, customer deactivation | range on `ix_users_customer` |
| Q5 | refresh lookup `WHERE token_hash = ?` | every refresh | const on `uq_rt_hash` |
| Q6 | revoke family `UPDATE refresh_tokens SET status='revoked' WHERE family_id = ? AND status <> 'revoked'` | rare | range on `ix_rt_family` |
| Q7 | user sessions `WHERE user_id = ? AND ended_at IS NULL ORDER BY created_at DESC LIMIT 50` | profile page | range on `ix_sess_user`, tiny result |
| Q8 | token consume `UPDATE user_tokens SET consumed_at=? WHERE token_hash=? AND consumed_at IS NULL AND superseded_at IS NULL AND expires_at>?` | invite, reset | const on `uq_ut_hash` |
| Q9 | purge expired sessions and tokens `WHERE absolute_expires_at < ? LIMIT 1000` (batched) | nightly job | range on `ix_sess_expiry` |
| Q10 | audit list `GET /v1/audit-events` by `target_id` or `actor_id`, time range | admin | owned by the audit writer spec; identity requires `(target_id, occurred_at)` and `(actor_id, occurred_at)` keys |

All user and role lists are small (hundreds). Keyset is still used for users; roles and permissions return the full list (bounded, under 100 and 200 rows).

## 5. API endpoints

Contract-first: these are added to `contracts/openapi/api.yaml` by the contract owner before code. Errors are RFC 9457 problem+json with stable `code`. Every operation declares `x-permission`. Two values are not permission codes: `public` (already in use) and `authenticated` (any valid session; no role needed). `authenticated` is allowed as an explicit `x-permission` value and `lintspec` must treat it as explicit, not as a missing declaration [DECIDED by lead, owner may override]. Unsafe web requests need the CSRF header and Origin check. Pagination for users: `limit` (max 100) and `cursor` keyset, returns `{items, nextCursor}` (`nextCursor` is omitted on the last page, the P1 convention; see Contract alignment 22/12/2026, section 18) [DECIDED by lead, owner may override], as plan section 9.1 requires for the native app. **Conflict for the owner:** MASTER-PLAN and the database standard text saying `{items, page, total}` is superseded for new lists; the architect did not edit them. The contract owner should also check `nextCursor` camelCase against the casing used in the rest of the OpenAPI document.

Authentication (web uses cookies, native passes `client_type=native` and gets tokens in the body instead of the cookie):
| Method and path | x-permission | Notes |
|---|---|---|
| `POST /v1/auth/login` | public | body email, password, client_type, optional `deviceId` (native only). 200 returns `{state: mfa_required | mfa_enrol_required | password_change_required, preauth_token}`. Generic 401 `auth.invalid_credentials`. 429 `auth.rate_limited` with `Retry-After`. Never says locked. |
| `POST /v1/auth/mfa/verify` | public | preauth_token plus TOTP code. Success sets cookie or returns native tokens. 401 `auth.invalid_code`. |
| `POST /v1/auth/mfa/recovery` | public | preauth_token plus recovery code. Consumes the code; response includes `codes_remaining`; email alert sent. |
| `POST /v1/auth/mfa/enrol/start` | public (preauth) | returns otpauth URI and base32 secret once (never logged). |
| `POST /v1/auth/mfa/enrol/confirm` | public (preauth) | confirms first code; returns the 10 recovery codes once. |
| `POST /v1/auth/password/change-required` | public (preauth) | forced change. |
| `POST /v1/auth/logout` | authenticated | ends session, clears cookie. Idempotent: 204 even when the session has already ended [DECIDED by lead, owner may override, Contract alignment 22/12/2026]. |
| `POST /v1/auth/password/forgot` | public | always 202; Idempotency-Key honoured; rate limited. |
| `POST /v1/auth/password/reset` | public | token plus new password. Revokes all sessions and refresh tokens. 410 `auth.token_invalid` for expired, used or unknown (same body). |
| `POST /v1/auth/invite/accept` | public | token, password; continues into MFA enrolment via a preauth token. |
| `POST /v1/auth/token/refresh` | public (refresh token in body) | rotates. Optional `deviceId`, `devicePublicKey`, `signature`; when the family has a device key the server enforces the binding (9.7 item 4). 401 `auth.refresh_invalid`; reuse revokes the family. |
| `POST /v1/auth/token/revoke` | public (refresh token in body) | native logout. |
| `POST /v1/auth/step-up` | authenticated | TOTP code; stamps `mfa_at` in the session. |

Self service:
| `GET /v1/me` | authenticated | user id, user type, display name, the single role code, effective permissions with scopes, `customer_id` for customer users (own company only), `authz_version`, session expiry times, `mfa` summary, feature flags relevant to the UI. Never returns the email unmasked beyond the owner's own (own email is allowed). |
| `PATCH /v1/me` | authenticated | display name only. |
| `POST /v1/me/password` | authenticated | current plus new password; revokes all other sessions. |
| `GET /v1/me/sessions` | authenticated | own sessions and devices: `client_type`, `device_label`, created, last seen, expiry, `current` flag, user agent (truncated), approximate IP (kept 12 months, DEC-15). Marks the calling session. |
| `DELETE /v1/me/sessions/{id}` | authenticated | remote revoke of one own session or device (web or native): ends the session, revokes its refresh token family and access token at once. Another user's id returns 404. Revoking the current session behaves as logout. |
| `POST /v1/me/sessions/revoke-others` | authenticated (step-up) | ends every own session except the current one (the "lost phone" button). |
| `POST /v1/me/mfa/recovery-codes` | authenticated (step-up) | regenerate. |
| `POST /v1/me/mfa/rotate/start` and `/confirm` | authenticated (step-up) | replace authenticator device. Confirm returns NEW recovery codes once; the old codes die with the old factor [PROPOSED, owner may confirm]. |

Administration:
| `GET /v1/users` | `user.read` | filter `status`, `role`, `user_type`, `customer_id`, keyset `{items, nextCursor}`. There is NO `email` query filter (an email must never be in a URL). Staff only; a customer user gets 403 (permission audience). |
| `POST /v1/users/lookup` | `user.read` | exact-email lookup (blind index) that realises DEC-17: the email is in the body, never in a URL; rate limited; every view is audited; returns the user or 404. Staff only. [DECIDED by lead, owner may override, Contract alignment 22/12/2026] |
| `POST /v1/users` | `user.create` | invites (staff invite only; there is no public registration endpoint). Body: `user_type`, `email`, `display_name`, exactly one `role_id`, `customer_id` required for `customer` and forbidden for `staff`. Idempotency-Key. 409 `identity.email_in_use` (this one is not secret to an authorised admin). |
| `GET /v1/users/{id}` | `user.read` | |
| `PATCH /v1/users/{id}` | `user.update` (`x-step-up: true` with `x-step-up-condition`: only when the request changes the email) | display name; email change is ADMINISTRATOR ONLY (no self-service, no `/v1/me` email endpoint; customer users likewise through a staff administrator) [DECIDED by owner 22/12/2026, DEC-18]: the new address is verified by a link sent to it before it takes effect (until then the old address stays the login), the old address is notified, the change is audited, and all sessions and refresh tokens of that user are revoked [PROPOSED] (step-up, see 9.7), `version` for optimistic concurrency, 409 on conflict. |
| `PUT /v1/users/{id}/role` | `user_role.assign` (step-up) | body `{role_id, reason}`; sets the user's single role (audience must match user type); P3 rules; audited with before and after role; bumps `authz_version`. Role assignment is by an ADMINISTRATOR ALONE, audited, no four-eyes (consistent with the MFA reset choice); when someone is granted `administrator` or `manager`, the other administrators are notified by email (event `identity.role.privileged_granted.v1`) [DECIDED by owner 22/12/2026, DEC-20]. |
| `POST /v1/users/{id}/deactivate`, `/reactivate` | `user.deactivate` | reason required. Reactivate also needs `user.deactivate` (not `user.update`, see 3.1). |
| `POST /v1/users/{id}/unlock` | `user.unlock` | reason required. |
| `POST /v1/users/{id}/invite/resend` | `user.create` | supersedes old token. |
| `POST /v1/users/{id}/mfa/reset` | `user.mfa_reset` (step-up) | any administrator alone, no second approver [DECIDED by owner 22/12/2026]; reason required; P4 (not own account); rate limited (9.4); mitigations in 9.3. |
| `GET /v1/users/{id}/sessions` | `user.session_revoke` | session and device list of that user (same fields as `/v1/me/sessions`, no IP unless kept and the actor holds `user.read`); audited per view. |
| `DELETE /v1/users/{id}/sessions/{session_id}` | `user.session_revoke` | revoke one session or device of that user; reason required. |
| `POST /v1/users/{id}/sessions/revoke` | `user.session_revoke` | all sessions and refresh token families of that user (web and native); reason required. |
| `POST /v1/sessions/revoke-all` | `session.kill_all` (step-up, sensitive) | admin kill-all-sessions: ends every session and refresh token family of every user (optionally filtered by `client_type` or `user_type`), except the caller's own current session; body `{reason}` required; typed confirmation; rate limited 1 per minute; audited; emits `identity.session.kill_all.v1`. Every other user must sign in again. See 9.7. |
| `POST /v1/users/{id}/anonymise` | `user.anonymise` (step-up) | terminal; only from `deactivated`. |
| `GET /v1/roles`, `GET /v1/roles/{id}` | `role.read` | includes permissions with scope and user count. |
| `POST /v1/roles`, `PATCH /v1/roles/{id}`, `PUT /v1/roles/{id}/permissions`, `POST /v1/roles/{id}/retire` | `role.manage` (step-up) | system roles protected; permission set change bumps `authz_version` of all holders in the same transaction. |
| `GET /v1/permissions` | `role.read` | catalogue with module grouping. |
| `GET /v1/audit-events` | `audit.read` | filters actor, target, action, date; keyset. Implemented with P2-04. |

Caching: every response that carries a secret, token or recovery code (login and MFA success, token refresh, enrolment start, recovery codes, rotation confirm) sends `Cache-Control: no-store` [DECIDED by lead, owner may override, Contract alignment 22/12/2026].
Idempotency: `POST /v1/users`, `/v1/auth/password/forgot`, `/v1/users/{id}/invite/resend` accept `Idempotency-Key` (24 h). Login and token endpoints are not idempotent by design.
Error codes (stable): `auth.unauthenticated` and `auth.rate_limited` (the codes used by `/v1/auth/*`), `auth.invalid_credentials`, `auth.invalid_code`, `auth.token_invalid`, `auth.refresh_invalid`, `auth.step_up_required` (401 with a `step_up` hint), `auth.password_breached`, `auth.password_weak`, `identity.invalid_transition`, `identity.email_in_use`, `identity.last_admin`, `identity.privilege_escalation` (HTTP 403 everywhere), `identity.system_role_protected`, `identity.version_conflict` (409), `identity.role_audience_mismatch` (422), `identity.customer_required` (422), `identity.customer_not_allowed` (422), plus generic `forbidden` (403) and `unauthenticated` (401).

## 6. Permission catalogue and starter roles

Catalogue format `resource.action` in Go (`internal/identity/catalogue.go`), unique, snake_case, reviewed in CI against `x-permission` values (every `x-permission` must exist in the catalogue or be `public`/`authenticated`). Actions are drawn from a small fixed vocabulary: `read`, `create`, `update`, `deactivate`, `delete` (rare), `export`, `import`, `assign`, `approve`, plus named exceptions for sensitive operations.

**Implemented in P2** (needed now): the identity block below plus `audit.*` and `settings.*`.
**Placeholder** for other modules: listed so the owner sees the shape. Each module spec confirms or changes its own rows before its code starts; they are not created in the database until then.

### 6.1 Identity, audit and settings (P2) [PROPOSED]
| Permission | Meaning | Sensitive (step-up) |
|---|---|---|
| `user.read` | list and view users | no |
| `user.create` | invite, resend invite | no |
| `user.update` | edit display name or email | no |
| `user.deactivate` | deactivate and reactivate | yes |
| `user.unlock` | unlock a locked account | no |
| `user.mfa_reset` | remove a user's MFA factor and recovery codes | yes |
| `user.session_revoke` | view and end another user's sessions and devices | no |
| `session.kill_all` | end all sessions of all users (emergency) [DECIDED by lead, owner may override, DEC-26] | yes |
| `user.anonymise` | erasure by anonymisation | yes |
| `user_role.assign` | change the role of a user (exactly one role per user) | yes |
| `role.read` | view roles and the catalogue | no |
| `role.manage` | create, edit, retire roles, change role permissions | yes |
| `audit.read` | read the audit ledger | no |
| `audit.export` | export audit records | yes |
| `settings.read` | view settings | no |
| `settings.manage` | change settings | yes |
| `feature_flag.manage` | change feature flags and kill switches | yes |
| `settings.notification.manage` | view and change email providers and templates, read the delivery log (migration 0114, administrator only) | yes |
| `approval.policy.read` | view approval policies and their versions (0114: administrator; manager by DEC-30, still to be seeded) | no |
| `approval.policy.manage` | publish a version of an approval policy (0114, administrator only) | yes |
| `approval.request.read` | view every approval request and its decisions (0114: administrator; manager by DEC-30, still to be seeded) | no |

Deciding on an approval request needs the permission `approval.<doctype>.approve` that the request names. Each document module seeds its own (sensitive). The routes declare `authenticated`, because the permission depends on the request; the approval service checks it, and approving and rejecting need step-up. The inbox routes are also `authenticated`: everybody reads only their own.

### 6.2 Domain modules (placeholder, finalised by each module spec) [PROPOSED]
| Module | Permissions |
|---|---|
| customer (sites and contacts included, P4a) | `customer.read`, `customer.create`, `customer.update`, `customer.deactivate`, `customer.import`, `customer.export`, `customer_contact.read_pii` (decrypted phone, email, address) |
| aed (P4b) | `aed.read`, `aed.create`, `aed.update`, `aed.retire`, `aed.export` |
| inventory (P5) | `inventory.read`, `inventory.adjust`, `inventory.transfer`, `inventory.approve_adjustment` |
| procurement | `purchase_order.read`, `.create`, `.update`, `.approve` |
| service (P6) | `service_visit.read`, `.create`, `.update`, `.assign`, `.cancel`, `.work`, `.complete`; `technician.read`, `.read_contact`, `.manage` (roles and scopes: `service-helpdesk.md` section 7) |
| helpdesk (P6) | `ticket.read`, `.create`, `.update`, `.accept`, `.assign`, `.close`, `.recalculate_sla`; `sla.manage`; `intake.review`; `mailbox.manage` (sensitive) (roles: `service-helpdesk.md` section 7) |
| contract and billing (P7) | `contract.read`, `.create`, `.update`, `.approve`; `invoice.read`, `.create`, `.approve`, `.export` |
| partner (P8) | `partner_client.read`, `partner_client.manage` |
| telemetry (P9) | `telemetry.read` |
| ai (P8.5) | `ai_agent.read`, `ai_agent.manage`, `ai_review.read` |
| report | `report.read` |
| NRIC/FIN | `nric.reveal` only after the DPO gate (§8.6). Not created until then. |

### 6.3 Starter roles [DECIDED by owner 22/12/2026]
The owner decided the starter set: `administrator`, `office_staff`, `technician`, `auditor`, `customer`, `manager` (the proposed five plus Manager). Roles are data: others (for example Inventory, Procurement, Finance) are added later in Settings by `role.manage`. Every user holds exactly one role (R13), so a person needing a mix of duties needs a purpose-made role. The permission lists below are still [PROPOSED] and are for P2 only; domain rows are filled when each module spec lands. Approval rules (plan 8.7: contracts, quotations, stock adjustments, invoices, credit notes and refunds need second-person approval, configurable) arrive with their modules; the `manager` role exists now but has no approval permission until then.
| Role code | Intent | P2 permissions | Scope |
|---|---|---|---|
| `administrator` | runs the system, system role, cannot be deleted | all section 6.1 permissions | all |
| `office_staff` | day-to-day office work | `role.read`; domain read/write permissions added by module specs | all |
| `technician` | field work | none in identity; later `service_visit.*` and `aed.read` with scope `assigned` | assigned |
| `auditor` | read-only oversight | `user.read`, `role.read`, `audit.read`, `settings.read`; later `*.read` | all |
| `customer` | customer-company user of the portal; audience `customer` | none in identity (only `authenticated` endpoints such as `GET /v1/me`); later portal permissions defined by the portal specs, each limited to the user's own `customer_id`; never any staff-audience permission | `customer` |
| `manager` | supervises staff, approves, sees reports | [DECIDED by owner 22/12/2026, confirmed as proposed] `user.read`, `role.read`, `audit.read`, `settings.read`, later `report.read`, all domain `*.read`, and the `*.approve` permissions as each module spec defines them. No `user.create`, `user.update`, `user.mfa_reset`, `role.manage`, `user_role.assign`, `settings.manage` or `feature_flag.manage` | all |
The `manager` initial permission set is CONFIRMED as listed [DECIDED by owner 22/12/2026, DEC-30]. Record scopes are only `all`, `assigned`, `own` and `customer` for now; further scopes come with the module that needs them [DECIDED by lead, owner may override, DEC-29]. The `customer` scope is new: the policy returns `ScopeCustomer(customerID)` and stores apply `WHERE customer_id = ?` in SQL.

Bootstrap [DECIDED by owner 22/12/2026, DEC-13]: the first `administrator` is created by a one-time CLI command (`htm-medico-api bootstrap-admin`) run by the operator on the deploy console with instance-role access to the secrets. It creates an `invited` user holding the `administrator` role and prints a one-time invite link ONCE to the console. The link is NOT emailed. Requirements:
- the token is single-use, expires after 24 hours (shorter than the normal 72 h invite), and only its SHA-256 hash is stored in `user_tokens` (purpose `invite`);
- the link is never logged anywhere beyond the console output (no application log, no audit payload, no CI log, no event); the console output is the operator's responsibility to protect and clear;
- the command refuses to run (non-zero exit, no output of any link) if an administrator already exists in any state other than `deactivated` or `anonymised`; this check and the insert run in one transaction so two concurrent runs create at most one administrator;
- running it is audited (`identity.bootstrap.run`, actor type `system`, operator identity from the instance role or OS user where available, no link, no email in the audit payload); a refused run is audited too;
- the person accepts the invite like any user: sets a password (breached check, P6), enrols TOTP, receives recovery codes;
- if the link expires unused, the operator re-runs the command, which is allowed only while no administrator has activated; the earlier token is superseded;
- the administrator's email is read from an interactive prompt or an environment variable (not a command-line argument, which lands in shell history and process lists) and is stored encrypted like any email.
An administrator whose own MFA is lost later uses the out-of-band path in 9.3 [DECIDED by lead, owner may override, DEC-24].

## 7. Field encryption and blind index (design summary; decision in ADR 0011)
- Algorithm AES-256-GCM. Ciphertext layout `version(1) | key_ver(2) | nonce(12) | ciphertext | tag(16)`. AAD = `table.column` and the row id, so a ciphertext cannot be moved to another row or column.
- Envelope: one AWS KMS customer-managed key per environment per purpose, aliases `alias/htm-medico-<env>-pii` and `alias/htm-medico-<env>-identity-hmac`. The application calls KMS `GenerateDataKey` at start and on rotation, keeps the plaintext data key in process memory only (`mlock` not required, never on disk or in logs), and stores no key material in MySQL. Data keys are cached per `key_ver` with a TTL of 1 hour; KMS calls are therefore not on the login path.
- Blind index: HMAC-SHA256 over the normalised value (email: NFKC, trim, lowercase) with its own key (separate KMS-wrapped secret in Secrets Manager, different from the encryption key). Stored as `BINARY(32)` with `bidx_ver`. Equality lookup only; no partial or prefix search.
- Rotation: yearly or on incident. New `key_ver` is used for all writes; reads use the version stamped on each row; a background job re-encrypts rows in batches (rate limited) and records progress. Blind index rotation: add the new version, lookups try the current version then the previous until the job finishes, then retire the old key. Decrypt and re-encrypt are audited as counts, never values.
- Separate KMS key and table for NRIC/FIN when the gate passes (not here).
- Failure rule: if KMS is unreachable at start the service refuses to start; if it fails at rotation the old version continues.
- Key check: `encryption_key_checks` holds one check value per kind of key and version (HMAC-SHA256 of a fixed text with the key itself). Every process compares it at the start before it uses a key; another key under a known version, or a version that users still need and that is not configured, stops the start. What happens in each case: `docs/runbooks/encryption-keys.md` section 8. [DECIDED by lead 24/12/2026, owner to confirm: owner action 91]
- Test vectors, a rotation test and a "no plaintext email in any table, log or index" scan are mandatory (section 13).

## 8. Authorisation and row scoping
- Middleware: authenticates (cookie or bearer), loads the session record, compares `authz_version` with the cached permission set, then checks the operation's `x-permission` before the handler runs. A route without `x-permission` fails startup and CI (principle 6).
- Services call `authz.Can(ctx, perm, resource)` which returns a **Decision** `{allowed, scope}` for the caller; handlers never test role names. Missing session is 401; authenticated but not permitted is 403; for objects the caller may not see, 404 is returned to avoid leaking existence.
- Scope values [PROPOSED]: `all`; `assigned` (records assigned to the caller, for example the technician's visits, defined by each module); `own` (records the caller created or the caller's own user record). The policy returns a typed filter (`ScopeAll`, `ScopeAssigned(userID)`, `ScopeOwn(userID)`) and each module's store applies it in SQL (`WHERE assignee_id = ?`), never after the fetch. `customer` [DECIDED by owner 22/12/2026, via the customer user type]: records belonging to the caller's `customer_id`; the typed filter is `ScopeCustomer(customerID)`. Only these four scopes exist for now; more (for example "my customers" or site sets) come with the module that needs them, through a spec change [DECIDED by lead, owner may override, DEC-29].
- One role per user [DECIDED by owner 22/12/2026]: the effective grant is exactly the role's permissions with the scope set on each; there is no union and no widest-scope rule. A user needing a mix gets a purpose-made role.

### 8.1 Customer users and row scoping [DECIDED by owner 22/12/2026]
Identity provides: the `customer` user type, `users.customer_id`, the `customer` role and scope, and `ScopeCustomer`. Identity does not build customer portal endpoints; each portal module spec does, and each must satisfy this checklist before its code starts.
- Every customer-facing endpoint declares a customer-audience permission and derives `customer_id` only from the session, never from a path, query or body parameter. A request naming another customer's id returns 404 (not 403), so existence is not leaked.
- The store applies `WHERE customer_id = ?` in SQL for every read and write; no filter after fetch; no join that can expose another customer's rows (for example through shared sites, contacts or contracts).
- Customer users must never see internal notes, other customers, costs, prices or margins, or staff data (names, emails, assignment of staff beyond what a portal spec explicitly allows). Response schemas for customer endpoints are separate types from staff schemas (allow-list of fields, not a filtered staff object).
- Staff-only endpoints (all identity admin, audit, settings, roles, and every endpoint without a customer-audience permission) return 403 to a customer user, enforced by the permission audience and by tests.
- Mass enumeration: ids are UUIDv7 and never sequential; list endpoints are keyset-paged with a hard `limit` cap; per-user and per-IP rate limits apply to customer users (9.4); unusual volumes of 404s from one customer user raise an alert [PROPOSED].
- Customer deactivation: when the customer module deactivates a customer company, ALL its users are deactivated immediately, with sessions and refresh tokens revoked at once so they cannot sign in, via an event (`customer.deactivated`) [DECIDED by owner 22/12/2026, DEC-31]. Their data is kept per the retention rules. Reactivating the company does NOT reactivate its users; an administrator reactivates each user deliberately. Re-linking a user to another company is not allowed; a new user is created instead.
- Extra attack surface: customer sign-in exposes the same API to external, less trusted users, so the risks in section 17 apply. Consider a separate `x-permission` audience (implemented as `permissions.audience`, 4.1) so a staff-only permission can never be granted to the customer role.
- Anti-escalation and last-admin guards: P3.
- Deactivated or anonymised users fail authentication; existing sessions are revoked in the same transaction.
- Impersonation ("log in as") is not in scope and not built.

## 9. Authentication details

### 9.1 Password
Argon2id parameters start at memory 64 MiB, iterations 3, parallelism 2, 16-byte salt, 32-byte key, stored as a PHC string with parameters so they can be raised later and rehashed on next login. Benchmarked on the target instance type in P2-02 to land near 100 ms; the result is recorded in the PR. A process-wide semaphore (default CPU count) bounds concurrent hashing so a login flood cannot exhaust memory. Unknown email still performs one dummy Argon2id verification so timing does not reveal existence. 
Breached-password check [DECIDED by owner 22/12/2026]: online k-anonymity range API (Have I Been Pwned style). Only the first 5 hex characters of the SHA-1 of the password leave our servers; the response (all suffixes for that prefix) is compared locally. This is an overseas third-party processor: it is added to `pdpa-data-inventory.md` (D26 and 8.2). **TODO for the owner:** add it to the sub-processor list in `docs/legal/processor-agreement-DRAFT.md` (the architect does not edit the legal draft). Requirements:
- HTTPS only (TLS verification on, no redirects to HTTP), SSRF-safe outbound client (fixed configured host, no user-supplied URL, resolved addresses checked against private and link-local ranges, no redirects followed, response size cap), strict timeout (proposed 1.5 s total, one retry at most).
- Padding header enabled (`Add-Padding: true`) so response size does not reveal the match count.
- No password, full hash or suffix is ever logged, traced, put in an error body or a metric label; the 5-character prefix is also not logged. No personal identifier (email, user id, IP, session) is in the request; send a generic fixed `User-Agent`, no cookies, no auth header carrying our identity.
- Vendor: HIBP Pwned Passwords range API (k-anonymity, padding on, `Add-Padding: true`) [DECIDED by lead, owner may override, DEC-23].
- Failure mode [DECIDED by lead, owner may override, DEC-23]: FAIL OPEN. If the service times out or errors, fall back to a local common-password denylist (embedded in the release, top common and known-bad passwords) and accept the password if it passes that list; the degraded state is logged (without any password data) and raises a metric and an alert. The alternative, fail closed (reject all password sets while the service is down), would block invites and resets and is not adopted.
- The check runs on set and change only (invite accept, reset, change), never at login. Result is cached nowhere. Error code `auth.password_breached`.
- Tests: known-bad fixture password rejected through a fake range server; timeout and 5xx trigger the fallback and the degraded log line; log capture scan proves no password, hash or prefix appears; client refuses redirects and private addresses.

### 9.2 TOTP
RFC 6238, SHA-1, 6 digits, 30 s step, accept the current step and one step either side, each accepted step is stored (`last_used_step`) and cannot be reused. Secret 160 bits, shown once as QR and base32 text during enrolment, encrypted at rest, never logged, never returned again.

### 9.3 Recovery and lost-phone paths
1. Recovery code at the MFA step (consumes one; user emailed; warning at 2 remaining).
2. Lost phone and no codes: the user contacts an administrator with `user.mfa_reset`. [DECIDED by owner 22/12/2026] Any administrator may reset alone, with no second approver (this was the owner's choice; the architect had recommended two-person approval through the P3-04 approval service). The identity service removes the factor and codes, revokes all sessions and refresh tokens, sets the user to require enrolment at next login, regenerates recovery codes at re-enrolment, and emails the target user. Mitigations that remain:
   - every reset is audited with actor, target and a mandatory reason (free text, minimum 15 characters, not empty or whitespace [DECIDED by lead, owner may override, DEC-27]), and requires step-up (P5);
   - the target user is notified by email on the address of record (and, [PROPOSED], all other administrators receive a summary notice without personal data);
   - [DECIDED by lead, owner may override, DEC-27] a reset of a user who holds the `administrator` or `manager` role raises an alert (email and security metric) to all OTHER administrators, naming the actor, the target user id and the reason, so a second person can challenge it; the alert does not block the reset;
   - the target's sessions and refresh tokens are revoked in the same transaction, and recovery codes are invalidated and regenerated at the new enrolment;
   - an administrator cannot reset their own MFA (P4); an administrator whose own MFA is lost needs an out-of-band procedure run by operations with instance-role access: the operator runs `htm-medico-bootstrap` with `HTM_BREAKGLASS_MODE=mfa_reset` (separate, explicit mode; address and written reason of at least 15 characters in environment variables, never arguments). It resets only that administrator's second factor: factors, recovery codes and every session go, open pre-auth tokens die (authz_version is raised), the password stays required and a new phone is registered at the next sign-in. It is refused unless the address belongs to an ACTIVE administrator and no other active administrator exists (then the normal reset applies). It writes one audit entry `identity.breakglass.mfa_reset` (actor type `system`, operator identity, reason; refusals are audited as `identity.breakglass.refused`) and emits the ids-only events `identity.mfa.reset` (mail to the administrator's own address) and `identity.mfa.reset_alert` (alert to the other administrators); the command prints no address, id or secret [DECIDED by owner 23/12/2026, DEC-24, DEC-34 (7)];
   - the endpoint is rate limited (9.4);
   - the last-administrator guard (P3) still applies.
   Residual risk: a single compromised or malicious administrator can take over any account, including a customer user's account, by resetting its MFA and then using a password reset. See section 17. Identity verification before a reset [DECIDED by owner 22/12/2026, DEC-14]: there is NO fixed procedure; the administrator uses their own judgement and must record the mandatory reason in the audit log (the system cannot verify identity and does not pretend to). Residual risk: impersonation or social engineering of an administrator (for example a caller posing as a technician or as a customer user) has no procedural defence; the controls above only make the abuse visible and recoverable after the fact (section 17). Applies to technicians and customer users alike.
3. Self-service re-enrolment of a new device while logged in uses step-up and `POST /v1/me/mfa/rotate/*`.

### 9.4 Lockout and rate limits (all [PROPOSED] values except the threshold of 5 and the 15 minute first lockout, which are [DECIDED by owner 22/12/2026])
| Control | Limit | Behaviour |
|---|---|---|
| Failed password per account | 5 consecutive in 15 min [PLAN] | account `locked` (P7): first lockout 15 min automatic unlock [DECIDED]; escalation [DECIDED by lead, owner may override, DEC-25] 2nd lockout within 24 h 1 h, 3rd and later 24 h, level resets after 24 h without a failure; an administrator can unlock sooner (`user.unlock`, audited, escalation level kept); failure counter reset on success; email notice to the user at every lockout; every lockout and unlock audited (`identity.login.locked`, `identity.user.unlock`) and emitted as events; the response to the login attempt never discloses the lock |
| Failed TOTP or recovery per pre-auth token | 5 | token destroyed; counts toward the account counter |
| Login per IP | 20 per minute, 200 per hour | 429 with `Retry-After` |
| Login per account blind index | 10 per hour (even for unknown accounts, so it does not reveal existence) | 429 |
| Credential stuffing and public sign-in surface (up to 5,000 customer users, DEC-16) [PROPOSED] | per-IP and per-account throttling as above, plus a per-IP count of distinct accounts attempted (more than 10 distinct accounts in 10 minutes from one IP raises an alert and a stricter limit); Cloudflare Turnstile challenge on the sign-in form after 3 failed attempts for that account or IP within 15 minutes, verified server-side before the password is checked; if Turnstile is unavailable the stricter throttle applies instead of opening the form | challenge required, then 429 if still failing; Turnstile token and verdict contain no password or email; Turnstile is a third-party processor (IP is sent to it): ADR and inventory entry needed before build |
| Authenticated API requests per customer user | [PROPOSED] 120 per minute and 2,000 per hour per user id, plus the per-IP limit; stricter than staff because of the larger exposure; values tuned by the portal specs | 429 with `Retry-After`; repeated breaches raise an alert |
| Admin MFA reset | [PROPOSED] 5 per administrator per hour, 20 per day across all administrators | 429; every attempt audited |
| Forgot-password per IP | 5 per hour; per account 3 per hour | always 202; sends nothing beyond the limit |
| Refresh per session | 10 per minute | 429 |
| Invite resend per user | 3 per day | 429 |
| Admin endpoints | 60 per minute per user | 429 |
All counters live in Redis with TTL; the lock itself is also written to `users.locked_until` so it survives a Redis restart. The escalation level and the time of the last lockout are stored in `users` (`lockout_level SMALLINT`, `last_lockout_at DATETIME(3)`) so they also survive a Redis restart. Automatic unlock needs no job: a login after `locked_until` simply proceeds and the status is cleared on that success. If Redis is down the login endpoint fails closed (503), never open.

### 9.5 Web session
Cookie `__Host-htm-medico-sid`, HttpOnly, Secure, SameSite=Lax, Path=/, no Domain. Value = 256-bit random, only its SHA-256 is used as the Redis key. A new session id is issued at login, after MFA, after step-up for privilege change, and after password change (fixation). Idle TTL 30 min sliding, refreshed only by user-initiated requests: the web client sets the header `X-HTM-Medico-User-Activity: 1` on requests caused by user actions, and background polling (for example a live map) omits it and does not extend idle time [DECIDED by lead, owner may override, DEC-22]; absolute 12 h fixed at creation; both enforced on every request. `last_seen_at` in MySQL is written at most once per minute. CSRF: required header `X-HTM-Medico-CSRF` (constant value acceptable because cross-site requests cannot set custom headers without CORS) and Origin must match the configured app origin on unsafe methods. CORS allows only the configured app origin.

### 9.6 Native tokens
- Access token: 256-bit opaque random, 15 minutes, stored as hash in Redis (revocable, no JWT, so no key distribution and instant revocation). Sent as `Authorization: Bearer`.
- Refresh token: 256-bit random, hash in MySQL, rotates on every use, one `current` per family, reuse of a rotated token revokes the family with no grace window (3.5, DEC-12). Sliding window 30 days (P8): each rotation extends `expires_at` to 30 days from that rotation, but the family cannot outlive the native session absolute limit of 30 days from login [DECIDED by owner 22/12/2026, DEC-10]; after that the user signs in again with password and MFA. The owner chose this most convenient option over the architect's recommendation of 12 hours (risk in section 17; controls in 9.7).
- The native client stores the refresh token in the platform keystore (iOS Keychain, Android Keystore). No token in URLs or logs.
- Native login uses the same password and TOTP steps; `device_label` is user supplied and shown in the session list.

### 9.7 Native 30-day session controls and sensitive actions [DECIDED by owner 22/12/2026, DEC-10; requirements below are REQUIRED by the spec because of the long session, the sensitive-actions list, step-up window, `session.kill_all` and device-bound tokens "if feasible" are [DECIDED by lead, owner may override, DEC-26]]
A lost or stolen phone stays usable for up to 30 days unless it is revoked (section 17). Web sessions stay 30 min idle and 12 h absolute. For native sessions the build MUST provide:
1. **Remote revoke by the user:** `DELETE /v1/me/sessions/{id}` and `POST /v1/me/sessions/revoke-others` (section 5), from the web UI or another device. Effect is immediate: the refresh token family is revoked and the Redis access token record deleted, so the stolen device is locked out within the 15 minute access token life at most, and at once for any request that checks the session record (the access token record is looked up in Redis on every request, so revocation is immediate, not at expiry).
2. **Remote revoke by an administrator:** `user.session_revoke` per session, per user, and the per-user revoke-all in section 5.
3. **Device and session list:** `GET /v1/me/sessions` and `GET /v1/users/{id}/sessions` with device label, client type, created, last seen, expiry. A new native login sends the user an email notice naming the device label and time (DEC-21). A sign-in from a new device or a new IP sends the same security email on web and native.
4. **Device-bound refresh tokens, if feasible:** the app generates a device key pair in the platform keystore (Secure Enclave / StrongBox) at first login and registers the public key; each refresh request is signed by that key (proof of possession) so a copied refresh token alone is useless. If the client platform cannot support this, fall back to the opaque `device_id` stored with the family and checked on refresh (weaker: it does not stop a token plus device id copied together). Device binding is "if feasible" and does not block release [DECIDED by lead, owner may override, DEC-26]; feasibility is for the native app spec to confirm; the identity API accepts an optional `deviceId` on native login and optional `deviceId`, `devicePublicKey` and `signature` on `/v1/auth/token/refresh`, and enforces the binding on the server when the family has a device key (Contract alignment 22/12/2026).
5. **Sliding refresh window** of 30 days with the 30 day absolute cap (P8, 9.6), rotation on every use, no grace window, reuse revokes the family.
6. **Sensitive actions force fresh MFA** (step-up, valid for 10 minutes and recorded as `mfa_at` [DECIDED by lead, owner may override, DEC-26]), for web and native alike, regardless of how recently the user logged in. The list [DECIDED by lead, owner may override, DEC-26] lives in the permission catalogue as `sensitive = 1` plus these identity actions: change password; change email; change, rotate or regenerate MFA; role definition changes and role assignment; user administration (deactivate, reactivate, MFA reset, anonymise; invite and unlock are not sensitive); revealing masked personal data; exports (including `audit.export`); approvals (`*.approve`, once modules define them); partner-credential and API-key settings; `settings.manage`; `feature_flag.manage`; `session.kill_all`. Each module spec marks its own sensitive permissions; the catalogue is checked in CI so a permission flagged sensitive without step-up enforcement fails the build. Without a fresh MFA, the API answers 401 `auth.step_up_required`.
7. **Admin kill-all-sessions:** `POST /v1/sessions/revoke-all` (permission `session.kill_all`, step-up, reason, typed confirmation) for a suspected breach or a lost batch of devices. Runbook entry required.
8. **Revocation hooks:** password change, MFA reset or rotation, role change that removes access, deactivation and anonymisation end all native sessions and families in the same transaction.
9. **Idle behaviour on native:** no idle timeout is specified for native beyond the access token life; the 30 day absolute limit and the sliding refresh window apply. Whether to add an app-side lock (biometric or PIN on app open) is for the native app spec and is recommended [PROPOSED].

## 10. Events (outbox, JSON Schema in `contracts/events/`, versioned, no personal data in payloads)
Payloads carry ids only; the notification worker looks up and decrypts the address. Invite and reset tokens are never in an event: the worker that handles `identity.invite.requested.v1` or `identity.password_reset.requested.v1` generates the token, stores its hash and sends the link, so plaintext tokens exist only in worker memory and the email.
Events that lead to a link carry `request_id`, the id of their own request: the worker makes a link only while exactly that request is open, and a newer request supersedes the older one. A link event without `request_id` goes to the dead-letter topic.
| Event | When | Consumers |
|---|---|---|
| `identity.invite.requested.v1` | invite or resend | notification worker |
| `identity.password_reset.requested.v1` | forgot password for an existing active user | notification worker |
| `identity.user.activated.v1` | invite accepted and MFA enrolled | other modules (cache) |
| `identity.user.deactivated.v1` | deactivation | modules holding assignments (re-assign work) |
| `identity.user.anonymised.v1` | erasure | all modules clear display caches |
| `identity.user.locked.v1`, `identity.user.unlocked.v1` | lockout changes | notification worker |
| `identity.roles.changed.v1` | user roles or role permissions changed (carries affected user ids or role id) | authz cache invalidation |
| `identity.mfa.enrolled.v1`, `identity.mfa.reset.v1`, `identity.recovery_code.used.v1` | factor changes | notification worker |
| `identity.password.changed.v1` | change or reset | notification worker |
| `identity.session.revoked.v1` | forced end | gateway or stream services |
| `identity.refresh.reuse_detected.v1` | reuse (no grace window) | notification worker, security alert |
| `identity.session.kill_all.v1` | admin kill-all-sessions | gateway or stream services, notification worker (security alert to administrators) |
| `identity.role.privileged_granted.v1` | `administrator` or `manager` role assigned [DECIDED by owner 22/12/2026, DEC-20] | notification worker (notice to the other administrators) |
| `identity.mfa.reset_alert.v1` | [DECIDED by lead, DEC-27] MFA reset of an administrator or manager | notification worker (alert to the other administrators) |
| `identity.email_change.requested.v1` | [PROPOSED] administrator email change; id/code-only payload; the worker sends the verification link to the new address | notification worker |
| `identity.user.reactivated.v1` | [PROPOSED] reactivation of a deactivated user; id/code-only payload; forces a password reset | notification worker, modules holding assignments |
Consumers dedupe on `event_id`. Successful and failed logins are audit records and metrics only, not queue events (volume and no consumer).

Audit action names (append-only, one record per change, written in the same transaction): `identity.user.invite`, `.activate`, `.update`, `.deactivate`, `.reactivate`, `.unlock`, `.anonymise`, `.roles_set`, `identity.role.create|update|permissions_set|retire`, `identity.mfa.enrol|reset|recovery_used|recovery_regenerated`, `identity.password.change|reset`, `identity.session.revoke`, `identity.session.kill_all`, `identity.bootstrap.run`, `identity.login.success|failure|locked`, `identity.refresh.reuse_detected`, `identity.step_up`. Failed logins for unknown accounts record the request id, IP (if kept) and an HMAC of the attempted email (never the email itself). Before and after values for user records store ids and masked values only.

## 11. Concurrency and consistency
- Optimistic concurrency with `version` on users and roles; 409 `identity.version_conflict`.
- Two admins editing the same role: one wins by `version`. Two simultaneous role assignments for one user: row lock on the `users` row (`SELECT ... FOR UPDATE`) then replace, lock order users then roles.
- Token consume and TOTP step consume are single guarded UPDATEs checked by rows affected, so two parallel requests cannot both succeed.
- Refresh rotation inside one transaction: mark current as rotated (guarded `WHERE status='current'`), insert the new one; if rows affected is 0 the request is a reuse and the family is revoked.
- Last-admin guard evaluated inside the same transaction with a lock on the administrator role's user set, so two concurrent deactivations cannot both pass.
- `authz_version` increments with the role change in the same transaction; the middleware reads the version from Redis session data and compares with a cached value kept in Redis (`authz:ver:<user_id>`), so revocation of permissions is effective on the next request.
- Parallel login attempts: lockout counter is a Redis atomic INCR; the transition to `locked` is a guarded UPDATE.
- Deadlock and lock-wait retries use the shared helper (1213, 1205).

## 12. Performance budget (staging instance sized like production)
| Operation | Budget |
|---|---|
| `POST /v1/auth/login` (password step) | p95 <= 400 ms, p99 <= 700 ms at 10x expected concurrent logins (P2 acceptance), dominated by Argon2id (about 100 ms) |
| `POST /v1/auth/mfa/verify` | p95 <= 150 ms |
| Session check plus permission check on any authenticated request | p95 <= 5 ms added (Redis hit; cache miss <= 30 ms) |
| `GET /v1/me` | p95 <= 50 ms |
| `POST /v1/auth/token/refresh` | p95 <= 100 ms |
| Admin list and edit endpoints | p95 <= 200 ms |
| Memory per hash | 64 MiB times semaphore size, sized so 10x logins queue rather than fail; queue wait over 2 s returns 503 with `Retry-After` |
Scale [DECIDED by owner 22/12/2026, DEC-16]: up to 200 staff and up to 5,000 customer users; concurrent sessions at peak a few hundred. Test and sizing numbers derived from it are [PROPOSED]:
- baseline peak: 300 sessions starting within 5 minutes, about 1 password login per second on average, 3 per second in the busiest minute;
- the 10x login test: 30 password logins per second sustained for 5 minutes against staging, plus 5,000 distinct accounts in the data set, with p95 and p99 as above;
- Argon2id concurrency semaphore: 4 concurrent hashes (one per vCPU of the 4 vCPU staging and production size, about 40 hashes per second at 100 ms), 256 MiB peak for hashing; waiting queue capped at 64, wait over 2 s returns 503 with `Retry-After`; the load test confirms or changes the numbers;
- rate limits in 9.4 are checked against shared office addresses (several customer users behind one NAT address) so the per-IP limit does not lock out a whole customer.

## 13. PDPA (update D05 in `pdpa-data-inventory.md`)
| Data | Where | Protection | Retention and erasure |
|---|---|---|---|
| Email (login) | `users.email_enc`, `email_bidx` | field encryption plus blind index | anonymise: overwrite `email_enc` with a random value and `email_bidx` with a random value so the address can be reused; keep row id |
| Display name | `user_profiles` | field encryption | cleared on anonymise (shown as "Former user") |
| Password hash | `users.password_hash` | Argon2id | set NULL on anonymise |
| TOTP secret | `mfa_factors.secret_enc` | encrypted | deleted on deactivate/anonymise |
| Recovery codes, tokens | hashed | HMAC or SHA-256 | deleted on use, expiry or anonymise; expired token rows purged nightly |
| Session metadata, IP, user agent | `sessions` | IP encrypted; kept for security investigation | IP and user agent kept 12 months, then `client_ip_enc` set NULL and `user_agent` cleared (anonymised); the session row stays [DECIDED by owner 22/12/2026, DEC-15]; the purpose (security investigation) must be stated in the privacy notice |
| Audit records | audit | actor ids retained, masked values | forever per plan; DPO confirms (D19). The login audit entry stays; the IP and user agent fields inside login audit records are anonymised after 12 months (DEC-15) |
| Redis | session and counters | no PII in keys; email not stored | TTL |
Rules: no email, name, token, password or TOTP secret in logs, URLs, traces, metrics labels, error bodies or the search index; access to another user's profile through `user.read` is audited per view of the detail endpoint (a list is not audited per row). Lawful basis for staff accounts is OPEN (D05) for the DPO. Retention of a deactivated user's data before anonymisation is [PROPOSED: anonymise 12 months after deactivation unless a legal hold] for owner confirmation (not an open question; a legal hold suspends the purge). Identity holds no NRIC/FIN. Customer users [DECIDED by owner 22/12/2026]: their email and name are personal data of customer staff, handled exactly like staff accounts; lawful basis, notice wording and retention for customer users are for the DPO (`pdpa-data-inventory.md` D25 and open question 15 in that file). Overseas processors involved: AWS and the breached-password range service [DECIDED by owner 22/12/2026] (only a 5-character SHA-1 prefix leaves the system, no personal identifier; inventory D26 and section 8.2; owner TODO to list it in the sub-processor list of `docs/legal/processor-agreement-DRAFT.md`).

## 14. UI

Screens (React, shadcn/ui, `features/identity`). Every screen has loading, empty, error and 401/403 states.
| Screen | States and rules |
|---|---|
| Sign in | email and password; generic error on failure; 429 shows wait time; never says "locked"; autocomplete attributes for password managers; no credentials in URL |
| MFA code | 6-digit input; "use a recovery code" link; remaining attempts not shown; expired pre-auth returns to sign in |
| MFA enrolment | QR plus text secret, confirm code, then recovery codes shown once with "I saved them" confirmation and copy and print buttons; cannot skip |
| Forgot password, reset password | always shows the same confirmation; breached or weak password message; token invalid page |
| Accept invite | set password, then enrolment |
| Forced password change | |
| Session expiry | idle warning at 2 minutes left with "stay signed in" (calls `/v1/me` to refresh); on expiry redirect to sign in preserving the target path (path only, no data) |
| Step-up dialog | TOTP prompt when an API call returns `auth.step_up_required`, then the action retries |
| Profile | display name, change password, sessions list with revoke, regenerate recovery codes, change authenticator |
| User list | filters status, role, customer; exact-email search uses `POST /v1/users/lookup` (email never in the URL); status badge; actions column depends on permissions; cursor paging |
| User detail and invite | roles multi-select, status, history from audit, buttons: deactivate, unlock, reset MFA, resend invite, revoke sessions, anonymise (each with reason dialog and step-up) |
| Role list and editor | permission matrix grouped by module with scope selector, system role locked, user count, retire |
| No-access page | 403 target; no data about what exists |
| App layout and menu | menu built from `GET /v1/me` permissions; hidden items are convenience only |
Accessibility WCAG 2.1 AA; all error text through i18n keys; Singapore date format DD/MM/YYYY in Asia/Singapore.

## 15. Tests

Unit and table tests: state machines (every allowed and every forbidden transition), password policy, TOTP window and replay, Argon2id encode and verify, lockout counter, scope resolution (one role per user, no union), user type and customer link invariants (customer requires `customer_id` and a customer-audience role; staff forbids it; CHECK constraint), ciphertext format and AAD binding, blind index normalisation vectors.

Integration (testcontainers: real MySQL, Redis; fake KMS only at the KMS client boundary):
- Invite to active, forgot to reset, admin MFA reset to re-enrolment, role change effective on the next request, deactivate revokes sessions, refresh rotation, anonymise then email reusable.
- Concurrency: 50 parallel redeems of one invite token (exactly one wins); 20 parallel refreshes of one token (one wins, family revoked on the others); two parallel last-admin deactivations (one rejected); parallel TOTP submissions of one code (one accepted); parallel role edits (version conflict).
- Rotation: rotate encryption key and blind index key with live data; lookups stay correct throughout.

Negative authorisation (each endpoint in section 5, table driven from the OpenAPI document so a new endpoint without a case fails the test):
- no session 401; expired idle and expired absolute 401; revoked session 401; wrong permission 403; a user with `user.read` but not `user.update`; escalation attempts (grant a permission not held, edit own role, assign `administrator` without holding it); another user's session id on `/v1/me/sessions/{id}` 404; scoped role cannot fetch a record outside the scope (placeholder fixture module); technician cannot reach admin endpoints by direct URL; role changes visible immediately; permission removal while a session is open is enforced.

Login security tests (P2-06):
- Generic error and equal response shape and timing class for unknown versus known email; no lockout disclosure; forgot-password response identical for unknown email.
- Lockout at 5, automatic unlock after 15 min (controllable clock), administrator unlock sooner, counters survive Redis restart (lock and escalation level persisted); Redis down fails closed; escalation (15 min, 1 h, 24 h) and its reset after 24 h without failures (DEC-25); user email and audit record at every lockout; the lock is never disclosed in the response.
- Password policy: reuse of an old password is accepted (no history), no expiry forces a change, a 12 character breached password is refused.
- Bootstrap command: prints the link once; link hash only in MySQL; token single use and expires at 24 h; refuses to run when an administrator exists; two concurrent runs create one administrator; link absent from logs, audit payload and events (log-capture scan); nothing emailed.
- Native 30 day session: absolute cap at 30 days with a controllable clock, sliding refresh window, remote revoke by the user and by an administrator takes effect on the next request, device and session list, kill-all revokes every web and native session, sensitive actions return 401 `auth.step_up_required` without fresh MFA and succeed with it (table driven over the sensitive list in 9.7), device-bound refresh (if built) rejects a copied token without the device signature.
- Rate limits per IP and account. CSRF: missing header or bad Origin rejected. Cookie flags exact. Session fixation: id changes at login.
- Pre-auth token single use and expiry; TOTP replay rejected; brute-force of recovery codes limited.
- Refresh reuse detection with no grace window: a second use of a rotated token, even immediately after rotation, revokes the whole family; access token revoked immediately on logout.
- TLS only (HTTP refused or redirected, HSTS present). Log capture scan across the whole run: no email, password, token, TOTP secret or recovery code appears. DB scan: no plaintext email in any column or index. Secrets absent from error bodies and traces.
- Password breached check rejects a known-bad fixture password through a fake range server; fail-open fallback, redirect and private-address refusal, and log-capture checks as listed in 9.1.
- Customer user negative authorisation (table driven from the OpenAPI document; applies now to identity endpoints and is a mandatory template for every portal module spec): a customer user gets 403 on every staff-only endpoint (all identity admin endpoints, audit, settings, roles); a customer user cannot read or change another customer's records (404, never 403); a `customer_id` supplied in path, query or body is ignored or rejected and the session value used; mass enumeration (sequential and random ids, many pages) returns nothing foreign and is rate limited; customer responses contain no internal notes, cost fields, staff data or other customers (response schema allow-list test); a customer role cannot be granted a staff-audience permission (422 `identity.role_audience_mismatch`); staff cannot get a `customer_id` and a customer cannot be created without one; no self-registration endpoint exists (route scan); customer MFA is enforced and a customer session follows idle and absolute limits; a deactivated customer's users lose access on the next request; per-customer-user rate limit returns 429.
- MFA reset by one administrator: succeeds alone with reason and step-up; an empty reason is refused; own-account reset refused; target sessions revoked, recovery codes regenerated at re-enrolment, email sent, audit record written; rate limit returns 429; a reset of an administrator or manager alerts the other administrators.
- Role change (one role per user): audited with before and after, effective next request, audience mismatch refused.
- Playwright journeys: first login with enrolment, login with TOTP, recovery code login, forgot and reset, session idle expiry, admin invites and deactivates a user, role matrix edit, 403 page.
Coverage floor 80% on services and domain code; every bug fix starts with a failing test.

## 16. Acceptance criteria
1. A bootstrapped administrator (one-time link printed once to the console, 24 h, never emailed) logs in with password, enrols TOTP, receives recovery codes, and reaches a permission-gated page; a user without the permission gets 403 on the API and no menu item.
2. Every operation in the generated OpenAPI has `x-permission`; startup and CI fail otherwise, and CI fails if a value is not in the catalogue.
3. Web idle 30 min and absolute 12 h expiry are enforced server side (verified with a controllable clock); password change and deactivation revoke all sessions.
4. Fifth consecutive failure locks the account; the response never discloses it; the lock ends automatically after 15 minutes and an administrator can unlock sooner; an email is sent and the lockout is audited.
5. Native flow proven by API tests: login with MFA, access expiry, refresh rotation, reuse (no grace window) revokes the family, 30 day absolute cap, remote revoke by user and by administrator, kill-all, step-up on every sensitive action in 9.7.
6. Admin MFA reset requires reason and step-up, revokes sessions, forces re-enrolment, notifies the user and is audited; an admin cannot reset their own.
7. No plaintext email or name in MySQL, Redis keys, logs, traces, search or error bodies; ciphertext moves between rows fail to decrypt; key rotation test passes.
8. Role or permission change affects the user's next request.
9. 10x concurrent login test stays inside the section 12 budget (Argon2id memory bounded).
10. Every identity change produces one audit record in the same transaction; audit writes survive a rollback test only when the change commits.
11. All tests in section 15 pass; `make verify` green; AI review no blockers.
12. `pdpa-data-inventory.md` D05 row updated (and D25, D26, 8.2 entries present); OpenAPI and event schemas committed before code.
13. A customer user can be invited by staff only, linked to exactly one customer, must enrol MFA, and every customer-user negative authorisation test in section 15 passes.
14. Exactly one role per user is enforced by schema and API; a role change is audited and effective on the next request.
15. The breached-password check uses the SSRF-safe range client, fails open to the local denylist with a logged degraded state, and logs no password, hash or prefix.

## 17. Risks
- **Scope change against the master plan (action for the owner).** MASTER-PLAN says the customer portal is not covered. Decision DEC-1 (customer users sign in) changes that scope: effort, schedule, test load, the P2 negative-authorisation suite, the customer-facing module specs and the DPO review of customer users all grow. The architect has NOT edited MASTER-PLAN or PROGRESS; the owner will update them. Identity provides only the account type and scoping primitive; the portal screens and endpoints are separate module specs and cannot start until this spec is approved.
- **Larger attack surface.** External customer users reach the same API as staff. Mitigations: staff and customer permission audiences, row scoping from the session only, 404 instead of 403 for foreign records, response allow-list types, MFA for all, per-user rate limits, enumeration alerts, and the negative authorisation suite as a gate for every portal spec. Residual risks: a missed `customer_id` filter in a future module leaks data across customers (the suite and review must catch it); credential stuffing against customer accounts; phishing of customer staff.
- **MFA reset by a single administrator (DEC-6, owner's choice against the architect's recommendation of two-person approval).** Residual risk: one compromised or malicious administrator can take over any account, staff or customer, by resetting MFA and then a password. Mitigations kept: audit with reason, email to the target, revoked sessions, regenerated recovery codes, no self-reset, rate limits, step-up, last-admin guard. Recommended compensating controls: alert on any reset outside business hours, monthly review of reset audit records by the owner or DPO, and revisit two-person approval once the approval service (P3-04) exists.
- **No fixed identity check before an MFA reset (DEC-14, owner's choice).** The administrator's judgement plus a mandatory logged reason is the only check. Residual risk, in addition to the single-administrator risk above: impersonation or social engineering of an administrator (a caller claiming to be a technician or a customer user who lost their phone) has no procedural defence, and a successful reset followed by a password reset gives account takeover. Mitigations kept: audit with reason, email to the real user at the address of record (the main detection control: the genuine owner sees an unexpected reset), session revocation, "cannot reset own MFA", rate limits, step-up. [DECIDED by lead, owner may override, DEC-27] the reason is required with a minimum length, and a reset of a user holding the `administrator` or `manager` role alerts the other administrators.
- **30 day native session (DEC-10, owner chose the most convenient option over the architect's recommendation of 12 hours).** A lost or stolen phone remains usable for up to 30 days unless it is revoked, and the user may not notice or report the loss quickly. Mitigations required by section 9.7: remote revoke by the user and by an administrator, device and session list, new-login email notice, device-bound refresh tokens if feasible, sliding refresh window, no grace on rotation (reuse revokes the family), a defined list of sensitive actions that force fresh MFA (so a thief holding only the phone cannot change credentials, reveal personal data, export or approve), and an admin kill-all-sessions action. Residual risk: anything not on the sensitive list, including reading the data the user can read, is possible from the stolen device until revocation. Recommended: an app-side lock (biometric or PIN), and a runbook step "lost phone: revoke sessions" for the office. The owner can shorten the limit later by configuration without a schema change.
- **No password history and no forced expiry (DEC-11).** Consistent with current NIST guidance and the owner's choice; a leaked password stays valid until someone notices. Relies on the breached-password check, mandatory MFA, lockout and change on suspected compromise.
- **Lockout as a denial-of-service lever (DEC-9).** Anyone who knows an email can trigger a lock for 15 minutes, and with the escalation (DEC-25) up to 24 hours, which blocks a technician in the field. Mitigations: per-IP limits, administrator unlock, notification, alert on repeated lockouts of one account. The escalation values were set by the lead engineer (DEC-25); the owner may choose a flat 15 minutes instead.
- **Bootstrap link on a console (DEC-13).** Anyone who can read the deploy console output within 24 hours can take over the first administrator account. Mitigations: single use, 24 h, hashed storage, never logged beyond the console, refuses to run if an administrator exists, audited; the operator should run it from a protected session and activate immediately.
- **Breached-password service dependency (DEC-5).** Overseas processor; availability risk handled by fail-open with local denylist (DEC-23); privacy risk limited to a 5-character hash prefix. Needs the processor agreement entry (owner TODO).
- **One role per user (DEC-4).** More purpose-made roles to maintain and a risk of role sprawl; mitigated by role cloning in the Settings screen and role audit.
- **Pagination conflict.** MASTER-PLAN and database standard text mentioning `{items, page, total}` conflicts with the keyset cursor decision (DEC-8); to be reconciled by the owner.

## 18. Decisions log
| Ref | Date | Decision | Decided by | Effect in this spec |
|---|---|---|---|---|
| DEC-1 (was Q1) | 22/12/2026 | Staff and customer users sign in. Customer onboarding by staff invite only; MFA and session policy as staff; every customer-facing endpoint row-scoped with negative authorisation tests; customers never see internal notes, other customers, costs or staff data; per-user rate limits; consider a separate permission audience. Portal screens and endpoints are separate module specs. | Owner | R1, R11, 1 Scope, 4.1 to 4.3, 5, 6.3, 8.1, 15, 16, 17 |
| DEC-2 (was Q2) | 22/12/2026 | One customer company per user: exactly one `customer_id` on a customer user, none on staff. | Owner | R12, 4.1 |
| DEC-3 (was Q3) | 22/12/2026 | Starter roles: `administrator`, `office_staff`, `technician`, `auditor`, `customer`, `manager`. Roles are data; others added later in Settings. Manager approves and sees reports; approval rules (plan 8.7) arrive with their modules. Manager's initial permission set confirmed as proposed [DECIDED by owner 22/12/2026, DEC-30]. | Owner | 6.3 |
| DEC-4 (was Q5) | 22/12/2026 | Exactly one role per user. A mix needs a purpose-made role. Role change audited. | Owner | R13, 4.1, 4.5, 5, 8, ADR 0011 |
| DEC-5 (was Q8) | 22/12/2026 | Breached-password check via online k-anonymity range API (5-character SHA-1 prefix only). Overseas processor: in PDPA inventory (D26, 8.2); owner TODO to add to the sub-processor list in the processor agreement draft. Fail-open with local denylist and the HIBP vendor [DECIDED by lead, owner may override, DEC-23]. | Owner | R4, 9.1, 13, inventory |
| DEC-6 (was Q12, MFA reset part) | 22/12/2026 | Any administrator may reset a user's MFA alone, no second approver (against the architect's recommendation). Mitigations kept; out-of-band handling for administrators' own MFA [DECIDED by lead, owner may override, DEC-24]. | Owner | 9.3, 5, 17 |
| DEC-7 (was Q19) | 22/12/2026 | `authenticated` is an allowed explicit `x-permission` value next to `public`; `lintspec` treats it as explicit. | Lead engineer; owner may override | 5, 6 |
| DEC-8 (was Q20) | 22/12/2026 | List responses use keyset cursor `{items, nextCursor}` per plan 9.1 (native app). `{items, page, total}` text in MASTER-PLAN and the database standard is superseded for new lists; conflict flagged to the owner. | Lead engineer; owner may override | 5, 17 |
| DEC-9 (was Q3, second numbering) | 22/12/2026 | [DECIDED by owner 22/12/2026] Lockout: 5 consecutive failures lock the account; automatic unlock after 15 minutes; an administrator can unlock sooner. Repeated lockouts within a day may lengthen the wait. Escalation schedule [DECIDED by lead, owner may override, DEC-25]: 15 min, 1 h, 24 h, reset after 24 h without failures; all lockouts audited and the user notified. | Owner (schedule: architect proposal) | R3, P7, 4.1 (`lockout_level`), 9.4, 15, 16, 17 |
| DEC-10 (was Q5, second numbering) | 22/12/2026 | [DECIDED by owner 22/12/2026] Native app session: absolute limit 30 days (sliding refresh window 30 days), fresh MFA required for sensitive actions. The owner chose the most convenient option over the recommended 12 hours. Web sessions stay 30 min idle and 12 h absolute. The spec therefore REQUIRES remote revoke by user and administrator, device and session list, device-bound refresh tokens if feasible, sliding window, a defined list of sensitive actions (PROPOSED list in 9.7) and an admin kill-all-sessions action. Risk recorded in 17. | Owner (control list: architect proposal) | R2, P5, P8, 4.1, 5, 6.1, 9.6, 9.7, 15, 16, 17 |
| DEC-11 (was Q4, second numbering) | 22/12/2026 | [DECIDED by owner 22/12/2026] Password policy: no password history and no forced expiry; 12+ characters, breached check, MFA only; change on suspected compromise. | Owner | P6, 17 |
| DEC-12 (was Q6, second numbering) | 22/12/2026 | [DECIDED by owner 22/12/2026] Refresh token rotation has no grace window: reuse of a rotated token revokes the whole token family. | Owner | P8, 3.5, 9.6, 15, 16 |
| DEC-13 (was Q8, second numbering) | 22/12/2026 | [DECIDED by owner 22/12/2026] First administrator bootstrap: a one-time link printed ONCE to the deploy console by the operator's bootstrap command; single use, 24 h expiry, stored hashed, never logged beyond the console; the command refuses to run if an administrator exists; audited; not emailed. | Owner | 8 (bootstrap), 15, 16, 17 |
| DEC-14 (was Q7, second numbering) | 22/12/2026 | [DECIDED by owner 22/12/2026] MFA reset identity check: no fixed procedure; the administrator's judgement with a mandatory reason logged. Residual impersonation risk recorded. The two optional controls (reason required with a minimum length, alert to the other administrators when an administrator or manager is reset) are ADOPTED [DECIDED by lead, owner may override, DEC-27]. | Owner (optional controls adopted by lead) | 9.3, 15, 17 |
| DEC-30 | 22/12/2026 | [DECIDED by owner 22/12/2026] The `manager` role's initial permission set is CONFIRMED as proposed in 6.3 (read-only oversight now; approval permissions added by each module spec). | Owner | 6.3 |
| DEC-31 | 22/12/2026 | [DECIDED by owner 22/12/2026] Customer company deactivation: ALL its users are deactivated immediately (sessions and refresh tokens revoked at once, cannot sign in); data kept per retention; reactivating the company does NOT auto-reactivate users, an administrator does it deliberately; re-linking a user to another company is not allowed (create a new user). | Owner | 8.1, 10 |
| DEC-32 | 23/12/2026 | [DECIDED by owner 23/12/2026] After signing in with a recovery code, the person may register a new phone at once (`POST /v1/me/mfa/rotate/*`, which the recovery sign-in's fresh MFA already allows). The registration is audited, the person gets an email, and their other sessions end. This path is tied to the recovery-code sign-in itself; an older enrolment token never replaces an active factor (first-time enrolment refuses when a factor exists). | Owner | 9.2, 9.7 |
| DEC-33 | 23/12/2026 | [DECIDED by owner 23/12/2026] Email change (confirms the "Email change confirmation 23/12/2026" row): the new address is confirmed by a link, all sessions and refresh tokens of the user end when the change takes effect, unused password reset links die at the same moment, and every invalid link (unknown, used, expired, superseded, inactive user, address taken meanwhile) gets the same answer. | Owner | 5, 9.7 |
| DEC-34 | 23/12/2026 | [PROPOSED, owner confirms or changes] Built values the spec left open: (1) MFA rotation returns fresh recovery codes and the old ones die; (2) an administrator unlock keeps `lockout_level`; (3) the typed kill-all phrase is `END ALL SESSIONS`; (4) refresh is limited to 10 per minute per token family and 60 per minute per IP; (5) a sign-in counts as a new device or IP when it matches none of the user's last 25 sessions, and the first sign-in is never new; (6) the old address of an email change gets its notice when the link is sent to the new address (before the change takes effect); (7) break-glass of DEC-24 has two explicit modes: recovery (creates a new invited administrator, only while no active or locked administrator exists) and `mfa_reset` (owner decision 23/12/2026: resets only the second factor of the sole active administrator, refused when another active administrator exists, see 9.3); (8) the online breached-password check is on by default (`HTM_IDENTITY_BREACH_CHECK`), 1.5 s timeout, fails open and is counted. | Lead engineer | 9.2, 9.4, 9.7 |
| DEC-15 | 22/12/2026 | [DECIDED by owner 22/12/2026] IP and user agent on sessions and login audit: KEEP 12 MONTHS (longer than the recommended 90 days), then anonymise the IP and user-agent fields; the audit entry stays. The purpose (security investigation) must be stated in the privacy notice. PDPA inventory D05 retention row updated. Retention of a deactivated user's data before anonymisation remains [PROPOSED: anonymise 12 months after deactivation unless a legal hold] for owner confirmation. | Owner | 4.1, 13, inventory D05 |
| DEC-16 | 22/12/2026 | [DECIDED by owner 22/12/2026] Scale: up to 200 staff and up to 5,000 customer users; concurrent sessions at peak a few hundred. Customer users enlarge the public sign-in surface: per-IP and per-account throttling, credential-stuffing protection, and Cloudflare Turnstile on sign-in after repeated failures [PROPOSED] (9.4; a new third-party processor, so an ADR and an inventory entry are needed before build). Test and sizing numbers (12) are [PROPOSED]. | Owner (numbers: architect proposal) | 9.4, 12, 16 |
| DEC-17 | 22/12/2026 | [DECIDED by owner 22/12/2026] Administrators cannot search users by name; they find users by exact email (blind index), role, customer and status only. No name search mechanism. | Owner | 4.1, 5 |
| DEC-18 | 22/12/2026 | [DECIDED by owner 22/12/2026] Email change is ADMINISTRATOR ONLY, no self-service; the new address is verified before it takes effect; the old address is notified; audited; all sessions of that user revoked [PROPOSED]; customer users likewise via a staff administrator. | Owner (session revocation: architect proposal) | 5, 9.7 |
| DEC-19 | 22/12/2026 | [DECIDED by owner 22/12/2026] Security email channel: the primary and fallback email providers from P3 (client-configured); if both are down an administrator can regenerate an invite or reset link and hand it over securely (audited); NO SMS fallback. | Owner | 1, 5, 10 |
| DEC-20 | 22/12/2026 | [DECIDED by owner 22/12/2026] Role assignment by an administrator alone, audited, with notification to the other administrators when someone is granted administrator or manager; no four-eyes (consistent with the MFA reset choice). | Owner | 5, 10 |
| DEC-21 | 22/12/2026 | [DECIDED by owner 22/12/2026] Sessions: UNLIMITED concurrent sessions per user, a sessions list the user can end, and a security email on a new-device or new-IP sign-in (web and native). | Owner | 5, 9.7 |
| DEC-22 | 22/12/2026 | [DECIDED by lead, owner may override] UI polling does not count as activity for the idle timeout: only user-initiated requests refresh idle time, via a request header flag the web client sets (`X-HTM-Medico-User-Activity: 1`); requests without it do not extend the idle TTL. | Lead engineer | 9.5 |
| DEC-23 | 22/12/2026 | [DECIDED by lead, owner may override] Breached-password check FAILS OPEN with the local common-password denylist as fallback and a degraded-state log and metric; vendor HIBP Pwned Passwords range API (k-anonymity, padding on). | Lead engineer | 9.1, 15, 17 |
| DEC-24 | 22/12/2026 | [DECIDED by lead, owner may override] Administrators' own MFA recovery is out-of-band: the operator uses the bootstrap command in `mfa_reset` mode (owner decision 23/12/2026) with a break-glass audit entry `identity.breakglass.mfa_reset`, and the other administrators are alerted. | Owner | 8, 9.3 |
| DEC-25 | 22/12/2026 | [DECIDED by lead, owner may override] Lockout escalation schedule as proposed: 15 min, 1 h, 24 h, reset after 24 h without failures; administrator unlock does not reset the level. | Lead engineer | P7, 9.4 |
| DEC-26 | 22/12/2026 | [DECIDED by lead, owner may override] The sensitive-actions list (9.7 item 6), the 10-minute step-up window and the new `session.kill_all` permission as proposed; device-bound refresh tokens "if feasible" (not blocking). | Lead engineer | P5, 6.1, 9.7 |
| DEC-27 | 22/12/2026 | [DECIDED by lead, owner may override] The two optional MFA-reset controls ARE adopted: minimum reason length, and alert to the other administrators when an administrator or manager is reset. | Lead engineer | 9.3, 10, 15 |
| DEC-28 | 22/12/2026 | [DECIDED by lead, owner may override] SSO and WebAuthn out of scope for release 1, revisit later; the factor table shape stays extensible (ADR 0005). | Lead engineer | 1 |
| DEC-29 | 22/12/2026 | [DECIDED by lead, owner may override] Record scopes are only `all`, `assigned`, `own`, `customer` for now; more scopes come with the module that needs them. | Lead engineer | 8 |

| Contract alignment 22/12/2026 | 22/12/2026 | [DECIDED by lead, owner may override] Decisions made while writing the OpenAPI contract; the Approved status of this spec is unchanged. (1) Admins find a user by exact email through `POST /v1/users/lookup` (`user.read`, email in the body, never in a URL, rate limited, audited view), realising DEC-17; the `email` query filter on `GET /v1/users` is removed. (2) `identity.privilege_escalation` returns HTTP 403 everywhere. (3) Responses carrying secrets, tokens or recovery codes send `Cache-Control: no-store`. (4) Auth error codes `auth.unauthenticated` and `auth.rate_limited` for `/v1/auth/*`. (5) `/v1/auth/logout` is idempotent and returns 204 even for an already-ended session. (6) Native login accepts optional `deviceId`; refresh accepts optional `deviceId`, `devicePublicKey`, `signature`, binding enforced by the server when the family has a device key (9.7 item 4). (7) `x-step-up: true` with `x-step-up-condition` on `PATCH /v1/users/{id}` (email change only). (8) Paths chosen for flows the spec described without routes: `/v1/auth/mfa/recovery`, `/v1/auth/mfa/enrol/{start,confirm}`, `/v1/auth/password/change-required`, `/v1/auth/token/{refresh,revoke}`, `/v1/auth/step-up`, `/v1/me/mfa/rotate/{start,confirm}`, `/v1/sessions/revoke-all`, `/v1/audit-events`, `/v1/permissions`, `/v1/roles/{id}/retire` (section 5). (9) `reactivate` requires `user.deactivate`; the 3.1 state table row that said `user.update` is corrected. (10) [PROPOSED, owner may confirm] MFA rotation confirm returns NEW recovery codes; old codes die with the old factor. (11) [PROPOSED] events added to section 10: `identity.email_change.requested.v1` and `identity.user.reactivated.v1`, id/code-only payloads. (12) PageInfo `nextCursor` is omitted on the last page (P1 convention); text saying null is corrected (R18, section 5, DEC-8). (13) The session cookie is `__Host-htm-medico-sid` (9.5); the API config default must change in P2-03. | Lead engineer; owner may override | 3.1, 5, 9.5, 9.7, 10, R18, DEC-8, DEC-17 |
| Email change confirmation 23/12/2026 | 23/12/2026 | [PROPOSED] Details DEC-18 leaves open; the Approved status of this spec is unchanged. (1) `POST /v1/auth/email-change/confirm` (public) takes the single-use token in the body, never in a URL, and returns 204 without a session. (2) Event `identity.email_change.completed.v1` (`user_id` only) is written when the new address takes effect. (3) All sessions and refresh tokens of the user are revoked when the change takes effect, not when it is requested. (4) Unused password reset links of the user stop working at the same moment. (5) An unknown, used, superseded or expired token, a deactivated or anonymised user, and an address taken meanwhile all give the same 410 `auth.token_invalid`. | Lead engineer; owner may override | 5, 9.7, 10, DEC-18 |

Numbering note: "was Qn" in DEC-1 to DEC-8 refers to the question numbers of the first list; "second numbering" in DEC-9 to DEC-14 refers to the list as it stood immediately before these decisions (Q3 lockout, Q4 password history, Q5 native session, Q6 refresh grace, Q7 MFA reset identity check, Q8 bootstrap). DEC-15 to DEC-31 were recorded on 22/12/2026 as the last open questions were answered; section 20 is now empty and no `[OPEN Qn]` tag remains.

## 19. Dependencies and sequence
P2-02 builds crypto, users, roles, MFA and recovery; P2-03 sessions, tokens, reset and invite; P2-04 audit writer, `/v1/me`, admin endpoints, middleware, flags; P2-05 UI; P2-06 tests. Contract changes (`contracts/openapi`, `contracts/events`) come first and need two approvers (auth). KMS keys and Secrets Manager entries for each environment are provisioned by the existing Terraform modules (`kms`, `secrets`); this spec requires the aliases in section 7. Customer portal modules depend on this spec's `customer` user type and `ScopeCustomer` primitive and on the customer module's interface (existence check of `customer_id`, `customer.deactivated` event).

## 20. Open questions for the owner
None remain. All business questions are answered or decided (section 18, DEC-1 to DEC-31). The earlier numbered questions Q1 to Q17 were all resolved on 22/12/2026 and removed; no `[OPEN Qn]` tag remains in the text. What is left is the owner's approval of the spec as a whole (section 21). Values still tagged [PROPOSED] (the 12-month retention of a deactivated user's data before anonymisation, the sizing numbers, the Turnstile and credential-stuffing thresholds, session revocation on email change) are architect values that the owner approves or changes together with the spec; they are not open business questions.

## 21. Approval
Status: Approved
Approved by: project owner, 22/12/2026, accepting: customer-portal scope increase, single-administrator MFA reset with no fixed identity check, 30-day native sessions
Date: (pending)

By approving, the owner consciously accepts these three scope and risk items (details in sections 1 and 17):
1. **Customer portal accounts expand the MASTER-PLAN scope** (DEC-1): customer users sign in; effort, schedule, test load, the negative-authorisation suite and the DPO review grow; the owner updates MASTER-PLAN and PROGRESS.
2. **Single-administrator MFA reset with no fixed identity check** (DEC-6, DEC-14): one administrator can reset any account's MFA alone on their own judgement; a compromised or deceived administrator can take over an account; the controls only make abuse visible after the fact.
3. **30-day native sessions** (DEC-10): a lost or stolen phone stays usable for up to 30 days unless revoked; the controls are in 9.7.
