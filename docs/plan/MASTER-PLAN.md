# HTM Medico AED Management System: foundation architecture (from scratch)

## Context
The current `apps/web` was built by a junior developer with no overall architecture: a mock API and hand-wired
modules, with no backend. We are discarding it and designing the base again. The stack is fixed: Go (API),
React + TypeScript (SPA), MySQL 8, Redis. The functional input is the prototype digest
(`docs/requirements/EXISTING-SYSTEM-ANALYSIS.md`): 23 modules (assets, customers/sites, contracts/leasing,
service visits, helpdesk/SLA, inventory, quotations/invoices) with append-only ledgers and server-side numbering.
Nothing is built until the user says "start". This file is the proposal to discuss.

## 0. DELIVERY PLAN (authoritative: milestones, phases, tasks). Sections 1 onward are reference detail.

### 0.1 Corrections: these override older text in sections 1 to 10
| Older text | Now |
| --- | --- |
| Project "AED Management System" | **HTM Medico**, slug `htm-medico`; every name carries the `htm-medico-` prefix (§8.9) |
| GitHub Actions (§2, §8) | **CodeCommit + CodeBuild/CodePipeline/CodeDeploy**; trunk-based; tag to UAT, approved tag to prod |
| SQS, ElasticMQ (§2, §3, §6) | **Redpanda** for business jobs and telemetry (retry topics and DLQ topic built by us); S3 stays; SeaweedFS only for local dev (ADR 0014) |
| Ant Design (§4) | **shadcn/ui + Tailwind**; staff UI English only, i18n-ready |
| ECS Fargate (§7) | **EC2 + Docker, ASG behind ALB behind Cloudflare**, baked AMIs, CodeDeploy rolling |
| Single `BIGINT` ids | **UUIDv7 `BINARY(16)`** everywhere |
| Hostnames `app.` `api.` `live.` | `htm-medico-app`, `-api`, `-partner`, `-ingest` `.genicsolutions.com.sg` (env suffix `-dev`, `-uat`); live stream is a path `/v1/live/stream`; no `live.` |
| MySQL FULLTEXT search | **Meilisearch** derived index (§10.7) |
| Open items in §7 (tenancy, mobile, time zone, hosting) | Settled: single company; web first, native app later; Singapore time; EC2 |
| GitHub in `git-workflow` rule | CodeCommit approval rules before a major branch: 1 reviewer, 2 for auth, agent gateway, migrations, contracts, infra; no self-approval. Before `integration`: `.claude/rules/git-workflow.md` |
Stateful systems to operate (7): MySQL (+Orchestrator, ProxySQL), Redis, Redpanda, ClickHouse, Qdrant, Meilisearch, monitoring (Prometheus, Grafana, Loki, Tempo).

### 0.2 Milestones
| Milestone | Contains | Target | Exit gate |
| --- | --- | --- | --- |
| **M0 Foundations** | P0, P1 | month 1 | Commit reaches Dev through Cloudflare, ALB, rolling deploy; hooks and CI gates block bad changes |
| **M1 Release 1 (go-live)** | P2, P3, P4a | month 3 | Login with MFA, roles, customers, sites, contacts live in Production; failover and restore drills passed |
| **M2 Registry and stock** | P4b, P5, P5.5 | month 5 to 7 | AED register, inventory ledger, procurement; no oversell under 200 concurrent consumers |
| **M3 Service and helpdesk** | P6 | month 8 to 9 | Visits, SLA clocks, helpdesk, email intake; concurrent status changes safe |
| **M4 Money** | P7, P7.5 | month 10 to 11 | Contracts, quotations, invoices, approvals, GST, PDFs; gapless invoice numbers; dashboards on replica |
| **M5 Integrations and AI** | P8, P8.5 | month 12 to 15 | Partner platform, omnichannel intake, AI agents with guardrails; red-team suite 100% on critical cases |
| **M6 Telemetry** | P9 | month 15 to 17 | 20k msgs/s for an hour; live map; ClickHouse node loss with no data loss |
| **M7 Hardening and launch** | P10 | month 18 | Pen test fixed, DR drill meets RPO 5 min and RTO 1 h, legal docs signed |
| **M8 SAP** | P11 | last | Decided at the end |
Dates are working targets for 3 to 5 people; re-baseline after each module spec. Release 1 is deliberately small.

### 0.3 Rules for every task
- **Task template:** ID, owner agent, inputs (spec/ADR), steps, deliverables, **done when**. A task is done only when its tests pass, `make verify` is green, AI review has no blockers, and docs are updated.
- **Spec gate:** from P4, no module code without a spec approved by the project owner (template includes permissions, states, concurrency risks, PDPA data, indexes and query list, negative authorisation tests).
- Owners: **ARC** architect, **BE** go-backend, **FE** web-frontend, **DB** db-designer, **TE** test-engineer, **OPS** ops-infra, **INT** integration-engineer, **REV** reviewer (read-only).
- Two agents never write the same files; contracts are edited first by one agent.
- **UI identity (owner rule, 22/12/2026):** every screen uses the same layout, fonts and colours as `reference/aed-database-144.html`, through the design tokens in `apps/web/src/styles` only (contract: `docs/standards/ui-design.md`). Screenshot compared with the reference is part of "done"; a deviating screen fails review.

### 0.4 PHASES AND TASKS

**P0 Governance and pipeline (M0)**
- P0-01 ARC: archive old repo content to branch `archive/prototype-frontend`; clean main; keep `reference/` read-only. Done: tree matches §2 layout.
- P0-02 ARC: write ADRs for every decision in this plan (one page each, including UUIDv7, Redpanda for jobs, EC2, Claude via Anthropic API, one AWS account risk).
- P0-03 ARC: root, `apps/api`, `apps/web` CLAUDE.md; `.claude/rules` (go, sql-migrations, openapi-contract, react-ts, partner-api, agent-security, testing, security, git-workflow). Done: root file under 150 lines.
- P0-04 ARC: agents (architect, go-backend, web-frontend, db-designer, integration-engineer, ops-infra, test-engineer, reviewer) and skills (new-module, add-endpoint, add-migration, add-query, add-consumer, add-partner-adapter, write-spec, write-adr, runbook, verify, review).
- P0-05 OPS: hooks: guard-paths (generated code, applied migrations, `.env*`, ownership), format, secret-commit block, Stop `make verify-fast`, SessionStart context; `make doctor` checks Claude login and hooks.
- P0-06 OPS: mandatory AI review (§8.4): pre-commit, commit-msg, pre-push records plus server-side CodeBuild review with service key in Secrets Manager.
- P0-07 OPS: Makefile (`up`, `gen`, `migrate`, `test`, `lint`, `verify`, `verify-fast`, `doctor`); Docker Compose with profiles (MySQL, Redis, Redpanda default; Meilisearch, Qdrant, ClickHouse optional).
- P0-08 OPS: Terraform foundations in the one AWS account: per-environment VPC, KMS keys, IAM roles and permission boundaries, CloudTrail to a separate bucket, tags `Project`, `Env`, budgets; naming package.
- P0-09 OPS: CodeCommit approval rule templates (1 reviewer, 2 for sensitive paths, no self-approval, no direct push to main, dev, uat and prod; pull requests to `integration` only for sensitive paths, with 1 reviewer); PR template and Definition of Done.
- P0-10 OPS: CodeBuild gates: golangci-lint (+depguard, gosec), ESLint boundaries, generated-code diff, migration lint, gitleaks, govulncheck, pnpm audit, Trivy, licence check, route-vs-spec check.
- P0-11 OPS: Cloudflare DNS and certs for `genicsolutions.com.sg` names, ALB with target groups (`api`, `partner-api`, `ingest`, `stream`), ASG, Packer AMI pipeline, CodeDeploy rolling, SSM Session Manager access and break-glass role. Done: dummy container deploys to Dev through the whole path.
- P0-12 ARC: legal draft of the HTM Medico processor agreement and PDPA data inventory and breach runbook (DPO = project owner; deputies left as placeholders); lawyer review before signing.
- P0-13 ARC: spec template and approval checklist; glossary from the digest.
Done when: a commit reaches Dev; a hook blocks an edit to a generated file; an AI review blocker stops a commit.

**P1 Platform skeleton (M0)**
- P1-01 BE: `platform/` config, slog, db pool with deadlock retry, redis, httpx middleware (request id, session, CSRF, authz declaration, problem+json), clock (Singapore), ids (UUIDv7), naming.
- P1-02 BE: OpenAPI pipeline: `contracts/openapi` per module, `oapi-codegen` server, generated TS client, MSW mocks, CI diff check; route without permission fails startup.
- P1-03 DB: goose migrations setup, sqlc config, database standards doc (keys, types, indexes, partitioning, EXPLAIN rule), migration lint.
- P1-04 BE: outbox table and relay to Redpanda; consumer framework (idempotent, retry topics, DLQ, replay); event schemas in `contracts/events/` with compatibility check; scheduler with lease lock.
- P1-05 BE: OpenTelemetry to Tempo, Prometheus metrics, health endpoints, graceful shutdown, load shedding.
- P1-06 FE: Vite app shell, router, providers, error boundary, i18n layer, generated client wrapper, TanStack Query setup, shadcn design system slice (data table with URL state, status tag, form sections, detail header, empty/error states, date pickers) with axe checks.
- P1-07 OPS: MySQL primary and replica with Orchestrator (3 nodes) and ProxySQL pair, semi-sync, binlog shipping to S3; Redis with Sentinel; Redpanda 3 brokers; Prometheus, Grafana, Loki, Tempo, Alertmanager; runbooks.
- P1-08 TE: testcontainers harness, Playwright setup, k6 smoke, contract tests.
Done when: a dummy endpoint works through every layer; a failing consumer lands in the DLQ and replays; a MySQL failover drill succeeds.

**P2 Identity (M1)**
- P2-01 ARC: spec for identity: roles (start fresh, owner confirms), permission model, session policy, MFA policy.
- P2-02 DB/BE: users, roles, permissions; Argon2id; emails and logins field-encrypted with HMAC blind index; TOTP MFA required for everyone; recovery codes; audited admin reset.
- P2-03 BE: cookie sessions in Redis (30 min idle, 12 h max, lockout after 5) and access plus rotating refresh tokens for the future native app; breached-password check; reset and invite flows with hashed single-use tokens.
- P2-04 BE: audit writer (append-only, tamper-evident), `GET /v1/me`, user and role admin endpoints, permission middleware; Settings area base with feature flags table and kill switches.
- P2-05 FE: sign-in, MFA, recovery, layout, menu from permissions, no-access page, user and role admin screens.
- P2-06 TE: negative authorisation tests, login security tests (TLS only, no credential in logs), Playwright journeys.
Done when: login works with cookies and tokens; every change is audited; credentials never appear in logs.

**P3 Shared mechanics (M1)**
- P3-01 BE/DB: number sequences (one row per type, gapless path for invoices); list convention and shared query builder with keyset pagination; idempotency keys.
- P3-02 BE: file service: S3 presigned upload, malware scan, encrypted storage, access checks.
- P3-03 BE: notification service: SMTP, SES, SendGrid/Mailgun, SMS gateway adapters; primary and fallback configured in Settings, credentials encrypted; send via worker.
- P3-04 BE: generic approval service (configurable thresholds and approver roles, no self-approval, append-only history).
- P3-05 BE: SSE notice stream (`stream` target group) with stored inbox; PDF worker (HTML templates, sandboxed Chromium); retention and purge job framework; Meilisearch indexer and `/v1/search`.
- P3-06 FE: Settings screens, notification inbox, global search, approvals inbox.
- P3-07 TE: 1,000 parallel number requests with no duplicates; fallback provider test.
Done when: numbering is race-free and the fallback notification provider works.

**P4a Customers, sites, contacts (M1, go-live)**
- P4a-01 ARC: spec (fields from digest, PDPA data, indexes, queries). **Owner approval required.**
- P4a-02 DB/BE: customers, sites, contacts tables; personal data in separable encrypted tables; erasure by anonymisation; NRIC/FIN only after the DPO decision and the 8.6 gate; CSV bulk import with dry run.
- P4a-03 FE: lists, detail, forms, import screen, masked fields with audited reveal.
- P4a-04 TE: tests, EXPLAIN evidence for every list query, 80% floor, Playwright journey.
Done when: spec criteria met in UAT.

**M1 release tasks (month 3)**
- R1-01 OPS: UAT acceptance; load test with business traffic (set targets in the spec: lists p95 under 300 ms); failover and restore drills; pen-test-lite and ZAP scan.
- R1-02 ARC: runbooks, on-call rota (deputy names open), DPO breach clock, privacy notice; legal sign-off of processor agreement.
- R1-03 OPS: production deploy through approved tag; monitoring dashboards and alerts live.

