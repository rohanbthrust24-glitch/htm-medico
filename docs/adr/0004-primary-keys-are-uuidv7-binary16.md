# 0004 Primary keys are UUIDv7 BINARY(16)
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Need one id for API, events, partners and ClickHouse, time-ordered to avoid index page splits.
## Decision
Generated in Go, stored BINARY(16), text form in API. Human numbers (AED-, invoice) are separate columns.
## Consequences
16-byte secondary index keys; creation time visible in id; created_at stays the business timestamp.
## Alternatives considered
ULID (equivalent, non-standard); UUIDv4 (rejected: random inserts); BIGINT (no public id).
