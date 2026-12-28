# Definition of done (every task)
1. Spec (P4+) approved and followed; no invented business rules.
2. Code, tests (unit, integration, negative authorisation, concurrency where relevant), docs.
3. `make verify` green; real output pasted in the PR.
4. AI review `VERDICT: PASS`; humans: into `integration` only for sensitive areas (1 other developer); before a major branch 1 approver, 2 for sensitive areas.
5. No secrets or PII in code, logs, fixtures; encrypted fields for personal data.
5a. UI work: same layout, fonts and colours as `reference/aed-database-144.html` through the design tokens only; screenshot compared with the reference and attached to the PR; axe clean.
6. Migration safe for rolling deploy; EXPLAIN for list queries; p95 budget met.
7. `docs/plan/PROGRESS.md` and affected ADR/spec/runbook updated; task proof point demonstrated.