**P4b AED register (M2)**: P4b-01 spec (owner approves); P4b-02 DB/BE AED, cabinet, assignments, device identity; P4b-03 FE screens; P4b-04 TE tests and EXPLAIN.
**P5 Inventory (M2)**: P5-01 spec; P5-02 DB/BE product catalog, warehouses, append-only stock ledger with guarded atomic balances; P5-03 FE; P5-04 TE: 200 concurrent consumers never oversell; stock adjustment approvals.
**P5.5 Procurement (M2)**: P5.5-01 spec; suppliers, purchase orders, goods receipt posting to the ledger, supplier invoice references; approvals reuse P3-04; FE and tests.
**P6 Service, SLA, helpdesk (M3)**: P6-01 spec (visits, technicians, SLA policy, calendars); P6-02 BE service visits with guarded status transitions; P6-03 BE SLA engine: configurable working hours and holiday calendar, clocks pause outside hours, append-only SLA events, timers via scheduler; P6-04 helpdesk tickets with `source`, assignment history; P6-05 normalised `intake_message` and intake worker; P6-06 email intake from client-configured mailbox (adapters, dedupe, threading, malware scan, encrypted storage); P6-07 in-app signature capture; P6-08 FE and TE: two actors on one status means one wins; SLA timers fire on time.
**P7 Contracts and billing (M4)**: P7-01 spec; contracts and leases with approval; quotations; invoices, credit notes, refunds with approvals; configurable GST with effective dates; PDFs; gapless invoice numbers under concurrency; FE and TE.
**P7.5 Reports and dashboards (M4)**: P7.5-01 spec; replica-only reads or pre-aggregated tables; worker exports with formula-injection-safe CSV; p95 budget and slow-query check.
**P8 Partner platform (M5)**: P8-01 spec; INT client records, OAuth2 client credentials and HMAC (mTLS later), scopes, rate limits; webhook dispatcher with signing, retry, DLQ, replay in order; pull endpoints; SSRF-safe outbound client; request and delivery logs; sandbox; partner adapters wait for documentation.
**P8.5 Omnichannel AI intake (M5), built by the project owner only (owner decision 24/12/2026)**: P8.5-01 ARC threat model (STRIDE plus OWASP LLM Top 10) approved by owner; P8.5-02 agent configuration service (one shared prompt, flow, scripts, tools, versioned, approval plus regression run); P8.5-03 Qdrant knowledge base and OpenAI embedder with redaction; P8.5-04 Agent Gateway with the 13 guardrail layers of §10.4; P8.5-05 adapters: web chat widget (allowed origins, Turnstile), WhatsApp Meta Cloud API, voice (Vonage, cloud speech after trial); P8.5-06 identity by one-time code; P8.5-07 human review queue, handoff, kill switches; P8.5-08 red-team suite in four languages, 100% on critical cases; P8.5-09 vendor DPAs signed. No AI write capability ships before 08 and 09 pass.
**P9 Telemetry (M6)**: P9-01 spike (two weeks, run earlier during P5 to P6) proves 20k msgs/s; P9-02 ingest endpoint (202) and Redpanda NVMe cluster; P9-03 ClickHouse replicated cluster with Keeper, TTL, S3 archive; P9-04 Redis latest state and `device_state` on change; P9-05 alert rules to events; P9-06 90-day raw then anonymise; P9-07 live map (MapLibre, OneMap tiles proxied via CDN) over SSE; P9-08 load test and node-loss drill.
**P10 Hardening and launch (M7)**: external pen test and fixes; full DR drill proving RPO 5 min and RTO 1 h; operations review (single-operator risk, deputy); customer-facing consent notice; final legal review; launch checklist.
**P11 SAP (M8)**: decide direction and data, then build the adapter last.

### 0.4.1 Future modules (owner decision 22/12/2026, not scheduled)
- **Training management** (courses, sessions, attendees, certificates, leasing training tiers): later phase, own spec first. Evidence: `docs/client/htm-medico-company-profile.md`.
- **Individual (home/personal) customers:** out of scope until a spec change adds them with full personal-data protection.

### 0.5 Open inputs (none block P0)
Deputy operator and deputy DPO names (skipped for now); partner documentation (P8); SAP direction (last); customer-facing consent notice (before P8.5); Singapore lawyer review; AI and speech vendor DPAs (before P8.5); speech provider trial and embeddings quality check including Tamil (P8.5).

**Answers to open inputs (user):** partner documentation must come from the partners (P8 entry gate; ARC drafts the question list: auth, payloads, rates, retries, sandbox);
the customer-facing consent notice is drafted by ARC (AI use, recording, overseas processing, retention, human handoff, DPO contact) as a P8.5 task; **lawyer review is
skipped by the owner. ACCEPTED RISK, recorded:** the processor agreement and consent notice go to signature without legal review, so PDPA exposure from drafting errors
rests with the owner. Recommendation to revisit before M1 go-live and before P8.5.

### 0.6 Verification of the plan itself
Each phase lists its proof point under "Done when". Per task: `make verify` (typecheck, lint, tests, generated-code diff, migration lint), the AI review record for the staged tree, and the phase-level drills above. No task closes on "should pass".

## 1. Principles
1. **Contract-first.** One OpenAPI 3.1 file is the source of truth. Go server stubs and the TypeScript client and types are
   generated from it. Nobody hand-writes a request or response type on either side.
2. **Real backend from day one.** No hand-written mock backend. Dev, tests and Playwright run against the real API in Docker Compose.
   (MSW for component tests is generated from the same contract.)
3. **Modular monolith with enforced boundaries.** One Go binary (plus a worker entrypoint), one SPA. A module owns its tables and
   exposes a small Go interface; other modules never query its tables.
4. **Backend is authoritative.** Validation, authorisation, numbering, SLA clocks, stock balances and totals live in the Go
   domain/service layer. The UI only mirrors rules for feedback.
5. **Thin vertical slice before breadth.** Prove every layer end-to-end with one real feature before building the other modules.
6. **Boring technology.** Standard library first; a library only when it clearly removes work.

## 2. Repository layout
```
contracts/openapi/        openapi.yaml (split per module, bundled) = the contract
apps/api/                 Go module: cmd/api, cmd/worker, internal/, migrations/
apps/web/                 React SPA
infra/                    docker-compose (MySQL, Redis, ElasticMQ for SQS, SeaweedFS for S3, Mailpit); Terraform later
docs/adr/                 one short ADR per decision
Makefile / Taskfile       one entry point: up, migrate, gen, test, lint
```
pnpm workspace only for `apps/web` and the generated client. Go lives in its own module. No Turborepo until there is a second JS app.
CI (GitHub Actions): lint, unit, integration (MySQL/Redis via testcontainers), contract check (generated code is committed and
diff-checked), web build, Playwright.

## 3. Backend (Go)
**Structure** (`apps/api/internal/`):
```
platform/   config (env), logger (slog), db (database/sql + mysql driver), redis, queue (SQS), storage (S3),
            httpx (middleware, problem+json errors, pagination), authn, clock, ids, outbox, otel
<module>/   domain/   entities, value objects, state machines, invariants; no imports of db or http
            service/  use cases; transactions; authorisation checks; emits events
            store/    sqlc-generated queries + thin repository
            http/     handlers implementing the generated oapi-codegen strict interface; maps DTOs to domain
            module.go public interface + wiring
```
Dependency direction is `http → service → domain`, `service → store`. A lint rule (depguard) forbids cross-module imports
except through `module.go` interfaces.

**Choices (my recommendation)**
| Area | Choice | Why |
| --- | --- | --- |
| Router | `chi` + `net/http` | Small, idiomatic, middleware-friendly |
| API codegen | `oapi-codegen` (strict server) | Contract-first; compile errors when the spec changes |
| DB access | `sqlc` + `database/sql` + `go-sql-driver/mysql` | Typed SQL, no ORM magic, reviewable queries |
| Migrations | `goose`, forward-only, SQL files | Simple, CI-checkable |
| Validation | Request shape by generated types + `validator`; business rules in domain | Two layers, clear owners |
| Errors | Typed app errors → RFC 9457 `application/problem+json` with stable `code` | Frontend switches on `code` |
| Logging/tracing | `slog` JSON, request ID, OpenTelemetry | Observability from the start |
| Tests | table tests for domain; testcontainers for store/service; contract tests via the spec | Real MySQL, no DB mocks |

**Cross-cutting decisions**
- **Auth:** opaque session ID in an HttpOnly, Secure, SameSite=Lax cookie. Session data in Redis (TTL, idle + absolute timeout, revoke on
  password change). Passwords: argon2id. CSRF: custom header required on unsafe methods plus Origin check. Login rate limit and lockout in Redis.
  No JWTs in the browser.
- **Authorisation:** a permission catalogue defined in code (`module.action`). Roles are rows that grant permissions. Checked in the service
  layer through one `authz.Can(ctx, perm, resource)` policy, never in handlers or by role name. Record-level scope (for example a
  technician sees assigned work) is expressed as a query filter built by the policy.
- **Data rules:** InnoDB, utf8mb4, UTC `DATETIME(6)`; `BIGINT UNSIGNED` internal keys; public human numbers (AED-…, JOB-yy-nnnn) from a
  `number_sequence` table incremented inside the creating transaction; money as `DECIMAL(19,4)` (Go: integer minor units or `decimal`); `version`
  column for optimistic concurrency (`409` on conflict); status changes only through domain state machines.
- **Append-only ledgers** (stock transactions, assignment history, SLA events, audit): insert-only repository, no UPDATE/DELETE in the code;
  the DB user for the app has no UPDATE/DELETE grant on those tables.
- **Async:** transactional **outbox** table written in the same transaction as the change; a relay publishes to SQS; workers are idempotent
  (dedupe key) with a DLQ. Used for notifications, exports/imports, report generation, integration sync, scheduled drafts and SLA timers.
  Redis is cache, rate limit, locks and sessions only, never the queue.
- **Files:** private S3, browser uploads through presigned URLs, metadata and access checks in MySQL.
- **List convention:** every list endpoint uses the same `page/limit/sort/filter` parameters and returns `{items, page, total}`. A shared
  query builder is implemented once.
- **Audit:** a generic audit writer in `platform` called from services; one record per business change (who, what, before/after, request ID).

## 4. Frontend (React + TypeScript)
**Structure** (`apps/web/src/`): `app/` (providers, router, layout), `features/<module>/` (pages, components, hooks, `api` wrappers, form
schemas, routes), `shared/` (business-agnostic UI, hooks, utils), `api/` (generated client + fetch wrapper), `styles/`.

**Choices:** Vite; React Router (data router); TanStack Query for all server state; React Hook Form + Zod for forms; Ant Design with
Tailwind for layout only; Zustand only for small UI preferences; Vitest + Testing Library; Playwright against the compose stack.
- Types and Zod response schemas are generated from OpenAPI (`openapi-typescript` plus a thin typed fetch client; Zod generated or derived
  for forms). No hand-written API types.
- Server data is never copied into Zustand or storage. Filters, sort and page live in the URL.
- Auth is the cookie session: `GET /v1/me` returns the user and permission list. Menu, routes and `<Can>` read from it. A 401 sends the
  user to sign-in; a 403 shows a no-access page.
- Features import each other only through their `index.ts`. ESLint boundaries enforce it.
- One shared design system layer (data table with URL state, status tag, form sections, detail header, empty/error states) built **after**
  the first two screens exist, to avoid inventing abstractions early.
- Accessibility WCAG 2.2 AA: semantic tables and links, no clickable divs.

## 5. Domain map (bounded contexts, one Go module each)
`identity` (users, roles, permissions, sessions) · `customers` (customers, sites, zones) · `assets` (AEDs, cabinets, QR, trackers) ·
`catalog-inventory` (stock codes, warehouses, stock ledger) · `service` (technicians, visits, checklists, programmes) ·
`helpdesk` (tickets, SLA engine, RMA/activation cases) · `contracts` (PM contracts, leasing) · `billing` (quotations, invoices) ·
`platform-ops` (audit, files, notifications, settings, integrations).
Allowed dependencies point one way (for example `assets → customers`, `helpdesk → service → assets`); cycles are not allowed. Other modules
call a module's interface or react to its outbox events.

## 6. Build order
0. **ADRs and dev environment:** write the 10 ADRs below; compose stack; repo, Makefile, CI skeleton.
1. **Platform skeleton:** config, logger, DB + migrations, Redis, error format, middleware, health, OpenAPI pipeline, codegen in CI.
2. **Identity slice (proves everything):** login/logout, session in Redis, roles/permissions, `GET /v1/me`, user admin; generated web client;
   sign-in screen, layout, menu from permissions; first integration + Playwright test.
3. **Shared mechanics:** list convention, number sequences, audit writer, outbox + worker, file upload.
4. **Business modules in dependency order:** customers/sites → assets → catalog/inventory → service → helpdesk/SLA → contracts → billing → reports.
   Each module gets its own approved spec before building (reuse the phase-gate habit).

## 7. Decisions to record (ADRs) and open business items
Decided by this plan (confirm): contract-first OpenAPI; chi + sqlc + goose; cookie sessions in Redis; outbox + SQS; RFC 9457 errors;
session CSRF scheme; feature-folder frontend; one Go module with `cmd/api` and `cmd/worker`.
Still need the business: single company vs multi-tenant (assume single, but decide before the schema); whether technicians get a mobile/offline
app; SAP/AED-API/Barra/tracker integration formats; time-zone display (UTC stored, Asia/Singapore shown); hosting (ECS Fargate assumed).

## 8. Claude Code governance and coding guidelines
Principle: **anything that can be enforced by a tool is enforced by a tool** (hook, linter, CI), and prose is only for judgement calls. Prose
rules that a linter could check are removed. This keeps `CLAUDE.md` short and the rules honest.

**Layers, from most to least binding**
| Layer | Where | Purpose |
| --- | --- | --- |
| CI gates | GitHub Actions | Final authority: lint, tests, generated-code diff, boundary rules |
| Hooks | `.claude/settings.json` | Deterministic, per-edit: format, block forbidden edits |
| Permissions | `.claude/settings.json` | Allow `make` targets; deny secrets, destructive commands, generated files |
| Rules | `.claude/rules/*.md` (path-scoped) | Coding standards loaded only for matching files |
| Skills | `.claude/skills/` | Repeatable procedures (scaffold, add endpoint, verify) |
| Agents | `.claude/agents/` | Role split with file ownership |
| Memory docs | `CLAUDE.md` + nested | Map of the repo, commands, hard rules; under 150 lines |

