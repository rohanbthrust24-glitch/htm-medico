# 0005 Authentication and sessions
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Web needs cookies; future native app needs tokens; MFA required for all.
## Decision
Own accounts, Argon2id, TOTP MFA with recovery codes; HttpOnly SameSite cookie sessions in Redis; access+refresh tokens for native clients; 30 min idle, 12 h max.
## Consequences
Recovery and admin reset flows are part of P2.
## Alternatives considered
SSO (not chosen now).
