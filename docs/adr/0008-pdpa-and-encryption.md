# 0008 PDPA and encryption
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Singapore PDPA; personal data incl. possible NRIC/FIN.
## Decision
TLS everywhere; field-level envelope encryption with KMS for personal data; blind indexes; Argon2id; audit of sensitive reads; erasure by anonymisation; NRIC/FIN gated by DPO decision recorded in spec.
## Consequences
More complexity in queries and search (encrypted fields not searchable).
## Alternatives considered
Disk encryption only (insufficient).