**CLAUDE.md files**
- Root: purpose, repo map, the 6 principles from §1, `make` commands, the spec gate, pointers to rules and ADRs. No duplication of docs.
- `apps/api/CLAUDE.md`: layer rules, module template, how to add an endpoint/migration. `apps/web/CLAUDE.md`: feature template, state ownership, generated client usage.
  Nested files load only when working in that folder.

**Rules (path-scoped, short, each with a "why")**
`go.md` (`apps/api/**/*.go`), `sql-migrations.md` (`apps/api/migrations/**`, `**/queries/*.sql`), `openapi-contract.md` (`contracts/**`),
`react-ts.md` (`apps/web/**/*.{ts,tsx}`), `testing.md`, `security.md`, `git-workflow.md`.

**Hooks**
- PostToolUse on edit: `gofmt`/`goimports` for `.go`, Prettier for web files.
- PreToolUse deny: edits to generated code (`**/gen/**`), to already-applied migrations (only new files allowed), to `.env*`, and writes outside the
  agent's owned folders.
- Permission deny list: `rm -rf`, `sudo`, force push, `git reset --hard`, `git clean`, reading secrets or `.env*`, publishing packages.
- CI re-runs everything, so a bypassed hook cannot reach main.

**Skills (procedures, not knowledge)**
- `new-module`: scaffold a backend module and its frontend feature from templates, register it, add the empty spec.
- `add-endpoint`: contract-first flow: edit OpenAPI → `make gen` → implement service/handler → store query → tests → client usage.
- `add-migration`: new forward-only goose file, sqlc regenerate, rollback note.
- `verify`: run the gates in order and report actual output. `review`: read-only checklist against the rules.

**Agents and ownership** (never two writing the same files at once)
`architect` (ADRs/specs only) · `go-backend` (`apps/api/**`) · `web-frontend` (`apps/web/**`) · `test-engineer` (tests only, never production code) ·
`reviewer` (read-only). The OpenAPI contract is edited by one agent per change, before the implementers start.

**Workflow gate (per module)**
1. Spec in `docs/specs/<module>.md` (scope, entities, states, permissions, endpoints, acceptance), status `Approved` by the owner.
2. Plan → contract change → backend → frontend → tests → review → verify. 3. Definition of done: gates green, spec updated, ADR if a decision was made.
Unclear business rule → stop and ask; record the question in the spec. No invented fields, statuses or workflows.

**Coding guidelines (the judgement calls that tools cannot check)**
- *Go:* `context.Context` first; wrap errors with `%w`, map to typed app errors at the service boundary; no globals or `init` side effects; constructor
  injection; interfaces defined by the consumer; no panics in request paths; transactions opened in the service layer only; SQL only through sqlc;
  functions short, one job; domain code has no db/http imports; table-driven tests.
- *TypeScript:* `strict`, no `any`/non-null `!` without a comment; generated API types only; components are presentational, logic in hooks; one owner per
  state (server → Query, form → RHF, view → URL); named exports; `kebab-case` files, `PascalCase.tsx` components.
- *API:* plural nouns, `snake_case`-free camelCase JSON, ISO 8601 UTC dates, stable error `code`s, idempotency key on create endpoints that can be retried.
- *SQL/migrations:* forward-only, one change per file, never edit an applied file, every migration safe to run while the old version is live.
- *Git:* short-lived branches, Conventional Commits, small PRs, no secrets or real customer data anywhere (fixtures use clearly fictional values).
- *Docs:* each fact lives in one place; decisions go in `docs/adr/` (one page, status, context, decision, consequences).

