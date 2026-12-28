# 0003 Data stores
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Different workloads have different shapes.
## Decision
MySQL 8 system of record; Redis sessions/cache/locks/rate limit; Redpanda jobs and telemetry; ClickHouse raw telemetry; Qdrant AI knowledge; Meilisearch derived search index; S3 files.
## Consequences
Seven stateful systems for ops; MySQL holds business data only.
## Alternatives considered
Everything in MySQL (rejected for telemetry).
