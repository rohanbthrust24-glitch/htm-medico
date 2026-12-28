# 0002 Contract-first API
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Go and TypeScript must never disagree on types.
## Decision
OpenAPI 3.1 is the source; oapi-codegen and openapi-typescript generate code; CI diffs generated output.
## Consequences
No hand-written API types.
## Alternatives considered
Code-first (rejected: drift).
