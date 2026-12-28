# Security and PDPA
- Encryption: TLS 1.2+ (1.3 preferred) on every hop; at rest EBS, RDS-like volumes, S3 (SSE-KMS), backups encrypted; envelope field encryption (AES-256-GCM, KMS-wrapped data keys) for personal data; blind index (HMAC) for equality search. Keys per environment; rotation yearly or on incident.
- A hash of a value that somebody could guess (email, phone, password, a whole request, the content of a file with personal data) is always keyed with a server secret (HMAC), and no hash of such a file goes into the audit log, which outlives an erasure. Plain SHA-256 only for random tokens and for values stored in clear beside it. Exceptions that remain:
  - `files.sha256`: the bucket and the scan compare the uploaded bytes with it. It is cleared when a file is rejected, expired or deleted; a released (`clean`) file still keeps it (task FILES-HASH).
  - `idempotency_keys.key_hash`: the key is made by the client and should be random (UUID). Rows live 24 hours. Clients must not build the key from personal data.
- Passwords Argon2id; MFA TOTP for everyone; recovery codes hashed; lockout after 5 failures with backoff.
- Personal data map in `docs/specs/pdpa-data-inventory.md`. Purpose, retention, access roles per field. Sensitive reads are audited. Erasure anonymises, ledgers keep amounts.
- NRIC/FIN: only after a DPO decision recorded in the spec; separate table and KMS key; masked display; audited reveal; never in logs, URLs, exports, emails, search, partner payloads, or AI prompts.
- Logs, traces and metrics carry no PII or secrets; redaction middleware plus tests.
- Breach: contain, assess, notify PDPC within 3 calendar days of assessing it as notifiable, notify affected individuals when required; runbook `docs/runbooks/breach-response.md`.
