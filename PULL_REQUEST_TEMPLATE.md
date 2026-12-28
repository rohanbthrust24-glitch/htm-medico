To a major branch: use everything. A risky task to `integration`: leave out the two lines marked (major).
Reviewed commit <hash>   Tasks: <P?-??, ...>   Specs: <docs/specs/...>
## What and why
## Checklist (all required)
- [ ] Spec approved (P4+) and followed; no invented rules
- [ ] `make verify` green (paste summary)
- [ ] `make test-integration`, `make test-contract`, `make e2e` and `make scan` green (paste summary) (major)
- [ ] AI review of everything new, verdict PASS (paste line; skill `promote`)
- [ ] Changes to sign-in, contracts, migrations and infrastructure listed; two approvers for them (major)
- [ ] Every new route declares permission; negative authz tests added
- [ ] No PII/secrets in logs, URLs, fixtures; encrypted fields used for personal data
- [ ] Migration safe for rolling deploy; EXPLAIN attached for new list queries
- [ ] Docs, ADR and `docs/plan/PROGRESS.md` updated
