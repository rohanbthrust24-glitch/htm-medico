# HTM Medico

Platform for AED (defibrillator) fleets: customers and sites, AED register, inventory and procurement,
service visits and SLA, helpdesk, contracts and billing, partner APIs, telemetry and AI intake channels.
Go API + React SPA on MySQL 8, Redis, Redpanda, ClickHouse, Qdrant, Meilisearch. Singapore only (PDPA, SGD, UTC stored).

**Start here:** `docs/plan/PROGRESS.md` (where we are, how to resume) then `docs/plan/MASTER-PLAN.md` §0 (milestones, phases, tasks).
Take the first `TODO` task of your lane whose dependencies are done. Claim it by pushing your own task branch with its row set to `IN PROGRESS`; never push to `main`. Everybody works from and merges into `integration`; an AI agent reviews it before anything goes to `main`, `dev`, `uat` or `prod` (skill `promote`).

**Another developer joining?** Read `docs/plan/HANDOVER.md`, then `docs/DEVELOPER-GUIDE.md` (how to claim tasks, the process, copy-paste prompts).

## Repo map
```
contracts/openapi/   OpenAPI 3.1 = the API contract (source of truth)
contracts/events/    JSON Schema per queue event (versioned)
apps/api/            Go: cmd/api, cmd/worker, internal/<module>, migrations/, queries/
apps/web/            React + TypeScript SPA (features/<module>)
infra/               docker-compose, terraform, packer, buildspecs
docs/                plan/, adr/, specs/, runbooks/, standards/, requirements/
reference/           read-only HTML prototype (evidence only, never edit)
.claude/             rules, skills, agents, hooks, settings
```

## Principles
1. Contract-first: edit OpenAPI/event schema, then `make gen gen-ts`. Never hand-write API types.
2. Real backend always. No hand-written mock backend.
3. Modular monolith. A module owns its tables; other modules use its Go interface only.
4. Backend is authoritative: validation, authz, numbering, SLA, stock, totals. UI only mirrors.
5. Thin vertical slice first. Boring technology. No speculative abstractions.
6. Secure by default: every route declares its permission; no declaration = startup and CI fail.

## Commands (all through `make`)
`make up` start local stack · `make gen gen-ts` codegen (Go and SQL, TypeScript) · `make migrate` · `make test` · `make lint` ·
`make verify` full gates · `make verify-fast` vet and test the whole API · `make doctor` check that the tools, the Claude CLI and the hooks exist.

## No guessing, no assumptions (applies to all work, first of all rules)
- Work only from what is written: the approved spec, the contract, the code, `docs/` and `reference/`. Read the source before you write code, and name it (file and section) when you state a rule.
- Something is missing, unclear or contradictory: stop that part and ask. Never fill the gap with a likely value, field, status, limit, text or workflow. A value marked `[PROPOSED]` or `OPEN` is not a decision.
- Check that a function, route, table, column, permission, component or package exists before you use it. Look up library behaviour in its documentation for the pinned version, not from memory.
- Find the real cause of a bug, with evidence, before you change code. No trial-and-error fixes.
- Report only what you ran and saw. Say "not verified" for everything else; never "should work".

## Idempotency-Key (one request sent twice must do its work once)
- The contract decides where it applies: every operation in `contracts/openapi/api.yaml` that lists the `IdempotencyKey` parameter needs the header (8 to 128 characters, kept 24 h). Do not add it to or leave it out of a route on your own; a missing one is a contract change.
- Backend: use `internal/platform/idempotency`, never your own table or check. Call `CompleteTx` inside the business transaction and roll back on any error from it. Never store a 5xx: `Release` the key. Check the permission again before a replay.
- Same key with a different request: the code the contract names for the operation, 409 `idempotency_key_reuse` in the module conflicts (`identity` answers 422 `idempotency.key_reused`). First request still running: 409 `idempotency.in_progress`.
- Web: one key per user action. A retry of the same body after a network error or 5xx keeps the key; a changed body or a definite answer gets a new one. Use the existing hook (`use-idempotency-key.ts`), do not write another.
- The key is a random UUID, never made from personal data. Never log the key or the request body.
- Tests per route: replay returns the first answer, same key with another body, two requests at the same time.

## Speed (the product must feel instant)
Speed never costs correctness, security, the audit log or a test. Measure before and after; no "faster" claim without both numbers.
- Budgets are those of the module spec (p95, server time). R1-01 sets the ceiling for lists: under 300 ms; the module specs aim at 200 ms. No budget in the spec: ask, do not invent one.
- Database: every list has `LIMIT`, keyset pagination and an index that fits, shown with `EXPLAIN` on realistic data. No query in a loop (N+1), no `SELECT *`, no filtering or sorting in Go that SQL can do. A query over 200 ms (slow query log) is a defect.
- API: short transactions without network calls inside. Slow work (email, exports, scans, imports) goes to the worker through the outbox. Lists, reports and exports read from the replica, except the audit log and reads that must see a fresh write.
- Cache only slow-changing data, with an expiry and a clear owner. Never cache permissions past `authz_version`, and never personal data.
- Web: load each page's code only when it is opened (`lazy` routes). Requests that do not depend on each other run in parallel. Filter, sort and page on the server. Wait for a pause in typing before a search request. Show the loading state at once, without layout jumps.
- No heavy package for a small need: check its size first. Images have a fixed size and load lazily below the fold.
- Optimise what was measured to be slow, not what might be.

