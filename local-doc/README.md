# local-doc (private, git-ignored)

Machine-local investigation, planning and progress notes. Not committed (`local-doc/` is in `.gitignore`); never force-add.
Permanent specs, contracts and the shared tracker stay where they are: `docs/specs/`, `contracts/`, `docs/plan/PROGRESS.md`.
The committed project summary is `../PROJECT_CONTEXT.md`.

| Folder | What | Files |
| --- | --- | --- |
| `01-discovery/` | What exists: repository audit, routes, tables, the old `dev` frontend | `discovery-log.md`, `route-inventory.md` (generated, commit `03b106d`), `schema-inventory.md` (generated, commit `03b106d`), `dev-frontend-implementation-audit.md` |
| `02-planning/` | Order of work and why | `module-priority-and-sequence.md` (current decision, 28/12/2026), `module-dependency-and-implementation-roadmap.md`, `developer-allocation-and-stock-code-readiness-audit.md` (earlier audits, kept as history) |
| `03-modules/<module>/` | Per module: plan, notes, rules, verification | `stock-code/`, `aed-register/`, `cabinets/`, `spare-parts/` |
| `04-decisions-and-blockers/` | What needs the owner, what was decided technically, what blocks | `owner-decisions.md`, `technical-decisions.md`, `unresolved-blockers.md` |
| `06-technical-guides/` | How-to guides (added separately, not by the 28/12 implementation session) | `go-backend-architecture-guide.md` |
| `05-progress/` | Central progress | `implementation-progress.md` (start here), `testing-status.md`, `remaining-work.md` |

Rules: update `05-progress/implementation-progress.md` as work moves, not only at the end. Do not duplicate: link to the
spec or the earlier audit instead of copying it. The generated inventories in `01-discovery/` describe `03b106d` and are
not updated for later migrations or routes (regenerate them with the commands in `discovery-log.md`).
