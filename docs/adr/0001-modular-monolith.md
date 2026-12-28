# 0001 Modular monolith
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
High-traffic business system, small team, one deployable unit is cheaper to run.
## Decision
One Go API and worker binary set, modules with enforced boundaries; one React SPA.
## Consequences
Simple deploys; boundaries must be enforced by depguard, not goodwill.
## Alternatives considered
Microservices (rejected: operating cost); BFF (rejected).