## Hard rules
- **Spec gate:** from P4 on, no module code without `docs/specs/<module>.md` approved by the project owner.
  If a business rule is unclear, stop and ask. Do not invent statuses, fields or workflows.
- **UI/UX source of truth (owner rule 22/12/2026):** `reference/aed-database-144.html` is the source of truth for the complete UI and UX: layout, fonts, colours, navigation, screen structure, flows and interactions (navy sidebar shell, header, KPI cards, tabs, filters, dense tables, buttons).
  It is the baseline we improve on. Propose an improvement to the owner and record the approval in the module spec before building it; accessibility and security fixes need no approval. Business rules still come from the approved spec, and its sample data is never copied.
  Visual values come only from the design tokens in `apps/web/src/styles` (contract: `docs/standards/ui-design.md`). No ad-hoc colours, fonts or layouts.
  A UI task is not done until its screenshot is compared with the reference. A screen that deviates fails review.
- **Never change any file in `docs/`, for any reason:** no edits, new files, renames or deletions. This wins over every other line here that says to update docs or `PROGRESS.md`; report the needed update in your answer instead.
- Never edit generated code (`**/gen/**`), applied migrations, `reference/`, or `.env*`.
- **AI in the product is built by the project owner only (owner rule 24/12/2026):** phase P8.5, `apps/api/internal/agent/**`, voice AI, WhatsApp agent, AI web chat, prompts, guardrails, knowledge base. Unless the owner is the one asking, do not plan, build or change it; stop and say so.
- No secrets, tokens or real customer data in code, tests, fixtures, logs or commits. Fixtures use fictional values.
- PDPA: personal data lives in encrypted, separable columns/tables; never in logs, URLs, caches keys, search index, or AI prompts
  unredacted. NRIC/FIN fields only after the DPO gate in the plan (§8.6).
- **Latest versions (owner rule 22/12/2026):** use the latest stable release of everything (Go toolchain, Go and npm dependencies, Docker images, tools, GitHub-style actions, Terraform providers). Pin the exact version in the lockfile, Dockerfile or Makefile (never `:latest` or floating ranges) so builds stay reproducible. Check the current release before adding or touching a dependency; no pre-release or end-of-life versions. Upgrades are their own small commit with `make verify` green; `govulncheck` and `pnpm audit` must stay clean.
- No new dependency without a one-line justification in the PR and an ADR if it adds a capability.
- Money is DECIMAL (never float); times are UTC `DATETIME(3)`; ids are UUIDv7 `BINARY(16)` generated in Go.
- Naming: every artefact and AWS resource carries `htm-medico-`; see plan §8.9.
- Destructive commands (`rm -rf`, `git clean`, `reset --hard`, force push, DB drops) need explicit owner approval.

## Workflow per task
spec approved -> contract change -> backend -> frontend -> tests -> `make verify` -> AI review (no blockers)
-> update docs and `docs/plan/PROGRESS.md` -> commit. Small commits, Conventional Commits, short branches from `integration`.
Two agents never write the same files at once; one agent edits `contracts/**` first.

## Every developer, every task (team of 4 to 5; lanes in `docs/plan/WORK-LANES.md`, process in `docs/DEVELOPER-GUIDE.md`)
- Start: `git fetch`, read `docs/plan/PROGRESS.md`, claim ONE task from your lane: create `feat/<task-id>-slug` from `origin/integration`, mark the row `IN PROGRESS (name, date)`, push that branch first. Push your own task branch, never `main`. Never take a claimed task.
- Order: spec approved (from P4) -> contract -> database -> backend -> frontend -> tests. Only lane A edits `contracts/**`; ask lane A for contract changes.
- Never guess a business rule; record the question under "Owner actions" in PROGRESS.md and take the next task.
- Every route declares a permission; backend is authoritative; negative authorisation tests are required; no personal data in logs, URLs, fixtures or prompts.
- `make verify` must exit 0 and you report real output ("not verified" for anything not run). AI review on the staged tree must reach `VERDICT: PASS` (INCOMPLETE is not a pass); stamp, then commit. Editing after review means review again.
- One task = one branch `feat/<task-id>-slug` (Conventional Commit, task id in the title); update PROGRESS.md in it. Finished: `git merge origin/integration`, `make verify`, `git push origin HEAD:integration`; for auth, contracts, migrations and infra a pull request to `integration` with the OK of one other developer instead of the push. From `integration` to a major branch: AI review of everything new, then a pull request with one approver who is not the author; two for auth, contracts, migrations, infra.
- Shared files: one `Register<Module>` per lane in `internal/routes`, reserved migration number ranges per module (`docs/plan/WORK-LANES.md`), remove your lines from `contracttest/pending_operations.txt` when your routes land.
- Stop: write done / next / blockers in PROGRESS.md and push the branch.

## Where the detail lives
Rules (path-scoped, loaded automatically): `.claude/rules/`. Procedures: `.claude/skills/`. Roles and file ownership:
`.claude/agents/`. Standards with examples: `docs/standards/`. Decisions: `docs/adr/`. Runbooks: `docs/runbooks/`.
Nested guidance: `apps/api/CLAUDE.md`, `apps/web/CLAUDE.md`.
