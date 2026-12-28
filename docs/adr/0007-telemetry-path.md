# 0007 Telemetry path
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
10k-100k devices every few seconds (up to ~20k msg/s), 90 days raw, forever aggregates.
## Decision
Ingest endpoint -> Redpanda -> workers -> ClickHouse (raw 90 d), Redis latest state, MySQL device_state on change, S3 Parquet archive; live map via SSE; OneMap base map via MapLibre.
## Consequences
Self-managed ClickHouse and Redpanda need a trained operator.
## Alternatives considered
Telemetry in MySQL (rejected).
