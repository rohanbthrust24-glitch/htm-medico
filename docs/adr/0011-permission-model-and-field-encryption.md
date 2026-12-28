# 0011 Permission model and field encryption design
Status: Proposed · Date: 21/12/2026 · Decider: project owner
## Context
ADR 0005 fixes sessions and MFA. ADR 0008 fixes the principle of envelope field encryption with blind indexes. P2 needs the concrete shapes: how permissions are modelled and checked, how native tokens are stored, and how keys are layered and rotated. Details are in `docs/specs/identity.md`.
## Decision
Permissions:
- Permissions are a catalogue in Go (`resource.action`, for example `customer.read`). The `permissions` table mirrors it at startup for foreign keys and the admin UI; code is the source of truth.
- Roles are database rows granting permissions, each with a scope (`all`, `assigned`, `own`, and `customer` for customer-type users). [DECIDED by owner 22/12/2026] Every user holds exactly one role (`users.role_id`); there is no union of roles. A user who needs a mix gets a purpose-made role. Role changes are audited. Roles carry an audience (`staff` or `customer`) and a user may only hold a role of its own audience.
- [DECIDED by owner 22/12/2026] Users have a type, `staff` or `customer`. A customer user has exactly one `customer_id` (customer company); staff have none. The `customer` scope makes the policy return a filter on that customer id, which stores apply in SQL. Customer portal endpoints and screens are separate module specs; identity provides only the account type and scoping primitive.
- `x-permission` also accepts `authenticated` (any signed-in user, for example `GET /me`) next to `public`; the linter treats both as explicit. [DECIDED by lead, owner may override]
- All checks go through `authz.Can(ctx, perm, resource)` returning a decision with a typed filter that stores apply in SQL. No checks by role name. Every OpenAPI operation declares `x-permission`; CI verifies the value exists in the catalogue.
- Role or permission changes bump `users.authz_version`; the middleware compares it to the cached set so changes apply on the next request.

Tokens:
- Native access tokens are opaque (not JWT), 15 minutes, stored hashed in Redis for instant revocation. Refresh tokens are opaque, hashed in MySQL, rotated on every use in families; reuse of a rotated token revokes the family.

Field encryption:
- AES-256-GCM, ciphertext prefixed with version and key version, AAD bound to table, column and row id.
- One KMS customer-managed key per environment per purpose (`pii`, `identity-hmac`, later a separate one for NRIC/FIN). Data keys obtained with `GenerateDataKey`, held in process memory only, cached per key version for one hour; no KMS call on the request path.
- Blind index is HMAC-SHA256 of the normalised value with a separate key; equality lookup only.
- Rotation yearly or on incident: writes use the new version immediately, a throttled background job re-encrypts, blind index lookups try the current and previous versions until finished. The service refuses to start if KMS or keys are unavailable.
## Consequences
- No JWT means every authenticated native request needs a Redis lookup (budgeted at 5 ms).
- Encrypted fields cannot be sorted or searched by name; only exact match on blind-indexed fields.
- Rotation needs a job and version columns on every encrypted table; each module spec must declare its encrypted columns and use the shared library.
- Scope vocabulary is small and fixed; new scopes need a spec change.
- One role per user keeps the effective-permission query and the audit trail simple but means more purpose-made roles; the Settings screen must make cloning a role easy.
- Customer users widen the attack surface of the same API; every customer-reachable endpoint needs row scoping and negative authorisation tests (see identity spec section 8.1). A separate permission audience is under consideration to keep staff-only permissions unreachable by construction.
- Breached-password screening uses an overseas k-anonymity range API (5-character SHA-1 prefix only); it is a processor to list in the PDPA inventory and agreement. Policy is fail open to a local common-password denylist with a logged degraded state [PROPOSED].
## Alternatives considered
- JWT access tokens: no per-request Redis hit, but revocation is delayed and key distribution is needed.
- Per-row data keys via KMS: stronger isolation, but a KMS call per row is too slow and costly.
- Role-name checks or attribute-based policy engine: simpler or more flexible, but the first is brittle and the second is speculative for one company.
- Database-level TDE only: rejected by ADR 0008.