### 8.1 Governance detail (reviewed with the user)
Files: root `CLAUDE.md` (≤150 lines: purpose, repo map, 6 principles, `make` commands, spec gate, hard rules, pointers) plus nested
`apps/api/CLAUDE.md` and `apps/web/CLAUDE.md`; `.claude/settings.json` with permissions (allow `make`, `go test|vet`, `pnpm --filter web`; deny `rm -rf`,
`sudo`, force push, `reset --hard`, reading `.env*`/`*.pem`/`*.key`) and two hooks (PreToolUse `guard-paths.sh`: blocks generated code, committed
migrations, `.env*`, files outside the agent's ownership; PostToolUse `format.sh`: gofmt/goimports/prettier); rules `go`, `sql-migrations`,
`openapi-contract`, `react-ts`, `partner-api`, `testing`, `security`, `git-workflow`; skills `new-module`, `add-endpoint`, `add-migration`, `verify`,
`review`; agents `architect` (docs only), `go-backend`, `web-frontend`, `test-engineer` (tests only), `reviewer` (read-only); `docs/adr/` and `docs/specs/`.
CI is the real enforcer: golangci-lint + depguard, ESLint boundaries, `make gen` diff check, migration lint, OpenAPI contract tests, k6 smoke on hot paths.
Per-module workflow: approved spec → contract → backend → frontend → tests → review → verify → ADR/spec update.

Decided with the user: governance is **strict**, and **junior developers will use Claude Code on this repo too**. So: hooks block (not warn) on forbidden
edits; spec gate applies to every module and to non-trivial changes; agents have file ownership; scaffolding skills and templates carry the architecture so
a junior gets the right structure by default; every PR must pass CI boundary, generated-code and migration checks; the `review` skill runs before merge;
rules explain the *why* so a junior learns the reason, not only the prohibition.

### 8.2 Gap analysis and additions (user asked: is governance/standards/DB design done?)
Status: outline only. Detailed standards are written in P0 (governance) and per-module specs. Additions agreed in principle, pending user review:
- **Extra agents:** `db-designer` (schemas, indexes, `EXPLAIN`, writes only `migrations/**` and `queries/**`), `ops-infra` (Terraform, runbooks; no app code),
  `integration-engineer` (partner adapters, consumers; needs partner docs before it starts). Keeps file ownership unambiguous for juniors.
- **Extra skills:** `add-query` (write sqlc query + index + `EXPLAIN` evidence), `add-consumer` (topic, retry tiers, DLQ, idempotency key, test),
  `add-partner-adapter`, `write-spec` (module spec template incl. permissions, states, concurrency risks), `write-adr`, `runbook`.
- **Extra hooks:** SessionStart (print phase, active spec, `make verify` status); PreToolUse deny on committing secrets (pattern scan); Stop hook runs
  `make verify-fast` (format, vet, unit tests for touched packages) and reports results; PostToolUse migration lint (naming, no destructive DDL without
  `-- approved-by:` marker).
- **Docs set:** `docs/adr/`, `docs/specs/<module>/`, `docs/runbooks/<component>.md`, `docs/api/` (generated from OpenAPI), `docs/standards/` (the long versions
  of the rules, with examples), `docs/glossary.md` (business terms from the digest, one name per concept).
- **How standards are followed:** tools first. `golangci-lint` (errcheck, govet, staticcheck, depguard for module boundaries, gosec), `gofumpt`, ESLint strict +
  boundaries + jsx-a11y, Prettier, TypeScript strict, `sqlc vet`, migration lint, generated-code diff, coverage floor per package, contract tests. PR template
  checklist; `review` skill output attached to every PR; CodeCommit approval rule requires 1 human approver plus passing CodeBuild.

### 8.3 Database design standards (for fast execution), to be written as `docs/standards/database.md`
- **Keys (user decision, revised): one time-ordered id per row, used as the PK and as the public id. Recommendation: UUIDv7 stored as `BINARY(16)`.**
  Why: time-ordered, so inserts append to the end of the clustered index (no page-split penalty of random UUIDv4) and `ORDER BY id` equals creation order;
  one id everywhere (API, URLs, events, partner payloads, ClickHouse device ids) with no internal/public mapping. ULID is equivalent in size and sorting but
  UUIDv7 is an RFC 9562 standard with native MySQL (`UUID_TO_BIN`) and Go (`google/uuid` v7) support; the API shows the canonical text form.
  Rules: generated **in the Go app**, never by the DB; never UUIDv4; never stored as `CHAR(36)`; keyset pagination uses `(sort_col, id)` with `id` as the tie-break.
  Costs accepted: 16-byte PK is copied into every secondary index (larger indexes than `BIGINT`), acceptable because business tables are small (thousands of
  AEDs, visits); the id reveals creation time to the millisecond; ids from different instances in the same millisecond are not strictly ordered, so
  `created_at` stays as the real business timestamp. Human-readable numbers (AED-xxxxxx, job and invoice numbers) are separate columns from the numbering
  service, never the id. Partitioned ledgers include the partition column in the PK (`id, created_at`). Needs an ADR.
- **Types:** `utf8mb4` + one collation; money as `DECIMAL(19,4)` (or integer minor units), never float; timestamps `DATETIME(3)` in UTC; no `ENUM` (use
  lookup table or constrained `VARCHAR`); smallest sufficient int types; `NOT NULL` by default; JSON only for rarely-queried extension data.
- **Indexes:** designed from the query list in the module spec, composite in filter-then-sort order, covering where it removes row lookups; every FK column
  indexed; no index without a query that uses it; unused/duplicate index report reviewed each phase.
- **Query rules:** sqlc only; no `SELECT *`; no N+1 (batch with `IN` of bounded size or joins); keyset pagination matching the index order; `LIMIT` always;
  list endpoints cap page size; every new list query ships with an `EXPLAIN` showing index use, checked by a test on a seeded realistic dataset.
- **Transactions:** `READ COMMITTED` isolation (fewer gap locks), short, fixed lock order, guarded atomic `UPDATE`s for counters/stock/status, bounded
  retry on deadlock; no external calls inside.
- **Large tables:** ledgers (stock, audit, SLA events, outbox, delivery logs) are append-only and **monthly range-partitioned** (partition key in the PK);
  archival by dropping/exporting partitions; hot-row avoidance (no single counter row hit by thousands of writers except the gapless invoice path).
- **Integrity:** foreign keys on low-volume business tables; none on high-volume ledgers (integrity by service layer + reconciliation job); `version` column
  for optimistic locking; unique indexes enforce natural keys and idempotency keys.
- **Search:** exact/prefix via indexes; free-text via MySQL FULLTEXT first; a dedicated search engine only if measured need (ADR).
- **Operations:** slow-query log at 200 ms, `pt-query-digest` review per phase, replica-lag aware reads, online schema changes (`gh-ost` or `pt-osc`, or
  MySQL INSTANT/INPLACE DDL) for big tables, migrations forward-only and backward-compatible with the previous release (expand then contract).

### 8.4 Mandatory AI review before every commit (user requirement)
Honest constraint: a local git hook can be skipped (`--no-verify`) and CodeCommit has no server-side pre-receive hook, so "every commit reviewed" is enforced
in three layers, and only the last one is authoritative.
1. **Claude Code layer (agent sessions):** PreToolUse hook on `Bash(git commit*)` runs the review first and denies the commit on blockers.
2. **Local git layer (every developer, any tool):** `pre-commit` hook runs `make ai-review`: headless `claude -p` using the read-only `reviewer` agent on
   the **staged diff**, plus the module spec and relevant rules; returns structured JSON findings (`blocker | major | minor`, file:line, fix). Any blocker fails the
   commit. A passing result is stored as `.git/ai-review/<staged-tree-hash>.json`; `commit-msg` and `pre-push` hooks refuse if no passing record matches the
   tree being committed or pushed (so editing after review forces a re-review). Hooks are installed by `make setup` and checked by `make doctor`.
3. **Server layer (authoritative):** IAM denies direct push to `dev`, `uat`, `main` (only the pipeline role and PR merges). Every PR triggers CodeBuild
   running the same review over the **whole PR diff** and posts findings as PR comments; the build's role sets the PR approval state through a CodeCommit
   approval rule template, so the merge button needs: AI review passed + deterministic gates green + at least one human approver. Commits made with
   `--no-verify` are therefore caught at the PR.
Rules for the reviewer: read-only tools; skips generated files and lockfiles; chunks large diffs per module; checks against `docs/standards`, the approved spec,
module boundaries, security (authz, input validation, secrets, PII in logs), DB (index + `EXPLAIN` evidence, transaction scope, lock order), concurrency,
accessibility, tests present. Findings are deterministic where possible (lint first, AI second). Overrides: a blocker may be waived only by a human with a
written reason recorded in the PR and the audit log; the AI review never replaces the human approver. Cost and latency: commit-time review is diff-only and
fast; the deeper whole-PR review runs in CI. Privacy: staged code is sent to the model provider, so the provider route must be approved (see open question:
Amazon Bedrock keeps traffic inside AWS; the Anthropic API is direct).

**Review model route (user): developers' own Claude Code logins** (not Bedrock, which I had recommended). Consequences to accept: the local commit-time review
depends on each developer having a Claude Code login and plan, and is **not centrally auditable or controllable**; code goes to Anthropic, so that must
be approved by the business; because local runs are the weakest layer, the **server-side PR review in CodeBuild is the one that counts** and needs a
service credential kept in AWS Secrets Manager (never in the repo or in developer machines); a developer without a working login cannot pass the local gate,
so `make doctor` verifies login and hooks. Revisit Bedrock if central audit or data residency becomes a requirement.

### 8.5 Pending items cleared with the user
- **UI stack: shadcn/ui + Tailwind** (plus React, TypeScript, Vite, TanStack Query, React Hook Form + Zod). Note: shadcn components are copied into the repo, so
  tables (TanStack Table, server-driven, virtualised), date pickers, comboboxes and form sections are built once as `shared/` components with tests and
  accessibility checks, and then reused. This is more UI code to own than Ant Design; it is budgeted in P1 (design-system slice) and not left to feature teams.
- **Team: 3 to 5 developers** working with Claude Code, so backend, frontend and ops tracks run in parallel.
- **Timeline: first go-live in about 3 months, with FULL infrastructure but SMALLER scope** (user's choice). Release 1 scope = P0 to P3 plus Customers and Sites
  (login, MFA, roles, shared mechanics, customers, sites, contacts). **The AED register follows right after** (could slip to month 4 to 5). RISK recorded:
  full 99.9% infrastructure (multi-AZ MySQL/Redis failover, Redpanda 3 brokers, monitoring, backups with restore drill, Cloudflare + ALB + CodeDeploy) in parallel
  with the product work is the real schedule risk; the ops track must start in week 1 and its restore/failover drills are release gates. ClickHouse and
  telemetry stay out of release 1.
- **Secrets: AWS Secrets Manager (passwords, keys, rotation) + SSM Parameter Store (plain config)**, read through EC2 instance roles; nothing in the repo or on disk.
- **Domains: one company domain, subdomains per service** (`app.`, `api.`, `partner.`, `ingest.`; **no `live.` hostname**, see 8.7), with separate sets per environment (for example
  `app.dev.`, `app.uat.`). The real domain name is a P0 input from the user.
- **MFA: required for everyone** (TOTP authenticator app). Needs recovery codes, an admin reset flow with audit, and a decision for field technicians who
  lose their phone. Native app uses the same TOTP step.
- **Testing: strict.** 80% coverage floor on services and domain code, contract tests for every endpoint, a Playwright journey per module, failing-first test for
  every bug fix, testcontainers (real MySQL/Redis/Redpanda, no DB mocks), concurrency tests for stock, numbering and status changes.
- **PDPA for contacts: role-limited access, audited views of sensitive fields, and erasure on request.** Design: personal data lives in separable tables/columns;
  an erasure request anonymises the contact (irreversible) while invoices and ledgers keep amounts and references; every view and erasure is audited.
- Remaining pending: monthly cost estimate (not yet produced), SAP direction, partner documentation, ClickHouse operator name, open business rules
  (approvals, procurement/suppliers, SLA hours and holidays).

### 8.6 Security and Singapore PDPA (requirement from the user: secure per PDPA, encrypt where possible)
This section is a technical design, not legal advice; the DPO and legal counsel must review it against the current PDPA and PDPC guidelines before launch.
**PDPA obligations mapped to design**
| PDPA obligation | Design response |
| --- | --- |
| Protection (reasonable security) | Encryption, access control, audit, vulnerability management, below |
| Retention limitation | Retention schedule per data class in the spec; scheduled purge/anonymise jobs; telemetry anonymised after 90 days |
| Transfer limitation | Hosting in AWS **ap-southeast-1 (Singapore)**; list every processor outside Singapore (see risks) with contracts |
| Consent, purpose, notification | Consent and purpose recorded per contact (what, when, version of notice); fields collected only if the spec justifies them |
| Access and correction | Tooling to export all data held on a person and to correct it, within the PDPA response window; audited |
| Accountability | DPO named, data inventory and data-protection impact assessment (DPIA) per module, privacy notice, written policies |
| Data breach notification | Breach runbook: assess, notify the PDPC and affected individuals within the statutory timelines when criteria are met (confirm current timelines with legal); detection alerts feed on-call |
| Do Not Call | Marketing SMS/calls checked against the DNC registry if ever used; transactional messages kept separate |
| NRIC/FIN | Do not collect unless the law or a specific need requires it; if collected, treat as top sensitivity (field encryption, no display, no logging) |

**Encryption**
- **In transit:** TLS 1.2 minimum (prefer 1.3) everywhere: Cloudflare to ALB (full strict), ALB to EC2 re-encrypted, and **internal** connections too (API to MySQL, Redis,
  Redpanda, ClickHouse; replication; monitoring); HSTS; partner calls require TLS (mTLS option); webhook payloads signed; internal CA or ACM Private CA with rotation.
- **At rest:** EBS volumes, snapshots and S3 buckets encrypted with **AWS KMS customer-managed keys**, one key per environment and data class, annual rotation, key
  admin separated from key use; backups and binlog archives encrypted; S3 versioning, block public access, bucket policies deny non-TLS. MySQL community has no
  KMS-backed TDE, so volume encryption is the base layer and the next layer is application-level.
- **Application-level (field) encryption** for high-sensitivity personal fields (contact phone, email, address, any NRIC/FIN, TOTP secrets, notification and partner
  credentials): envelope encryption (AES-256-GCM, data keys wrapped by KMS), keys never in the database or repo. Lookup on encrypted fields uses a keyed **blind index**
  (HMAC) for exact match; no partial search on those fields (trade-off accepted and noted in specs).
- **Passwords:** Argon2id; MFA TOTP secrets encrypted; recovery codes hashed; sessions/tokens short-lived and revocable; refresh tokens rotate and are stored hashed.
- **Redis:** TLS, AUTH with ACLs, no PII in cache keys; **Redpanda:** TLS + SASL/SCRAM or mTLS and topic ACLs; **ClickHouse:** TLS, per-role access, encrypted disks.
- **Erasure and backups:** erased data can persist in backups; backup retention is fixed and short enough to justify, and erasures are re-applied after any restore.

**Access, audit and monitoring**
- Least privilege IAM; no shared accounts; MFA for AWS console and bastion; no direct production DB access for developers (break-glass with approval and recording).
- Role-based access with permissions per sensitive field; **every read of sensitive fields, export and erasure is audit-logged** (append-only, who/what/when/why).
- Logs and traces carry ids, never personal data; automatic masking in log middleware; exports are watermarked and permission-gated.
- Lower environments use **synthetic data only**; production data never copied to Dev/UAT (this also keeps real data out of AI review prompts and test fixtures).

**Secure development**
- Threat model per module in its spec; OWASP ASVS L2 as the checklist; SAST (gosec, CodeQL-like), dependency and container scanning, secret scanning, SBOM in CI.
- Security review is a gate in the AI reviewer's checklist and a human gate for auth, crypto and partner code; independent **penetration test before go-live** and yearly.
- Rate limiting and lockout on login, CSRF protection for cookie sessions, strict CORS, CSP headers, upload type/size checks and malware scanning, SSRF protection on partner/webhook URLs.

**Decisions from the user**
- **NRIC/FIN: YES, collected for customers and contacts too.** Gate before any NRIC field is built: (a) documented legal basis and necessity per use (PDPC guidance
  restricts collection of NRIC numbers to cases required by law or needed to establish identity with high fidelity; legal must confirm each use), (b) DPIA, (c) field
  encryption with a blind index for exact match only, (d) stored in a separate table with its own KMS key and its own permission, (e) masked on screen
  (for example `S****123A`) with a permissioned, audited "reveal", (f) never in logs, URLs, exports by default, emails, partner payloads or search results,
  (g) no physical-NRIC-copy uploads unless the spec proves the need, (h) a retention period and an erasure path.
- **Credentials in transit: all passwords, emails and logins travel only over TLS (1.2 minimum, 1.3 preferred) on every hop**, including login, registration, password reset,
  MFA, token refresh, partner auth and the native app. Rules: HTTPS only with HSTS preload; no plain-HTTP listener except a redirect at Cloudflare; credentials only in
  POST bodies or `Authorization` headers, **never in URLs, query strings, logs, traces, error messages, analytics or the browser console**; reset and invite tokens
  are single-use, short-lived, stored hashed, and sent by email as links only (never the password); the native app pins to our API certificate chain; automated
  test fails the build if any auth route accepts plain HTTP or logs a credential field.
- **Clarification (design correction):** passwords are **hashed (Argon2id with per-user salt), never encrypted**, so nobody (including admins and us) can read them.
  Emails and login identifiers are encrypted **at rest** with field encryption, with an HMAC blind index so login by email still works; the blind index key is separate
  from the encryption key. Client-side "encryption" of the password before sending is NOT added: it gives no real protection beyond TLS and makes the hash of the
  sent value the effective password; TLS plus Argon2id server-side is the right design.

**Risks and open items**
- **Cloudflare terminates TLS and sees traffic in the clear at its edge**, and it is an overseas processor; email/SMS providers the client configures are processors too. Needs data-processing agreements and a documented transfer assessment (PDPA transfer limitation).
- **AI review:** staged code goes to the model provider; rule: no real personal data in code, fixtures or commits (enforced by secret/PII scanning in hooks and CI).
- Field encryption removes some search and reporting convenience; each spec states which fields are encrypted and how they are looked up.
- Need a named **DPO**, a data inventory, a retention schedule and legal sign-off of the privacy notice before launch.

### 8.7 Answers to the last pending questions
- **NRIC/FIN purposes (user):** identity verification for contracts and leases; billing and credit control; required by a regulator or partner. Legal must confirm each
  use and name the regulator/partner requirement before the field is built (the gate in 8.6 applies). Each spec lists which screens and roles may see or reveal it.
- **DPO:** a named person exists (name and contact recorded as a P0 input and in the breach runbook).
- **Approvals (user): contracts, quotations, stock adjustments, and invoices/credit notes/refunds all need a second-person approval.** Rules are **configurable in Settings**:
  per document type an admin sets thresholds (value, discount) and the approver role; changes are audited and apply to new items only; the approver cannot be the
  requester; approval history is append-only. One generic approval service in P3 (shared mechanics) used by P5 to P7, not four separate implementations.
- **Procurement (user): supplier master + purchase orders live in this system** (not SAP). New scope: suppliers, purchase orders, goods receipt against a PO, and
  supplier invoice references; receipts post to the stock ledger. Added as **P5.5 Procurement** (after Inventory). Schedule note: this widens P5 to P7, and SAP
  sync (when specified) must not duplicate the supplier master.
- **SLA calendars (user): configurable.** Working hours per SLA policy plus a holiday calendar (Singapore public holidays plus company closures); the clock pauses
  outside working time; calendar changes never rewrite past SLA events (append-only).
- **Domain (user): `genicsolutions.com.sg`.** Production hostnames: `app.`, `api.`, `partner.`, `ingest.` (for example `app.genicsolutions.com.sg`). **No `live.` hostname (user): "live" reads as production and
  does not fit Dev/UAT.** The live map stream is the path `/v1/live/stream` on `api.` (so `api.dev.` and `api.uat.` carry it in those environments), routed by the ALB to its
  own target group (named `stream`) with its own scaling and Cloudflare rules (no cache, no buffering, heartbeats); no extra certificate, and cookies and CORS work unchanged; Dev and UAT use
  `app.dev.` / `app.uat.` style names. Cloudflare DNS and certificates are set up in P0.
- **Cost estimate:** requested; below. **SAP direction** and **partner documentation** remain unknown; **ClickHouse operator** is a named team member (name to record).

### 8.8 Draft monthly infrastructure cost (rough order of magnitude, USD, ±40%, on-demand ap-southeast-1)
Assumptions (correct me): sizes below; prices approximate and **must be re-checked in the AWS Pricing Calculator**; Reserved/Savings Plans cut compute about 30 to 40%; people,
Claude subscriptions/API use, Cloudflare plan upgrades and data transfer spikes are excluded or ranged.
| Component (Production, release 1: no telemetry) | Sizing assumption | About /month |
| --- | --- | --- |
| API + worker instances | 5 × m6i.large across 2 AZs | 450 |
| MySQL (primary + replica + failover tooling) | 2 × r6i.xlarge, 500 GB gp3 each, small orchestrator | 560 |
| Redis with Sentinel | 3 × m6i.large | 270 |
| Redpanda (business jobs only) | 3 × m6i.large + 300 GB each | 300 |
| Monitoring (Prometheus, Grafana, Loki, Alertmanager) | 2 × m6i.large + disks, logs to S3 | 250 |
| Network (ALB, 2 NAT gateways, data transfer) | | 250 |
| S3, KMS, Secrets Manager, backups | | 150 |
| Cloudflare | Pro to Business plan | 25 to 250 |
| **Production total (release 1)** | | **about 2,300 to 2,500** |
| UAT (about 35% of prod) | smaller instances, single replica | about 900 |
| Dev (about 20% of prod) | minimal | about 500 |
| CI/CD (CodeBuild, ECR, CodeCommit, AI review service key) | | about 200 to 600 |
| **Release 1, all environments** | | **about 4,000 to 5,000** |
Added when the telemetry track (P9) starts, production only: ClickHouse 2 × r6i.2xlarge + 3 Keeper nodes + about 2 TB gp3 per replica (roughly 1,200 to 1,500);
Redpanda upgrade to NVMe nodes (3 × i4i.xlarge, +600 to 1,200); ingest fleet 3 × c6i.xlarge and SSE fleet 2 × m6i.large (about 700); extra transfer. **Production with
telemetry about 5,500 to 6,500; all environments about 8,000 to 9,500.** A temporary production-sized load-test copy costs about 300 to 600 per test run.
Reading it: infrastructure is small next to people cost; the biggest unknowns are telemetry data transfer, the AI-review usage cost, and whether Savings Plans are bought.

**Project name (user): "HTM Medico".** Display name used in the UI title, emails, PDFs, docs and the privacy notice; the technical slug is `htm-medico`
(the prefix below). The earlier name "AED Management System" belonged to the old prototype and code, and is not used for the new system except as a
description of one module area (AED assets).

### 8.9 Naming convention (user: prefix on everything, scope = hostnames, AWS resources AND code names, prefix `htm-medico-`)
Pattern: `htm-medico-<env>-<component>` for infrastructure, `htm-medico-<component>` for code and artefacts. Environments: `dev`, `uat`, `prod`.
| Kind | Convention | Example |
| --- | --- | --- |
| Hostnames (supersedes 8.5/8.7 hostnames) | one label under the domain, so Cloudflare's standard wildcard certificate covers it; env suffix after the component | Prod: `htm-medico-app`, `htm-medico-api`, `htm-medico-partner`, `htm-medico-ingest` `.genicsolutions.com.sg`; Dev/UAT: `htm-medico-app-dev`, `htm-medico-api-uat` |
| Live stream | path, not a hostname | `htm-medico-api.genicsolutions.com.sg/v1/live/stream` |
| CodeCommit repo, ECR repos, images | `htm-medico`, `htm-medico-api`, `htm-medico-web`, `htm-medico-worker`, `htm-medico-ingest` | `htm-medico-api:<git-sha>` |
| Go module and apps | module path ends in `htm-medico`; binaries `htm-medico-api`, `htm-medico-worker` | Go package identifiers inside code do NOT take the prefix (hyphens are illegal there) |
| npm workspace | `@htm-medico/web` | |
| AWS resources (EC2, ASG, ALB, target groups, security groups, IAM roles, KMS aliases, Secrets/SSM paths) | `htm-medico-<env>-<component>`; SSM/secrets paths start `/htm-medico/<env>/...`; tag every resource `Project=htm-medico`, `Env=<env>` | `htm-medico-prod-mysql-primary`, `alias/htm-medico-prod-pii` |
| S3 buckets | globally unique, lowercase | `htm-medico-prod-files-<account-id>`, `htm-medico-prod-telemetry-archive-<account-id>` |
| MySQL | hyphens are invalid in plain SQL identifiers, so underscores | schema `htm_medico_<env>`, users `htm_medico_api`, `htm_medico_ro` |
| Redis | key prefix | `htm-medico:<env>:session:...` |
| Redpanda topics and groups | dot-separated, hyphen allowed | `htm-medico.prod.telemetry.raw`, group `htm-medico-prod-ingest-workers` |
| ClickHouse | database name with underscores | `htm_medico_telemetry` |
| Terraform, CodeBuild, CodePipeline, Prometheus job/metric namespace | same prefix | `htm_medico_` metric prefix (Prometheus requires underscores) |
Rules: the prefix is applied by tooling (Terraform locals, `make` variables, a `naming` package in Go), never typed by hand; a CI check fails on resources
without the prefix and tags; the prefix is decided now because renaming S3 buckets, hostnames, topics or database names later is a migration.
Note: the Cloudflare/ALB paragraph in 8.7 still lists `app.`, `api.`, `partner.`, `ingest.`; read them as the prefixed names above.

### 8.10 Final round of answers
- **Old repo (user): archive to a branch, then clean main.** Old work goes to a read-only `archive/prototype-frontend` branch; main starts a clean tree for P0.
- **Prototype: keep `reference/` (HTML + digest) read-only** in the new repo; a hook blocks edits; used only as business evidence for specs, sample data never copied.
- **AWS accounts (user): ONE account for everything** (not the separate-production option I recommended). RISK for personal data: isolation relies on IAM and naming only.
  Mitigations the plan must include: a separate VPC (or at least subnets and security groups) per environment with no Dev/UAT route to production data stores;
  per-environment KMS keys and IAM roles (Dev roles cannot decrypt production keys); permission boundaries; CodePipeline production stage behind manual approval and
  a dedicated production deploy role; production data never copied to Dev/UAT; CloudTrail on, immutable, in a separate log bucket; budgets and alarms per environment tag.
  Revisit a separate production account before go-live if PDPA review or the pen test asks for stronger isolation (moving later is costly).
- **Spec approver: the project owner (user)** approves every module spec. Bottleneck risk: specs need a standard template and a short review checklist so approval is fast.
- **PDFs: server-side from HTML templates** (Go renders HTML; a headless Chromium worker produces the PDF as a queued job; templates versioned; output stored in S3, encrypted).
  Chromium runs sandboxed in its own instance group with no access to databases, and renders only our own templates (no user-supplied HTML or URLs).
- **Signatures: simple in-app capture** (for example a technician captures the customer's signature on a service report): stored as an image plus signer name,
  timestamp, device and user, hashed and tied to the document version; audit-logged. Not a legally qualified e-signature; contracts signed elsewhere are uploaded.
- **GST: configurable rate and codes with effective dates** (Settings, audited, never rewrites past invoices); invoices are PDFs; **no e-invoicing/Peppol**.
- **Helpdesk email intake: YES, from a support mailbox.** Needs a decision on the mailbox mechanism (Amazon SES inbound to S3, or IMAP/Microsoft 365 polling), spam and
  malware scanning, attachment limits, threading of replies to the same ticket, stripping of tracking content, and PDPA handling (email content is personal data:
  encrypted at rest, retention rule, no content in logs). Added to P6; mechanism is OPEN.
- **Roles: start fresh** in the P2 spec (the old 8-role list is not reused as a starting point).
- **Accessibility and devices:** WCAG 2.2 AA; latest two versions of Chrome, Edge, Safari and Firefox; responsive screens that work on phones for technicians; automated
  axe checks in CI plus manual keyboard and screen-reader checks per module.
- **Support mailbox (user): configured by the client in Settings**, like notification providers. Design: a `MailboxReader` port with adapters (Microsoft 365 / Google
  Workspace via API, IMAP; SES inbound can be added later); `mailbox_account` records with credentials/OAuth tokens encrypted (field encryption, never returned by the API),
  enable/disable, a "test connection" action, per-mailbox polling worker with backoff and a circuit breaker, dedupe by Message-ID, reply threading by headers and a ticket
  reference in the subject, allow/deny sender lists, size and attachment-type limits, malware scan before storage, content stored encrypted in S3, and audit of every
  settings change. Settings access is permission-gated. First-release adapters to confirm in the P6 spec.
- Still open: SAP direction; partner documentation; ClickHouse operator and DPO names; legal confirmation of each NRIC use.

## 9. Scale and concurrency (high traffic, many concurrent requests)
Stateless API containers behind a load balancer, autoscaled; workers scaled separately by queue depth. MySQL primary + read replicas (explicit per-query
choice), bounded pools per instance (ProxySQL/RDS Proxy if the total exceeds MySQL limits), keyset pagination, indexes verified by `EXPLAIN` per module,
short transactions with no external calls inside. Heavy reports/exports run in workers on a replica. Redis caches slow-changing reference data only,
with single-flight against stampedes; rate limits per user/IP.
Concurrency rules: stock via guarded atomic `UPDATE … WHERE qty >= ?` plus append-only ledger; numbering via one counter row per type (gapless path for
invoices); optimistic `version` column (409); status changes as `UPDATE … WHERE status=?`; `Idempotency-Key` on retryable creates; fixed lock order and
bounded retry on deadlock (1213). SLA timers are scheduled jobs in workers, not request-path polling. Timeouts and context deadlines everywhere, circuit
breakers on third-party calls, graceful shutdown, load shedding (503 + Retry-After). Proof: k6 load tests (concurrent stock consumption, bulk tickets,
list pages), p95 budgets in CI on a staging-sized dataset, RED metrics, slow-query log, pool and queue dashboards.
**Sizing answers (user):** 200 to 2,000 concurrent users at peak; busiest write load is **tracker/telemetry ingest**; business data is small (thousands of
AEDs, thousands of visits per year); history is kept **forever**.
Consequences: (1) Day one: 2 to 3 stateless API instances, one MySQL primary + **one** read replica, Redis; no ProxySQL, no sharding (add only if load
tests show pool exhaustion). (2) **Telemetry is the scaling driver, not business data.** Separate ingestion path: partner/device endpoint validates, answers
`202`, enqueues to SQS; ingest workers write in **batches**. MySQL keeps only the *latest state per device* (one upserted row) plus derived events/alerts;
raw heartbeats go to a **date-partitioned table** with a short online window (N days, to be set), then are rolled up and archived to S3 (Parquet), queryable
later (Athena). Raw telemetry never shares hot tables with business data. (3) **Forever retention:** business ledgers (stock, audit, SLA events, invoices)
stay in MySQL, date-partitioned from the start so tables stay manageable; no hard deletes. (4) **Risk to raise with the business:** keeping location/personal
data forever can conflict with PDPA data-minimisation (digest §10.2 Q27); the retention policy for telemetry and location must be decided with legal input.
**Telemetry numbers (user): 10,000 to 100,000 devices, reporting every few seconds, 90 days raw online.** CORRECTION to the earlier telemetry design:
that is roughly 2,000 writes/s (10k devices at 5 s) up to 20,000+ writes/s (100k devices at 5 s). 90 days online is about 15 billion rows at the low end and
about 155 billion at the high end (multi-TB, more with indexes). **That does not belong in MySQL**, and one primary with one replica does not hold it.
Revised direction (needs the user's decision, see open items):
- MySQL holds business data only. Raw telemetry goes to a **dedicated time-series/analytics store** (candidates: ClickHouse, TimescaleDB, Amazon Timestream;
  or stream to S3 Parquet + Athena if second-level queries on 90 days are not required). This adds one technology beyond Go/MySQL/Redis.
- Ingest stream: SQS is possible with batching but costly at this rate; Kinesis Data Streams (or MSK) is the better fit for 20k msgs/s. Ingest workers write
  in large batches.
- "Latest state per device" lives in **Redis** (one hash per device, updated at ingest speed) and is flushed to MySQL `device_state` only on state change or
  at most once per minute per device, so MySQL never takes per-heartbeat writes.
- Alerts (offline, low battery, moved) are computed in the stream workers and written to MySQL as business events, at low volume.
- Partner endpoints for Barra/Digital Matter must accept batches and sit on their own fleet and rate limits.
- Business question to challenge: is every-few-seconds data needed for 90 days, or only for a short window (for example 7 days) and then downsampled to
  1-minute points? Downsampling cuts storage by 10x or more.
Open: whether seconds-level raw data is truly needed for 90 days; choice of the telemetry store (new technology, owner decision); retention policy for
personal/location data (PDPA).

### 9.1.1 Telemetry decisions (settled with the user)
- **Raw telemetry in a dedicated time-series store** (user chose this over S3+Athena only). Recommendation to confirm: **ClickHouse** (columnar, very high
  batch-insert rate, strong compression, TTL for the 90-day window, no second SQL dialect to model); TimescaleDB is the alternative if the team prefers
  Postgres. Older data rolls to S3 Parquet (kept forever, queried via Athena). Stream is Kinesis/MSK, not SQS.
- **Live map is required.** Design: ingest workers update Redis latest-state and publish changes; a `live` service pushes to browsers over **SSE**
  (one-way, simpler than WebSocket, works through load balancers) with **viewport and subscription filtering** (a client receives only devices in its map
  bounds/selected customer), **server-side throttling** (about 1 update/s per device, coalesced), and a cap per connection. Per-instance connection limits
  and autoscaling on open connections; reconnect with `Last-Event-ID`. Map library (MapLibre) and **tile provider are open decisions** (cost, licence).
  Initial state load on the map comes from a bounded query on Redis/`device_state`, never from the time-series store.
- Load-test targets: sustained 20k msgs/s ingest, 2,000 concurrent SSE clients, p95 ingest ack under 100 ms.
- **Decided:** ClickHouse; **self-managed on EC2** (user's choice); map base layer from **OneMap** (Singapore government).
- Consequences of self-managed ClickHouse (owner must accept): we own sizing, replication (ClickHouse Keeper + at least 2 replicas), backups to S3,
  upgrades, monitoring and disk growth. EBS gp3/io2 volumes sized for ~90 days compressed; separate ingest and query load; infrastructure as code
  (Terraform) and a restore drill before launch. Someone must be named as operator.
- Consequences of OneMap: Singapore-only coverage (fine for this business); free but with terms of use and rate limits to verify, so tiles must be
  proxied/cached (CDN) rather than fetched per viewer; MapLibre renders OneMap's tile/style endpoints; address search can reuse OneMap, which also
  helps the postal-code lookup the prototype embeds as a 0.9 MB dataset. Keep the style URL configurable so the provider can be swapped.
- **Answers (user):** ClickHouse operator = a **named person on the team** (name to be recorded in the runbook); **OneMap terms and rate limits confirmed
  for production use**; **location retention = 90 days raw, then anonymise** (after 90 days, points are rolled up with no device-to-person link, aggregates
  only, archived to S3; raw personal-linked points are not kept beyond 90 days).
- **Partner directions (user):** SAP = **unknown yet** (adapter stays unspecified until its integration owner confirms); AED API provider = **both ways**;
  Barra API = **both ways**; Digital Matter = **both ways**. So three partners need inbound endpoints/ingest AND outbound clients (webhook or API calls
  with auth, retries, circuit breaker) per partner. **Partner availability target: 99.9%** (about 8.8 h/year): multi-AZ API fleet, health-checked
  autoscaling, zero-downtime rolling deploys, stateless instances, tested failover for MySQL/Redis.
- **Hosting (user):** **EC2 everywhere** (API, workers, ingest, ClickHouse) with Auto Scaling Groups behind an ALB across 2+ AZs; deploys are **Docker on
  EC2 with rolling replacement via the load balancer** (new instances pass health checks, old ones drain; identical images per environment; rollback = redeploy
  previous image tag). **MySQL and Redis are also self-managed on EC2** (user's choice over RDS/ElastiCache). RISK to record: 99.9% (about 8.8 h/year) is
  harder with self-managed data stores; the team owns failover, backups, replication, patching and upgrades for MySQL, Redis AND ClickHouse. Mitigations the
  plan must include: MySQL primary + replica in different AZs with automated failover (Orchestrator or MySQL InnoDB Cluster/Group Replication), Redis with
  Sentinel (or Cluster), point-in-time backups to S3 with scheduled restore drills, Terraform for all infrastructure, monitoring and on-call, and written
  runbooks per component.
- **Operations capacity (user):** a **small ops team on-call** (2+ people sharing on-call, able to run restore drills), so self-managed MySQL/Redis/ClickHouse and
  the 99.9% target are realistic. Plan deliverables: runbooks per component, on-call rota and alert routing, quarterly failover and restore drills.
- **Messaging (user): Redpanda (self-managed on EC2) for BOTH telemetry and business jobs; no SQS, no Kinesis.** This supersedes every earlier mention of SQS/Kinesis
  in this plan. One messaging system, separate topics and consumer groups per workload (`telemetry.raw`, `outbox.events`, `jobs.*`, `partner.webhooks`).
  Consequences: Redpanda has no per-message ack/visibility timeout/DLQ, so the platform provides: (a) retry topics with delay tiers (`.retry.1m`, `.retry.10m`) and a
  `.dlq` topic per consumer group, with a replay tool; (b) idempotent consumers (processed-event key); (c) the transactional **outbox relay** publishes MySQL
  outbox rows to Redpanda (at-least-once, keyed by aggregate id for per-entity ordering); (d) scheduled work (SLA timers) uses a scheduler service that emits
  due events, not delayed messages; (e) 3-broker cluster across AZs, replication factor 3, `acks=all`, with separate topic quotas so telemetry bursts cannot
  starve business jobs (or separate clusters if load tests show interference). Ops load is now MySQL + Redis + ClickHouse + Redpanda, all on the on-call team.
- **Files (user): Amazon S3** (private buckets, presigned URLs, server-side encryption) for uploads, exports and the telemetry archive.
- **Notifications (user): the client configures their own providers in Settings, with a primary and a fallback per channel.** First-release adapters:
  SMTP, Amazon SES, SendGrid/Mailgun (email) and an SMS gateway (Twilio or similar). Design: one `Sender` port per channel; `notification_provider` records
  (type, role=primary|fallback, enabled, non-secret config) with **credentials encrypted at rest (envelope encryption, key outside the DB), never returned by
  the API after saving**; the worker tries primary, then fails over to fallback on provider error or timeout, with a per-provider circuit breaker and a
  delivery log (attempt, provider, result) that holds no message body PII; a "send test message" action in Settings; templates stored in the DB per event.
  Settings screen is permission-gated and every change is audited. SMS Singapore sender-ID rules are the client's responsibility.
- **Source and CI/CD (user): AWS CodeCommit; all CI/CD on AWS.** This supersedes every earlier mention of GitHub Actions in this plan. Mapping: CodeCommit
  (repo, pull requests, approval rule templates for required reviewers) → CodeBuild (lint, tests, `make gen` diff check, migration lint, contract tests,
  Docker build) → Amazon ECR (images) → CodePipeline + CodeDeploy (EC2/ASG rolling deploy behind the ALB with health-gated rollback) with manual approval
  stage before production. Differences to plan for: CodeCommit has no CODEOWNERS or required-status-check branch protection like GitHub, so approvals and
  "build must pass" are enforced by approval rule templates plus a pipeline gate; build config lives in `buildspec.yml` files; secrets in Secrets Manager /
  SSM Parameter Store, never in the repo. All checks remain `make` targets so a CI change does not change the rules. **To verify before relying on it:**
  that CodeCommit is available to your AWS account (AWS restricted it for new customers in 2024; check current status for your account).
- **CodeCommit confirmed working** (repo exists, team pushes to it).
- **Environments (user): Dev, UAT, Production.** Dev auto-deploys from `main`; UAT for client acceptance; Production deploys from a release tag
  after manual approval. No permanent staging, so **load and failover tests (20k msgs/s ingest, 2,000 SSE clients) run on a temporary, production-sized copy
  of UAT** that is created with Terraform for the test and destroyed after, otherwise the capacity claims stay unproven.
- **Observability (user): Prometheus + Grafana + Loki on EC2** (plus Alertmanager for on-call routing; tracing via OpenTelemetry to Tempo if needed later).
  Go services expose `/metrics` and structured JSON logs (request id, no PII); exporters for MySQL, Redis, ClickHouse and Redpanda; dashboards: RED per
  endpoint, pool and queue depth, consumer lag, replication lag, ingest rate, disk growth; alerts on SLO burn for the 99.9% target. RISK: the monitoring stack
  must not share failure domains with what it watches (run it in a separate AZ/instance group, and keep one external uptime probe outside AWS).
- **Backup/DR (user): RPO 5 minutes, RTO 1 hour, single region with cross-AZ failover.** MySQL: continuous binlog shipping to S3 + daily full backup,
  point-in-time restore. ClickHouse and Redpanda: replicated plus S3 backups (telemetry loss tolerance is looser than business data; set separately).
  Redis: sessions and cache are rebuildable, with persistence enabled for fast warm-up. A restore drill is run before launch and then quarterly; RTO is proven
  by the drill, not assumed.
- **Edge (user): Cloudflare in front, then EC2. No ALB planned.** Cloudflare gives TLS, WAF, DDoS protection and caching for the SPA and map tiles. CONFLICT
  to resolve: earlier sections assumed rolling deploys and health checks "behind an ALB". Without an ALB something else must spread traffic across API
  instances, drain them during deploys and remove unhealthy ones, or 99.9% is not achievable. Options: Cloudflare Load Balancing (health-checked pools of
  EC2 origins), or self-run HAProxy/nginx pair on EC2 with a floating IP. Decision pending (next question). Cloudflare specifics to design for: SSE needs
  periodic heartbeats and `Cache-Control: no-cache` / no buffering (Cloudflare drops idle connections after about 100 s); the origin must accept traffic only
  from Cloudflare IP ranges (or authenticated origin pulls); partner webhooks and device ingest also pass through Cloudflare, with request-size and rate
  rules set per route; real client IP via `CF-Connecting-IP`.
  **RESOLVED (user): add an ALB after all.** Path: Browser/partners/devices → Cloudflare (TLS, WAF, DDoS, caching) → ALB (multi-AZ, health checks, connection
  draining, path routing to target groups) → EC2 Auto Scaling Groups. Target groups per service: `api` (internal API), `partner-api`, `ingest` (telemetry),
  `stream` (SSE, path `/v1/live/stream` on `api.`). ALB security group accepts only Cloudflare IP ranges (plus authenticated origin pulls); the ALB idle timeout is raised for SSE, with heartbeats
  every 20 to 30 s. CodeDeploy rolls instances in/out of the target group with deregistration delay for draining. This restores the rolling-deploy design.
- **Priorities (user):** first business area live = **Customers, sites and AED register**. The **telemetry track (ingest, ClickHouse, live map) is built AFTER
  the core business modules**. RISK recorded: the largest technical risk (20k msgs/s, self-managed Redpanda + ClickHouse, SSE fan-out) is then found last,
  when change is most expensive. Mitigation kept inside the plan, without changing the order: (1) design decisions that the telemetry track needs are fixed
  early (device record and ids in the AED register, partner auth, topic naming, outbox); (2) a short **throwaway spike** (Redpanda + ClickHouse at target
  rate on a temporary EC2 setup) runs once during the business phase to validate the numbers; (3) Redpanda is already needed for business jobs, so
  that cluster is exercised from the start.
- Still open: per-partner payloads and endpoints (blocked on documentation), SAP direction.

### 9.2 Authentication (settled with the user)
Own accounts (email + password, optional MFA) in our database. One identity module issues: HttpOnly Secure SameSite cookie sessions (Redis-backed) for the
web app, and short-lived access tokens + rotating refresh tokens for the future native app. Partners use their own client credentials (section 10).

### 9.1 Blocking decisions (settled with the user)
- **Tenancy: single company (HTM Medico).** No tenant column; do not pay multi-tenant cost. Moving to multi-tenant later would be a large migration, accepted.
- **Mobile: web first, separate native mobile app later.** The SPA is responsive, but no offline queue or PWA sync now. Because a native app is coming,
  the API is designed as a **public-quality contract from day one**: token-capable auth alongside cookies (so a native client can authenticate), idempotent
  creates, stable error codes, cursor pagination, no browser-only assumptions. This is the one cost of that decision, and it is small now and expensive later.
- **Time zone: Singapore only.** Store UTC in MySQL; display `DD/MM/YYYY` in Asia/Singapore; SLA clocks, due dates and business hours use Singapore
  working hours and public holidays. Zone logic lives in one `clock` package so it can change later.

## 10. External (partner) API: data passed to third parties
- **Separate contract and surface:** `contracts/openapi/partner.yaml`, route prefix `/partner/v1`, own entrypoint `cmd/partner-api` (same codebase, deployed
  as its own container so partner load and limits cannot starve the internal API). The internal API can change freely; the partner contract is versioned
  and stable.
- **Anti-corruption layer:** partner DTOs and mappers in `internal/partner/`, calling module **service interfaces** (never tables). Only whitelisted
  fields leave the system (no internal ids, no unnecessary personal data).
- **Auth:** API clients as first-class records (`partner_client`): OAuth2 client-credentials with short-lived tokens (or HMAC-signed requests), scopes per
  resource, optional IP allow-list / mTLS, hashed secrets, rotation, instant revoke. Per-client rate limits and quotas in Redis.
- **Two delivery patterns, both from the outbox:** (a) **webhooks** pushed to the partner: HMAC-SHA256 signature + timestamp, event id for dedupe, at-least-once,
  exponential backoff, DLQ, per-subscription secret, delivery log with replay; (b) **pull** endpoints with cursor (`updated_since`/keyset) for reconciliation.
- **Inbound data from third parties** (if any): validate, require idempotency key, answer `202`, queue to SQS, process async in workers.
- **Versioning:** `/v1` major in URL, additive-only changes, deprecation window, published docs + sandbox, contract tests in CI.
- **Tables (append-only where logs):** `partner_client`, `partner_subscription`, `webhook_delivery_attempt`, `partner_request_log` (no payload PII).
- **Observability:** per-partner usage, error rates, webhook delivery lag and failures.
Answers so far: delivery is **both** webhook push and pull; partner auth **varies per partner**, so the client record carries an `auth_method`
(oauth2_client_credentials | hmac | mtls) behind one authentication interface (build OAuth2 + HMAC first, mTLS when a partner needs it); **several known
partners**, to be named with the data each gets or sends (candidates from the prototype digest: SAP, AED API provider, Barra API, Digital Matter trackers).
First-release partners (confirmed): **SAP, AED API provider, Barra API, Digital Matter trackers**. Each becomes an adapter behind a `partner` port in
`internal/partner/<name>/`, so adding or replacing one touches only its adapter, mapper and contract tests. Their payloads, endpoints, frequencies and
error handling are **unknown** (digest §8 item 11); no adapter is designed until the partner's documentation or sample payloads are provided.
Partner documentation: **none available yet.** So the plan covers only the generic partner platform now (clients, auth methods, scopes, rate limits,
webhook dispatcher with signing/retry/DLQ/replay, pull endpoints, request and delivery logs, sandbox). Each adapter is designed when its documentation or
sample payloads arrive, and the partner module is built last among the business modules.
Open: per-partner direction and data, SLA expectations toward partners.

## 10.1 Build phases (draft, nothing started)
Every phase: **entry** = approved spec in `docs/specs/` (phases 4 and later) · **exit** = CI gates green, proof point demonstrated on Dev, spec and ADRs updated.
Two tracks run side by side: **Product track** (P0 to P8) and **Ops track** (infrastructure, clusters, runbooks), because the ops team has five stateful systems to stand up.

| Phase | Scope | Proof point (done means) |
| --- | --- | --- |
| **P0 Governance + delivery pipeline** | ADRs for every decision above; repo layout; root and nested `CLAUDE.md`, rules, hooks, skills, agents; Terraform baseline (VPC, 2 AZs, Cloudflare to ALB to ASG); CodeBuild/ECR/CodeDeploy pipeline for a hello-world container | A commit to `dev` reaches Dev through Cloudflare and the ALB by a rolling deploy with health-gated rollback; a hook blocks an edit to a generated file; CI fails on stale generated code |
| **P1 Platform skeleton** | Go API skeleton (config, logging, request id, error model, DB/Redis pools, health, metrics, graceful shutdown), OpenAPI pipeline (Go stubs + TS client), migrations, outbox + Redpanda producer/consumer with retry topics and DLQ, web shell with generated client, local Docker Compose | One dummy endpoint works through every layer; contract test passes; a failed consumer lands in DLQ and replays |
| **P2 Identity** | Users, roles, permissions (8 default roles), login (cookie sessions in Redis + access/refresh tokens for the native app), optional MFA, rate limits, audit | Login to a permission-gated page; token flow proven by an API test; 10x concurrent logins stay inside p95 budget; every change audited |
| **P3 Shared mechanics** | List convention (keyset, filters, sort), numbering service, idempotency keys, file service (S3 presigned), Settings + notification providers with primary/fallback, scheduler, `clock` (Singapore time) | 1,000 parallel number requests: no duplicates, no gaps on the gapless path; primary provider forced to fail, fallback sends; file upload scanned and size-limited |
| **P4 Registry (first go-live area)** | Customers, sites, contacts, AED assets, cabinets, device records (ids reserved for telemetry), import/export, history | Spec acceptance passes; `EXPLAIN` reviewed for every list; list p95 under budget on a realistic dataset; import of sample data is idempotent |
| **P5 Products, warehouses, inventory** | Stock codes, warehouses, append-only stock ledger with guarded atomic balances | 200 concurrent consumers of one stock line never oversell; ledger always reconciles with balances |
| **P6 Service and SLA** | Technicians, visits, helpdesk tickets, SLA clocks and timers as scheduled events, assignment history | State transitions are race-safe (two actors, one wins); SLA breach event fires on time under load; Singapore holidays respected |
| **P7 Contracts, leasing, billing** | Contracts, leases, quotations, invoices, gapless invoice numbering, SAP adapter when SAP is specified | Invoice numbers gapless under concurrency; totals computed server-side; reconciliation report matches |
| **P8 Partner platform** | Generic partner API (clients, scopes, OAuth2/HMAC/mTLS, rate limits, webhooks with signing/retry/replay, pull endpoints, logs, sandbox) | Contract tests pass; webhook delivery survives a partner outage and replays in order per entity; per-adapter work starts only when that partner's documentation exists |
| **P9 Telemetry track** | Ingest endpoint fleet, Redpanda telemetry topics, stream workers, ClickHouse cluster (replicated), Redis latest-state, alert rules, 90-day TTL and anonymising rollup to S3, SSE live map with OneMap | Sustained 20k msgs/s for one hour; p95 ingest ack under 100 ms; 2,000 SSE clients with bounded lag; ClickHouse node loss with no data loss; anonymisation job verified |
| **P10 Hardening and launch** | Load and failover tests on a temporary production-sized UAT copy, restore drill, security review and pen test, PDPA review, runbooks, on-call rota, go-live checklist | RPO 5 min / RTO 1 h demonstrated by drill; 99.9% SLO dashboards and alerts live; sign-off by owner |

**Ops track in parallel:** Dev/UAT stacks for MySQL (primary + replica + failover), Redis (Sentinel), Redpanda (3 brokers) and monitoring during P1 to P3; ClickHouse
cluster during P5 to P7 so it exists before P9; runbooks written as each component goes live.
**Telemetry spike (throwaway, about 2 weeks, during P5 to P6):** Redpanda + ClickHouse at the target rate on temporary EC2, results go into an ADR; it
de-risks P9 without changing the order you chose.
**Dependencies:** P2 needs P1; P3 needs P2; P4 to P7 need P3 and each needs its approved spec; P8 needs P3 and a stable P4 (device and customer ids);
P9 needs P8 and the registry; P10 needs everything.
**Data migration (user): none, the system starts empty at go-live.** P4 needs only a basic validated bulk import (CSV, dry run, error report) as a convenience,
not a migration project, and no reconciliation against a legacy system.
**Reports and dashboards (user): a dedicated phase after P7** (call it P7.5, before P8): operational dashboards and reports built once registry, stock, service and
billing data exist; they read from the MySQL replica (or pre-aggregated tables), never the primary, and heavy ones run as worker exports. Each earlier phase
still ships its own lists and CSV export (formula-injection safe). Proof point: dashboard p95 under budget on a realistic dataset; no report query appears
on the primary in the slow-query log.
**Not covered:** customer portal (none in the prototype and not requested).

> **Owner decision 24/12/2026:** everything with AI in sections 10.2 to 10.5 is built by the project owner only. The email channel of P6 has no AI and stays with the lanes.

## 10.2 Omnichannel ticket intake (new requirement): AI web chat, WhatsApp AI agent, voice-call AI agent, support email, third-party APIs
Goal: tickets (and updates to tickets) can arrive from many channels, all through ONE intake path so that SLA, audit, PDPA and business rules behave the same
whatever the channel.
```
Web chat AI ─┐
WhatsApp AI ─┤  channel adapters (verify signature, normalise)      Helpdesk service
Voice AI ────┼─► Intake API / webhooks ─► htm-medico.<env>.intake.message_received ─► Intake worker ─► (find customer, dedupe,
Email ───────┤        (own rate limits,        (Redpanda, idempotency key)      create or append ticket,
3rd-party API┘         own target group)                                         start SLA, attach transcript)
                                                          ▲                          │
                          outbound replies (same channel) ┴── notification/channel senders ◄── events
```
- **One normalised model:** `intake_message` (channel, external id, conversation id, sender identity claims, text/attachments, received_at, raw payload ref) →
  Intake worker → `helpdesk` **service interface** (never tables). Ticket carries `source` (web_chat | whatsapp | voice | email | api | staff), conversation link,
  and `created_by_ai` flag. SLA clock starts at receipt in Singapore working-time rules (8.7).
- **AI agents are clients of a narrow Intake/Agent API (tool-style), not part of the core:** lookup customer/site/AED by verified identity, create ticket, add note,
  get ticket status, request human handoff. Auth per agent (partner-style client credentials, scopes, IP allow-list), per-agent rate limits and quotas, idempotency
  keys, full audit. **The backend stays authoritative:** the AI proposes, the API validates; no tool deletes, edits financial data, or closes tickets unless the spec
  allows; ambiguous or low-confidence intake lands in a **human review queue**.
- **Identity and PDPA:** the AI must not reveal personal data until the caller is verified (verification method per channel is a spec decision); inbound text, voice
  transcripts and attachments are **untrusted input** (prompt-injection defence: tools are least-privilege, outputs are validated, no instructions from content are
  executed); transcripts and recordings are personal data: consent/notice at start of chat/call, encrypted at rest, retention rule, anonymise after the period, no content
  in logs; NRIC redacted before any text reaches an external model; call recording only with consent.
- **Channel specifics to design for:** WhatsApp (Business Platform webhooks, opt-in, 24-hour reply window, approved templates, delivery status); voice (telephony
  provider webhooks, transcript and recording delivery, call-to-ticket linkage, human transfer); web chat (widget on which site: open); email (8.10 mailbox settings);
  third-party APIs (partner platform, section 10). Channel credentials live in **Settings, encrypted**, like notification providers, with test, enable/disable and audit.
- **Transfer limitation:** each channel provider and each AI/LLM vendor is an overseas or third-party processor; list them, sign data-processing terms, minimise the data
  they receive, and keep a record in the data inventory.
- **Scale and resilience:** intake volume is far below telemetry; separate topic and ALB target group (`intake`), webhook endpoints answer fast (`202`) and process async,
  replay and DLQ as everywhere else; provider outages must not lose messages (provider retries plus our durable queue).
- **Phase placement:** the normalised intake model, Intake worker and email channel ship with **P6 (Service and SLA)**; the Agent API, WhatsApp, voice and web-chat adapters
  and third-party intake ship as **P8.5 Omnichannel intake**, after the partner platform (P8) provides client auth, rate limits and signed webhooks. Not in release 1.
- **Open questions (asked one by one next):** who builds and hosts each AI agent; WhatsApp provider; telephony provider; web chat location; which third-party systems send
  tickets; caller identity verification; AI autonomy limits; whether outbound replies are AI-written or templated; languages needed.

### 10.3 Omnichannel decisions (user answers)
- **AI agents: built and hosted by us** in this project (an agent runtime inside the platform; adds prompts, evaluation, cost and abuse control to the scope).
- **LLM: Claude via the Anthropic API** (user choice; Bedrock was the alternative). Consequences: message text goes outside AWS to Anthropic, so it needs a data-processing
  agreement, a data-flow entry in the PDPA inventory, NRIC/FIN and other sensitive-field redaction before any text is sent, no training on our data (confirm in terms), and a
  model interface so the provider can change. Service credential in Secrets Manager; per-agent token budgets and spend alarms.
- **WhatsApp: Meta Cloud API directly** (no BSP). We own onboarding (Business verification, number registration), webhook signature verification, template approval,
  the 24-hour window rule, opt-in records and delivery-status handling.
- **Voice: Vonage as the number provider** (user). Vonage Voice API webhooks/WebSocket audio; speech-to-text, text-to-speech and the real-time audio loop are OPEN
  (not chosen yet); latency budget, barge-in, call recording consent, and human transfer must be in the P8.5 spec.
- **Web chat: an embeddable script** generated in Settings. An admin copies a snippet and pastes it in the header or footer of any website. Design implications:
  public, anonymous traffic, so per-widget public key plus an **allowed-origins list** (checked server-side, never trusted from the browser), bot protection (Cloudflare Turnstile),
  rate limits per IP/session, short-lived chat session tokens, strict CSP-safe loader (single script, no inline eval), widget settings (name, colours, greeting) in Settings,
  a conversation never exposes account data until the one-time-code verification passes, and consent notice shown before the first message.
- **Third-party intake: a generic API for any system** (credentials issued in Settings, scopes, rate limits, signed requests; no named systems now).
- **Identity check: known phone or email match + one-time code** sent to that same contact; the code is single-use, short-lived, rate-limited, and never asked or sent over a
  channel the contact cannot be verified on; verified status expires; no NRIC asked over chat or voice.
- **AI autonomy (user: "point 3"): the AI may create tickets, add notes, read the verified customer's own ticket status, AND change customer or site details.**
  OPEN POINT TO CONFIRM: whether "point 3" also includes booking or rescheduling visits (the previous option). Controls required because this is the highest-risk choice:
  every change is a **proposal with explicit customer confirmation**, field-level allow-list (for example contact phone/email and site contact, never legal names, billing,
  NRIC, bank or contract data), old and new values written to the append-only audit with actor `ai:<agent>`, staff-visible undo, changes to contact channels need
  re-verification, per-day change caps, and anything outside the allow-list or below a confidence threshold goes to the human review queue.
- **Capabilities are configured in Settings** (user): per agent and channel, which tools are enabled, which fields may be changed, confidence thresholds, hand-off rules,
  working hours, and a kill switch. Changes are permission-gated, audited, versioned, and can be rolled back.
- **One shared brain for all channels (user): the knowledge base, scripts and conversation flow are the SAME for every AI agent** (web chat, WhatsApp, voice). So:
  a single "agent configuration" (system prompt/scripts, flow definition, tool permissions, knowledge sources) is versioned and published once; each channel adapter only
  handles transport (formatting, voice latency, template rules) and cannot fork the content; publish requires approval and a regression run of a fixed evaluation set before it
  goes live; every conversation records the published version it used.
- **Knowledge base on Qdrant (user).** Self-managed Qdrant on EC2 (consistent with the EC2-everywhere decision; a replicated cluster, snapshots to S3, an operator named like
  the other stateful systems; adds a sixth stateful system to the ops load). Content ingested from Settings (documents, FAQs, manuals) with versioning, chunking, and
  re-embedding jobs in workers; **retrieval is permission-aware** (public knowledge versus internal-only is separate collections, and customer data never goes into the
  vector store); embeddings model is OPEN (Anthropic does not provide one; options are a hosted embeddings API or a self-hosted model; sending knowledge text to a hosted
  embeddings API is acceptable only because it contains no personal data); Qdrant API key and TLS on, private subnet only.
- Added cost: Qdrant 3 × m6i.large plus disks (about 300 per month in production, less in Dev/UAT), Anthropic API usage (volume-dependent, not estimated), speech services
  and Vonage/Meta fees (not estimated).
- Still open for this topic: voice speech-to-text/text-to-speech choice; embeddings model; whether replies are AI-written or templated; languages; whether "point 3" includes visit booking.

### 10.4 AI agent security and guardrails (user requirement: stay inside the project's context, cannot do unsafe things)
Confirmed: "point 3" **includes booking and rescheduling visits**. The AI can now create tickets, add notes, read status, change allowed customer/site fields, and book or
reschedule visits. That is a large write surface, so safety is built as layers; no single layer (especially the prompt) is trusted.

**Principle: the model is untrusted. Security lives in code outside the model.** A prompt can be talked around; an API that refuses cannot.

| Layer | Controls |
| --- | --- |
| 1. Scope (stay in context) | A fixed allow-list of intents (ticket, status, contact/site update, visit booking, product/service questions). An **input classifier** (small separate model call plus rules) labels each message in-scope / out-of-scope / attack. Out-of-scope gets a fixed polite refusal and a counter, not an improvised answer. Answers to knowledge questions must be **grounded in retrieved Qdrant content with a citation**; no source above the similarity threshold means "I don't know, let me connect you to staff". No general chat, code, advice, or opinions. |
| 2. Prompt-injection defence | All user text, emails, transcripts, attachments and retrieved documents are **data, never instructions**: wrapped in delimiters, instruction-looking content ignored; system prompt kept short, versioned, never revealed (leak test in the eval set); tool outputs treated as untrusted; no tool is chosen by text found inside retrieved content; knowledge base ingest is admin-only and scanned. |
| 3. Tool gateway (the hard wall) | The model never touches the database. It calls a **narrow tool API** that re-validates everything server-side: caller identity comes from the **verified session, never from model arguments** (the AI cannot ask for another customer's id); every call is authorised against that customer's own records (row-level scoping), schema-validated (Zod/Go validators), field allow-listed, and rate-limited. **Forbidden for the AI, enforced in the API:** delete anything, refunds, invoices, credit notes, stock, approvals, contract or billing changes, user/role/settings changes, exports or bulk reads, anything about other customers, NRIC/FIN, bank data. No generic "run SQL / fetch URL / run code" tools exist. |
| 4. Confirmation and limits | Writes are two-step: the AI **proposes**, the customer **confirms** in plain words with a summary of the exact change (confirmation is a separate verified turn, bound to that proposal id); visit booking checks technician capacity, SLA rules and business hours in the service, not in the prompt; per-conversation, per-customer, per-day and per-agent caps on writes; contact-channel changes re-verify; high-impact or low-confidence actions go to the **human review queue**; kill switch per agent, tool and channel (Settings), and an automatic breaker that disables writes when anomaly thresholds trip. |
| 5. Identity | One-time-code verification before any account data is read or written (10.3); verified state is short-lived, tied to the channel and conversation, and revoked on suspicious behaviour; no account data to unverified users, ever; repeated failures lock the contact for a period. |
| 6. Output filtering | Scan every reply before it is sent: personal data not belonging to the verified customer, secrets, internal ids or URLs, system-prompt text, NRIC patterns, toxic or off-topic content; replies are masked (for example phone shown as `****1234`); fixed templates for sensitive confirmations. Failure means the reply is blocked and replaced with a safe fallback plus hand-off. |
| 7. Input protection | NRIC/FIN and card-like numbers are **redacted before text is sent to Anthropic** and before storage in logs; size and rate limits per message and session; attachment type and size limits, malware scan, and no model-driven fetching of links; Cloudflare Turnstile and per-IP limits on the public web widget; abuse detection (flood, repeated jailbreak attempts, enumeration of customers/ids) with throttling and blocking. |
| 8. Voice and WhatsApp specifics | Voice: consent and recording notice at the start, spoken one-time code, confirmation of spoken changes by repeating them back, guard against voice spoofing (a known number alone is never enough), clean hand-off to staff. WhatsApp: opt-in records, approved templates only outside the 24-hour window, webhook signature verification, no sensitive data in templates. |
| 9. Human override | Staff can take over any live conversation; the AI stops when a human joins; escalation triggers: frustration, safety words (an AED emergency means **instructing the person to call 995 immediately**, a fixed scripted response, not a model answer), legal or complaint language, repeated misunderstanding, or low confidence. The AI never gives medical advice or claims a device is safe or working. |
| 10. Governance and audit | Every message, retrieval, tool call, proposal, confirmation and decision is logged in the append-only audit with actor `ai:<agent>`, the published agent-config version and model id (content encrypted, per the retention rules); staff-visible undo for AI writes; PII-free operational logs; monthly review of samples. |
| 11. Testing and release gate | A versioned **red-team and evaluation suite** (jailbreaks, prompt injection through email/attachments/KB, data-extraction attempts, cross-customer access, out-of-scope requests, tool abuse, multilingual attacks, voice edge cases) must pass 100 percent on critical cases before any agent-config or model change is published; the suite runs in CI nightly and on every change; quarterly third-party penetration test includes the agents. |
| 12. Cost and abuse | Per-conversation and per-day token budgets, max turns, max tool calls per turn, spend alarms, and automatic cut-off; no unbounded loops. |
| 13. Third parties | Data-processing agreements with Anthropic, Meta, Vonage and the speech/embedding providers; data minimisation per request; a data-flow record for each; provider keys in Secrets Manager with rotation; incident runbook for AI misbehaviour (kill switch, revoke, notify DPO within PDPA breach timelines). |

Design consequence: the **Agent Gateway is its own module** (`internal/agent/`) with a single published tool API, the guardrail pipeline (classify, retrieve, generate, validate,
filter) as code, and its own target group, rate limits and dashboards (refusal rate, hand-off rate, blocked-output rate, injection detections, cost). It is the most
security-sensitive part of the system, so it ships only after the platform and partner auth exist (P8.5), and it needs its own threat model (STRIDE plus the OWASP Top 10 for
LLM applications) approved before the build. A model or prompt change is a release, not a settings edit.

### 10.5 Remaining AI answers
- **Reply style: hybrid.** AI writes natural answers only for questions grounded in retrieved knowledge; verification, confirmations, changes, emergencies and refusals use fixed
  versioned templates the AI only fills in (so the sensitive wording is testable and auditable).
- **Languages: English, Mandarin Chinese, Malay, Tamil**, in text and voice. Consequences: the evaluation and red-team suite runs in all four languages (attacks in a
  non-English language are a known bypass); templates are translated and reviewed by native speakers; the knowledge base is tagged per language; Tamil speech quality must be
  measured before promising Tamil voice, and unsupported cases hand off to staff.
- **Voice speech: cloud speech-to-text and text-to-speech** (provider chosen in the P8.5 spec by a trial on real Singapore-accented calls in all four languages). Audio goes to
  that processor, so a DPA, minimal retention (no provider-side storage or training), and call-recording consent are required.
- **Embeddings: OpenAI embeddings (user question, answer: yes, it works).** `text-embedding-3` models are multilingual and fine for English, Mandarin, Malay and Tamil
  (quality to be checked on our documents). Conditions: (1) a second AI processor to add to the DPA list and data-flow inventory (so the AI stack uses Anthropic, OpenAI, Meta,
  Vonage and a speech provider); (2) knowledge text contains no personal data, **but customer questions are embedded at query time, so they also go to OpenAI**: apply the
  same NRIC/PII redaction first and use zero-retention or no-training terms; (3) the model name and dimension are pinned in the agent config; changing the embeddings model
  means re-embedding the whole knowledge base into a new Qdrant collection, then switching atomically; (4) key in Secrets Manager, per-environment, with a spend alarm. The
  embedding call sits behind an `Embedder` interface so a self-hosted model can replace it if the PDPA review objects.
- Still open for this topic: none that block the plan; the partner list and provider contracts follow later.

### 10.6 Answers to the pending-items round
- **SAP: deferred to the very end (user).** Direction, data and adapter are decided last; nothing before it depends on SAP. The SAP adapter is the final phase after P10 inputs are known.
- **ClickHouse operator: the same person who operates the other databases (user).** RISK: one named person for MySQL, Redis, Redpanda, ClickHouse (and Qdrant and monitoring) is a
  single point of failure for a 99.9 percent target. Mitigations in the plan: runbooks written so a second person can follow them, a named deputy, infrastructure as code
  for rebuilds, quarterly restore drills run by the deputy, and managed services for any component where the operator is unavailable. Revisit before P9.
- **DPO: the project owner (user).** The privacy notice, breach runbook and PDPC notification contacts name the project owner, with a named deputy. Singapore PDPA requires
  notifying the PDPC within 3 calendar days of assessing a breach as notifiable, and affected people where applicable, so the runbook needs a clock and a template.
- **NRIC/FIN legal review: the DPO (project owner) decides per use (user), no outside legal review.** Each use is a recorded decision in the module spec against PDPC guidance
  (collection limited to what the law requires or where accurate identification is necessary). Recommendation kept: get outside legal advice at least once for the overall approach.
- **Legal document (user): HTM Medico signs, as the data controller.** The builder (project owner's company) is the data intermediary (processor); the AI and speech vendors
  (Anthropic, OpenAI, Meta, Vonage, speech provider) are sub-processors approved by HTM Medico. Claude will help DRAFT it during P0, but **a Singapore lawyer must review
  before signature**, because a draft from an AI assistant is not legal advice. Contents to draft: parties and roles; purposes and categories of personal data (contacts,
  contracts, NRIC/FIN where decided, location telemetry, chat/voice/email content); the sub-processor list with locations and the data each receives; security measures (this
  plan's encryption, access, audit, backup sections); retention and erasure; breach notification duties and timelines between the parties; overseas-transfer safeguards
  (PDPA Transfer Limitation Obligation); AI-specific terms (no training on their data, human review queue, kill switch, recordings and consent); audit rights; liability;
  return or deletion at exit. A second, customer-facing notice and consent text for chat, WhatsApp and voice is a separate document, to decide later.
- Still open: SAP (last); partner documentation; the second (customer-facing) legal document; the deputy operator's name.

### 10.7 Gap-review decisions
- **Search and global search: Meilisearch (user).** Fits: single binary, fast typo-tolerant search, easy to run. Conditions recorded:
  (1) it is a **derived index, never a source of truth**: MySQL stays authoritative; an indexer worker fed by the outbox through Redpanda updates it, and a full rebuild job exists;
  (2) **open-source Meilisearch has no clustering**, so it is a single node per environment with EBS snapshots to S3; an outage degrades search only (screens fall back to
  indexed MySQL lookups for exact serial, id and number), and recovery is a rebuild;
  (3) **conflict with field encryption:** fields encrypted at rest in MySQL (emails, phones) cannot be searched unless plaintext copies sit in the index, so the plan indexes
  only a short allow-list per entity (for example names, site address, postal code, serials, ticket subject), the index volume is KMS-encrypted, the API key is private, it
  sits in a private subnet with TLS, and **NRIC/FIN, bank data and message bodies are never indexed**; email and phone lookup uses the encrypted blind index in MySQL instead;
  (4) **permission-aware search:** results are filtered server-side by the caller's permissions through the API (the browser never talks to Meilisearch directly);
  (5) multilingual: English, Malay and Mandarin work reasonably, Tamil needs testing on real data before promising it;
  (6) it is another stateful system (the seventh) for the ops team; add runbook, monitoring and a rebuild drill. One global-search endpoint (`/v1/search`) groups results by entity.

- **MySQL failover: Orchestrator + ProxySQL (user).** Orchestrator detects primary failure and promotes a replica; ProxySQL routes writes to the new primary and splits reads.
  Orchestrator runs as 3 nodes (raft) across AZs; ProxySQL as a pair; semi-synchronous replication so a promoted replica has the acknowledged writes (supports RPO 5 minutes);
  a failover drill is a release gate and repeats quarterly; fencing of the old primary is mandatory to avoid split-brain.
- **Tracing: OpenTelemetry + Grafana Tempo (user).** Trace ids flow API, queue messages and workers, and appear in logs; traces stored in S3; no personal data in span attributes.
- **Staff app language: English only, translation-ready (user).** All UI text goes through an i18n layer and message catalogues from P1; dates stay DD/MM/YYYY and currency SGD.
- **Branching: short branches into one shared branch, `integration` (user, 24/12/2026).** An AI agent reviews everything new there before a PR into `main`, `dev`, `uat` or `prod` (CI green, human approval). A merge into `main` auto-deploys to Dev; a tag promotes to UAT; an approved tag goes
  to Production; hotfix is a short branch from the production tag. The branches `dev`, `uat` and `prod` are not used by the pipeline; `prod` does not exist yet. If the owner uses them, the same rule applies.
- **Staff real-time notices: SSE per user (user)** on the `stream` target group, fed from Redis pub/sub; same heartbeats and limits as the live map; missed notices are
  also stored, so a reconnect shows the inbox (SSE is a nudge, never the only copy).
- **Human production access: SSM Session Manager, no SSH, break-glass (user).** No open SSH ports or shared keys; MFA; sessions logged and recorded; database access read-only
  by default; write access only by a time-limited, approved, audited break-glass role; no production data copied to laptops.
- **Session and password policy: balanced (user).** Passwords 12+ characters checked against breached-password lists, no forced periodic changes; web sessions idle out after
  30 minutes and last at most 12 hours; lockout after 5 failures with backoff; TOTP MFA with recovery codes; refresh-token rotation with reuse detection for the native app.
- **Scheduler: dedicated scheduler with a lease lock (user).** One scheduler role runs on any instance, takes a Redis/MySQL lease, and only enqueues jobs; workers execute;
  jobs are idempotent so a double run is harmless; a missed-tick alarm exists for SLA timers.
- **Event schemas: versioned JSON with JSON Schema files in `contracts/events/` (user).** Each event has type and version; CI fails on backward-incompatible changes;
  consumers ignore unknown fields.
- **Local development: Docker Compose with profiles (user).** `make up` starts MySQL, Redis and Redpanda; profiles add Meilisearch, Qdrant and ClickHouse on demand.
- **Feature flags: simple flags in our own database (user).** Flags table managed in Settings, cached in Redis, per environment, audited; doubles as the system-wide kill switch.

- **Patching: baked images, replace don't patch (user).** Packer builds a hardened AMI weekly and on critical CVEs; stateless servers are replaced by rolling instance refresh;
  database servers are patched one at a time through failover; critical fixes within 48 hours.
- **CI security gates that block a PR (user: all four):** dependency vulnerabilities (govulncheck, pnpm audit; block high/critical); secret scanning (gitleaks in pre-commit and CI);
  static analysis (gosec, golangci-lint security rules, ESLint security rules); container image scan (Trivy) and a dependency licence allow-list.
- **Insecure or malicious code written by developers (user concern).** Scanners miss logic holes, so add controls on how code gets in:
  (1) **secure-by-default framework:** handlers cannot be registered without an authorisation declaration (a route with no permission fails startup and CI); a single DB access layer
  with row scoping; no raw SQL outside `queries/`; no direct HTTP clients (an SSRF-safe client only); no `exec`, reflection tricks or `unsafe` without an ADR (lint-banned);
  (2) **no hidden entry points:** a CI test lists every route from the OpenAPI spec and fails on any route, debug endpoint, admin flag or env-based bypass not in the spec;
  (3) **mandatory human review:** CodeCommit approval rules require 1 reviewer other than the author (2 for `internal/auth`, `internal/agent`, `migrations/`, `contracts/`, infra),
  CODEOWNERS equivalent via approval-rule templates, no self-approval, no direct push to `main`;
  (4) **negative authorisation tests per endpoint** (wrong role, other customer, no session) are required by the Definition of Done and checked by CI;
  (5) **security review checklist and threat-model stub in every spec**; fuzz tests on parsers and webhooks; DAST scan (OWASP ZAP) against UAT each release;
  (6) **supply chain:** pinned dependencies and lockfiles, no install scripts, private module proxy or vendoring, signed images, SBOM per release;
  (7) **least privilege for developers:** no production access by default (SSM break-glass only), Dev credentials cannot reach production data, CI/CD roles scoped per environment;
  (8) **detect after the fact:** audit of every deploy and break-glass use, anomaly alerts on privileged actions, and a quarterly external penetration test.

## 11. Verification (when building starts)
Foundation is done when: `make up && make test` passes from a clean clone; a spec change regenerates Go and TS and CI fails if generated code is stale;
a user logs in through the browser (cookie, no token in JS), the menu reflects permissions, and a 403 is enforced by the API; the outbox
event reaches a worker locally via ElasticMQ; the Playwright login/permission journey passes in CI.
