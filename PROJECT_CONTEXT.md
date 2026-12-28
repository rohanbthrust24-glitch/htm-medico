# HTM Medico: project context

The main knowledge document for developers and AI coding agents who are new to this repository.
It describes the repository as it was on **28/12/2026**, on branch `main`, which was then at the same commit as `integration` (`03b106d`).

**How to read the labels.** Each important statement says where it comes from:

| Label | Meaning |
| --- | --- |
| **[CODE]** | Checked in source code, migrations, configuration or the contract in this repository |
| **[DOC]** | Taken from project documentation (plan, spec, ADR, runbook); not checked against code |
| **[INFERENCE]** | A reasonable conclusion from the evidence; not stated anywhere |
| **[PLANNED]** | Planned or specified, not built |
| **[UNKNOWN]** | Could not be established from the repository |

**Authority.** This file is a summary. When it disagrees with a source, the source wins:
`docs/plan/PROGRESS.md` (status), `docs/plan/MASTER-PLAN.md` §0 (plan), `docs/specs/*.md` (business rules),
`contracts/openapi/api.yaml` (API), `apps/api/migrations/` (schema), `CLAUDE.md` and `.claude/rules/` (rules of work).
If you change one of them in a way that makes this file wrong, update this file in the same branch.

---

## Contents
1. [Project overview](#1-project-overview)
2. [Business purpose and use cases](#2-business-purpose-and-use-cases)
3. [Target users and stakeholders](#3-target-users-and-stakeholders)
4. [Business modules and workflows](#4-business-modules-and-workflows)
5. [System architecture](#5-system-architecture)
6. [Backend architecture (Go)](#6-backend-architecture-go)
7. [Frontend architecture (React)](#7-frontend-architecture-react)
8. [Database architecture](#8-database-architecture)
9. [Entity relationships](#9-entity-relationships)
10. [API architecture](#10-api-architecture)
11. [Authentication and authorisation](#11-authentication-and-authorisation)
12. [Security considerations](#12-security-considerations)
13. [External integrations](#13-external-integrations)
14. [Infrastructure and deployment](#14-infrastructure-and-deployment)
15. [Project directory structure](#15-project-directory-structure)
16. [Development setup](#16-development-setup)
17. [Build and run commands](#17-build-and-run-commands)
18. [Testing strategy](#18-testing-strategy)
19. [Coding standards](#19-coding-standards)
20. [Multi-developer collaboration guidelines](#20-multi-developer-collaboration-guidelines)
21. [Current implementation status](#21-current-implementation-status)
22. [Known limitations and technical debt](#22-known-limitations-and-technical-debt)
23. [Important dependencies](#23-important-dependencies)
24. [Glossary](#24-glossary)
25. [References to important files and documentation](#25-references-to-important-files-and-documentation)
26. [Open questions and areas requiring confirmation](#26-open-questions-and-areas-requiring-confirmation)

---

## 1. Project overview

HTM Medico is a web platform for managing fleets of **AEDs** (automated external defibrillators) in Singapore:
the customers and their sites, the AED and cabinet register, spare parts and consumables, service visits with SLA clocks,
a helpdesk, and later contracts, billing, partner APIs, device telemetry and AI intake channels. [DOC `CLAUDE.md`, `docs/plan/MASTER-PLAN.md`]

| Fact | Value | Evidence |
| --- | --- | --- |
| Business | HTM Medico Pte Ltd, a Singapore AED distributor, installer and maintainer | [DOC `docs/client/htm-medico-company-profile.md`, from the public website] |
| Market | Singapore only: PDPA, SGD, times stored in UTC and shown in Singapore time | [DOC `CLAUDE.md`] |
| Backend | Go 1.27.5, one module `github.com/genicsolutions/htm-medico/apps/api`, binaries `api`, `worker`, `htm-medico-bootstrap` | [CODE `apps/api/go.mod`, `apps/api/cmd/`] |
| Frontend | React 19 + TypeScript 6 single-page app built with Vite 8 | [CODE `apps/web/package.json`] |
| System of record | MySQL 8.4 (local image `mysql:8.4.13`) | [CODE `infra/compose/docker-compose.yml`] |
| Other stores | Redis (sessions, rate limits), Redpanda (Kafka-compatible event bus), S3 (files; SeaweedFS locally), ClamAV (malware scan). Meilisearch, Qdrant, ClickHouse exist only as optional local containers | [CODE compose file; DOC ADR 0003] |
| Architecture | Modular monolith, contract-first (OpenAPI 3.1), transactional outbox to Redpanda | [CODE; DOC ADR 0001, 0002, 0013] |
| Hosting (planned) | AWS `ap-southeast-1`, EC2 + Docker in Auto Scaling groups behind ALB and Cloudflare; CodeCommit / CodeBuild / CodeDeploy | [DOC ADR 0006, MASTER-PLAN §0.1] — **nothing is deployed** |
| Production data | None yet. "Nothing is deployed, and no real customer data exists yet." | [DOC `docs/plan/HANDOVER.md`] |

**History.** An earlier implementation existed: an HTML prototype (`reference/aed-database-144.html`, read-only, kept as the UI/UX
source of truth) and a first frontend and Laravel/PHP-era repository content. The current Go + React code base was rebuilt from
scratch from 21/12/2026. The old code lives on branch `dev` (prototype at `ced65fd`) and was archived in task P0-01.
[DOC PROGRESS.md P0-01, MASTER-PLAN "Context"; CODE `git log origin/dev`] Do not use old Laravel documentation or the `dev` branch as a source of truth.

[INFERENCE] The Go module path and the planned host names (`*.genicsolutions.com.sg`) suggest that the software is built by a
company called Genic Solutions for HTM Medico. Nothing in the repository says so directly.

---

## 2. Business purpose and use cases

### 2.1 The problem
HTM Medico installs and maintains thousands of AEDs at organisations (schools, government agencies, offices, malls, transport,
places of worship) across many sites. [DOC company profile §1, §2] An AED is only useful if it is ready: pads and battery not expired,
self-tests passing, inspected on schedule, and the site contact reachable. The earlier tooling was a browser prototype that kept its
data in the browser and had no backend. [DOC `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md` §9; MASTER-PLAN "Context"]

### 2.2 Objectives
From MASTER-PLAN §0.2 milestones [DOC]:
- **M1 (release 1):** sign-in with MFA, roles, customers, sites and contacts in production, with failover and restore drills passed.
- **M2:** AED register, inventory ledger, procurement; no overselling of stock under 200 concurrent consumers.
- **M3:** service visits, SLA clocks, helpdesk, email intake.
- **M4:** contracts, quotations, invoices, approvals, GST, PDFs, gapless invoice numbers, dashboards.
- **M5:** partner platform and AI intake channels (AI is built by the project owner only).
- **M6:** telemetry at 20,000 messages per second, live map.
- **M7:** hardening, penetration test, DR drill (RPO 5 min, RTO 1 h). **M8:** SAP integration, last.

### 2.3 Main use cases (from the approved specs) [DOC]
- Keep the master record of customer companies, their sites and the people to contact, with personal data encrypted and revealed only with a reason.
- Know every AED and cabinet: where it is installed, its state, its fitted pads and battery with expiry dates, its tracker and SIM, its QR code.
- Know which spare parts and consumables are in which stockroom, by lot and expiry, with every change in an append-only ledger.
- Plan, assign and carry out service visits with checklists, faults, parts used and customer sign-off.
- Take helpdesk tickets from staff and from a support mailbox, route them through queues, and measure SLA response and resolution on a working-hours calendar.
- Require a second person's approval for stock adjustments (later quotations, invoices, credit notes).

---

## 3. Target users and stakeholders

### 3.1 Starter roles (seeded in migration `0111_seed_identity_roles.sql`) [CODE] [DOC identity spec §6.3]
| Role code | Audience | Intent |
| --- | --- | --- |
| `administrator` | staff | Runs the system; system role, cannot be deleted |
| `office_staff` | staff | Day-to-day office work |
| `technician` | staff | Field work; later sees only assigned work (scope `assigned`) |
| `auditor` | staff | Read-only oversight |
| `manager` | staff | Supervises staff, approves, sees reports |
| `customer` | customer | User of a customer company (customer portal, **no portal screens yet**) |

Every user holds exactly one role. Roles are data; more can be added in Settings by a user with `role.manage`. [DOC identity spec §6.3]

### 3.2 Stakeholders [DOC]
- **Project owner:** decides business rules, approves specs and ADRs, is the DPO for now, and alone builds the AI features (owner rule 24/12/2026).
- **Developers in five lanes** (A to E, `docs/plan/WORK-LANES.md`); lane owners are still placeholders (`<dev A>` etc.).
- **HTM Medico customers** (organisations only; individual or home customers are out of scope by owner decision 22/12/2026).
- **Partners** (planned P8): SAP, an AED API provider, tracker vendors (Barra, Digital Matter named in the glossary).

---

## 4. Business modules and workflows

### 4.1 Module map
"Built" means backend code exists in `apps/api/internal/<module>`. Route counts come from the router registrations. [CODE]

| Module | Purpose | Spec | Backend | HTTP routes | Screens |
| --- | --- | --- | --- | --- | --- |
| **identity** | Users, roles, permissions, sign-in, MFA, sessions, native tokens, audit read | `docs/specs/identity.md` (Approved 22/12/2026) | Built: `internal/identity` | ~59 | Built: sign-in, MFA, password, invite, sessions, users, roles |
| **customers** | Customers, sites, contacts, imports, exports, anonymise | `docs/specs/customers-sites-contacts.md` (Approved 22/12/2026) | Built: `internal/customers` | 34 | Built: lists, detail, forms, import, export, owner report |
| **files** | Upload with presigned S3 URLs, malware scan, download links | `docs/specs/p3-files.md` (draft design note) | Built: `internal/files` | 4 | Used inside customer screens |
| **approval** | Generic approval engine (policies, requests, decisions) | `docs/specs/p3-approval.md` (design note) | Service and domain only: `internal/approval` | 0 (P3-04b TODO) | None |
| **notification** | Email providers, templates, delivery log, sending from the worker | `docs/specs/p3-notification.md` | Service, adapters, store: `internal/notification` | 0 (P3-03b TODO) | None |
| **audit log** | Append-only, hash-chained audit log, checkpoints | `docs/specs/p3-audit-log.md` | `internal/platform/audit` | 1 (`GET /v1/audit-events`, in identity) | None (user history tab not built) |
| **retention** | Purge and anonymise job framework, report-only | `docs/specs/p3-retention.md` | `internal/platform/retention` | 0 | None |
| **shared mechanics** | Numbering, idempotency, keyset listing | `docs/specs/p3-shared-mechanics.md` | `internal/platform/{numbering,idempotency,listing}` | n/a | n/a |
| **assets** (AED register) | AEDs, cabinets, components, trackers, SIM cards, QR codes | `docs/specs/aed-register.md` (Approved 23/12/2026) | **Not started** [PLANNED P4b] | 0 of ~82 in contract | None (menu items disabled) |
| **inventory** | Stock codes, warehouses, lots, ledger, reservations, adjustments | `docs/specs/inventory.md` (Approved 23/12/2026) | **Not started** [PLANNED P5] | 0 of ~49 | None |
| **service** | Technicians, visits, checklists, signatures, parts used | `docs/specs/service-helpdesk.md` (Approved 23/12/2026) | **Not started** [PLANNED P6] | 0 of ~38 | None |
| **helpdesk** | Tickets, SLA engine, teams, night cover, mailbox intake | same spec | **Not started** [PLANNED P6] | 0 of ~52 | None |
| Procurement, contracts and billing, reports, partner platform, telemetry, SAP | | No spec yet | [PLANNED P5.5, P7, P7.5, P8, P9, P11] | 0 | None |
| AI intake (voice, WhatsApp, web chat, agent gateway) | | **Owner only** | [PLANNED P8.5, owner only] | 0 | None |

### 4.2 Module dependencies (intended direction)
Other modules may use a module only through its exported Go interface in `module.go` (for example `customers.Customers`, `customers.Sites`)
or by reacting to its outbox events; they never query its tables. [DOC MASTER-PLAN §5, ADR 0001; CODE `internal/customers/module.go`]

```mermaid
flowchart LR
  subgraph built[Built]
    identity[identity]
    customers[customers]
    files[files]
    approval[approval engine]
    notification[notification]
    platform[platform: audit, outbox, queue, numbering, idempotency, listing, retention, scheduler]
  end
  subgraph planned[Planned, contract only]
    assets[assets: AEDs, cabinets, trackers, SIM, QR]
    inventory[inventory]
    service[service visits]
    helpdesk[helpdesk and SLA]
  end
  customers --> identity
  customers --> files
  customers --> platform
  identity --> platform
  files --> platform
  approval --> platform
  notification --> platform
  assets -.-> customers
  assets -.-> inventory
  inventory -.-> approval
  service -.-> assets
  service -.-> inventory
  helpdesk -.-> service
  helpdesk -.-> customers
```
Solid arrows are imports that exist in the code [CODE]. Dotted arrows are the dependencies the specs and the lane plan describe [DOC WORK-LANES.md "Sequence and dependencies", MASTER-PLAN §5].
Note: `internal/customers` imports `internal/identity/crypto` and `internal/identity/session` directly rather than only through `identity/module.go` (see §22).

### 4.3 Identity (built)
Business rules that matter most [DOC identity spec; CODE `internal/identity`]:
- Staff and customer accounts are created by **invite only** (no self-registration). The first administrator is created by the
  `htm-medico-bootstrap` command; it works only while no active administrator exists.
- Password (Argon2id) plus **TOTP for everyone**, recovery codes, password reset by emailed single-use link, administrator MFA reset with a reason.
- Lockout after 5 failed sign-ins (first lockout 15 minutes). [DOC identity spec §9.4, decided values]
- Web sessions: HttpOnly cookie, 30 min idle, 12 h absolute (`internal/identity/session/config.go`). Native clients (future app): access token plus rotating refresh token, 30-day session.
- **Step-up:** sensitive actions need a fresh TOTP proof (`POST /v1/auth/step-up`); the API answers `401 auth.step_up_required` with a hint.
- User states: `invited`, `active`, `locked`, `deactivated`, `anonymised` (CHECK in `users`). Erasure is by anonymisation.

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser (SPA)
  participant A as API
  participant R as Redis
  participant M as MySQL
  B->>A: POST /v1/auth/login (email, password)
  A->>M: find user by email blind index, verify Argon2id
  A->>R: store login ceremony (pre-auth token)
  A-->>B: 200 pre-auth token, next step mfa / enrol / change password
  B->>A: POST /v1/auth/mfa/verify (pre-auth token, TOTP)
  A->>R: create session
  A->>M: session metadata row, audit entry
  A-->>B: Set-Cookie __Host-htm-medico-sid (HttpOnly, Secure)
  B->>A: GET /v1/me
  A-->>B: user and permission list, menu is built from it
```
[CODE `internal/identity/http/routes.go`; DOC identity spec §3.2, §9; contract `cookieAuth`. Exact response fields: see the contract.]

### 4.4 Customers, sites, contacts (built)
[DOC customers spec; CODE `internal/customers`, migrations 0400 to 0412]
- **Customer** statuses: `Active`, `Onboarding`, `Inactive`, `Suspended`, `Former ...` (CHECK in `customers`); archive is a separate flag (`is_archived` with `archived_at`).
- **Site** statuses: `Active`, `Temporarily Closed`, `Inactive`, `Decommissioned`; belongs to exactly one customer; postal code, access requirements, optional zone override with a reason.
- **Contact**: belongs to a customer, optionally a site; at most one primary contact per customer and one main person-in-charge per site, enforced by unique generated columns. Personal fields live encrypted in `contact_pii`, with blind indexes for exact lookup and masked previews for display.
- Reveal of masked values needs `contact.reveal`, a reason, is rate-limited and audited. Contact lookup is limited (60 per hour per user, owner answer 23/12/2026).
- Human numbers (`customer_no`, `site_no`) come from the numbering service inside the creating transaction.
- **Import:** CSV upload through the file service, dry run with an error report, then commit (administrator only). **Export:** worker builds the file; the requester gets an emailed short-lived link that still needs sign-in and step-up; every download is recorded.
- NRIC/FIN: no field exists and none may be added before the DPO gate (MASTER-PLAN §8.6).

```mermaid
sequenceDiagram
  autonumber
  participant U as Administrator (SPA)
  participant A as API
  participant S3 as S3 / SeaweedFS
  participant W as Worker
  participant C as ClamAV
  U->>A: POST /v1/files (purpose customer import)
  A-->>U: presigned upload URL
  U->>S3: PUT file
  U->>A: POST /v1/files/{id}/complete
  A->>A: outbox event file.uploaded
  W->>C: scan file (consumer of file.uploaded)
  W->>A: file released or rejected (database state)
  U->>A: POST /v1/customer-imports (file id)
  A-->>U: import job, dry-run report (GET /v1/customer-imports/{id}/errors)
  U->>A: POST /v1/customer-imports/{id}/commit
  A->>A: rows written, audit, outbox customer.import.completed
```
[CODE `internal/files`, `internal/customers/service/imports.go`, `cmd/worker/files.go`; DOC `docs/specs/p3-files.md`. Exact intermediate states: `files.status` = `pending`, `uploaded`, `clean`, `rejected`, `scan_failed`, ...]

### 4.5 AED register (spec approved, not built) [DOC `docs/specs/aed-register.md`] [PLANNED]
- Lifecycle of an AED or cabinet: `available` → `active` (allocate to a site) → `retired` (terminal); Replace AED, Transfer (same customer, with reason), Mark available, Decommission (administrator, with reason).
- Availability (only when `available`): `Available`, `Reserved`, `Inspection Required`, `Under Repair`. Operational status (only when `active`) for AEDs: `Operational`, `Service Due`, `Under Maintenance`, `Fault Reported`, `Temporarily Removed`.
- Device health (`Operational`, `Attention Required`, `Critical`, `Unknown`) is derived, never stored.
- A cabinet holds at most one AED; histories are kept. Components (pads, battery) with expiry dates; trackers and SIM cards are individual records owned by this module; QR codes generate, print, link, unlink, void.

```mermaid
stateDiagram-v2
  [*] --> available: create
  [*] --> active: mass upload with customer, site, date
  available --> active: allocate / chosen as replacement
  active --> active: transfer to another site of the same customer (reason)
  active --> available: replace (back to stock) / mark available (reason)
  active --> retired: replace (retired)
  available --> retired: decommission (administrator, reason)
  active --> retired: decommission (administrator, reason)
  retired --> [*]
```

### 4.6 Inventory (spec approved, not built) [DOC `docs/specs/inventory.md`] [PLANNED]
- One stock-code catalogue for all modules; warehouses; lots with expiry; reservations; reorder levels; reconciliation job.
- **Ledger rules:** every quantity change writes ledger rows and the balance in one transaction (L1); ledger rows are never updated or deleted (L2); posting is all-or-nothing (L3); on hand and reserved never negative, reserved never above on hand (L4); a request above available is refused, no partial posting (L6); whole-number quantities (L7).
- Stock adjustments need a second person's approval through the approval engine.

### 4.7 Service visits and helpdesk (spec approved, not built) [DOC `docs/specs/service-helpdesk.md`] [PLANNED]
- Visit statuses: `unscheduled`, `scheduled`, `assigned`, `accepted`, `on_site`, `in_progress`, `awaiting_customer`, `completed`, `cancelled`. The assigned technician accepts, then starts; `completed` and `cancelled` are final. "Overdue" is derived, not a status.
- Ticket statuses: `queued`, `accepted`, `in_progress`, `awaiting_customer`, `resolved`, `closed`, `cancelled` (no action defined yet for `cancelled`, owner action 52).
- SLA response times, working hours, holidays, teams and night cover come from Settings; **nothing is fixed in code** (owner answer 23/12/2026).
- Email intake from a mailbox HTM configures; messages go `received` → `processed` / `needs_review` / `rejected` / `failed`.

```mermaid
stateDiagram-v2
  [*] --> unscheduled: create without technician
  [*] --> assigned: create with technician
  unscheduled --> scheduled: reschedule (time set)
  unscheduled --> assigned: assign
  scheduled --> assigned: assign
  assigned --> accepted: technician accepts
  accepted --> on_site: technician starts job
  on_site --> in_progress: first result recorded
  in_progress --> awaiting_customer: wait (reason)
  awaiting_customer --> in_progress: resume
  on_site --> completed: stop job (sign-off or reason)
  in_progress --> completed: stop job
  awaiting_customer --> completed: stop job
  unscheduled --> cancelled
  scheduled --> cancelled
  assigned --> cancelled
  accepted --> cancelled
  completed --> [*]
  cancelled --> [*]
```
Simplified from service spec §3.1; the spec has the guards (V2, T3, W1, W5, V9, V10).

### 4.8 Approvals (engine built, routes not) [CODE `internal/approval`, migrations 0320 to 0326] [DOC `docs/specs/p3-approval.md`]
- Policies are versioned and immutable; a request records the policy version, required approvals and amount (`DECIMAL(19,4)`).
- The creator of a document can never approve it (owner answer 23/12/2026); a change after submission cancels and restarts; discount limits are percentages.
- Request statuses: `pending`, `approved`, `rejected`, `cancelled`, `expired` (expiry job `approval_expire` runs every minute in the worker).

---

## 5. System architecture

```mermaid
flowchart TB
  user[Staff browser] --> spa[React SPA<br/>apps/web]
  spa -->|same origin /v1/*, /health/*<br/>cookie session + CSRF header| api
  subgraph aws[AWS ap-southeast-1, planned; nothing deployed]
    cf[Cloudflare] --> alb[ALB]
    alb --> api
  end
  api[API process<br/>cmd/api] --> mysql[(MySQL 8.4<br/>primary + replica)]
  api --> redis[(Redis<br/>sessions, limits)]
  api --> s3[(S3<br/>files)]
  api -->|writes outbox rows in the same transaction| mysql
  worker[Worker process<br/>cmd/worker] -->|relay: reads outbox| mysql
  worker -->|publish| rp[(Redpanda)]
  rp -->|consume| worker
  worker --> clam[ClamAV]
  worker --> s3
  worker --> mail[Email providers<br/>SMTP, SendGrid, Mailgun]
  worker --> mysql
  api -.planned.-> meili[(Meilisearch)]
  api -.owner only.-> qdrant[(Qdrant)]
  ingest[cmd/ingest planned] -.-> ch[(ClickHouse)]
```

- **One codebase, two long-running processes.** `cmd/api` serves HTTP. `cmd/worker` runs the outbox relay, the job scheduler and queue consumers; each part is off unless switched on (`HTM_WORKER_RELAY_ENABLED`, `HTM_WORKER_SCHEDULER_ENABLED`, `HTM_WORKER_CONSUMERS_ENABLED`). [CODE `cmd/worker/main.go`]
- **Events never leave inside a transaction.** A service writes its change and an `outbox_events` row in one MySQL transaction; the worker relays rows to Redpanda topics `htm-medico.<env>.<event type>`; consumers are idempotent with private retry topics and a DLQ per group (`<topic>.<group>.retry.<delay>`, `<topic>.<group>.dlq`). [CODE `internal/platform/outbox`, `internal/platform/queue/queue.go`, `internal/platform/naming`; DOC ADR 0013]
- **Reads:** lists may read from the replica through `db.Reader()`, which falls back to the primary when the replica fails; the audit log is always read from the primary. [CODE `internal/platform/db`; DOC database-design standard]
- **The SPA is same-origin.** In dev the Vite server proxies `/v1/*` and `/health/*` to the API on `127.0.0.1:8080` (`apps/web/vite.config.ts`). There is no CORS middleware in the API. [CODE]

---

## 6. Backend architecture (Go)

### 6.1 Entry points [CODE]
| Binary | File | What it does |
| --- | --- | --- |
| API | `apps/api/cmd/api/main.go`, `modules.go` | Loads config, opens MySQL and Redis, sets up tracing and metrics, builds modules (`buildModules`), registers routes, wraps the middleware chain, serves, drains on SIGTERM |
| Worker | `apps/api/cmd/worker/main.go` and siblings | Outbox relay, scheduler with jobs, Redpanda consumers, health listener on `127.0.0.1:8081`; with an argument runs an operator command: `dlq-replay`, `outbox-requeue`, `audit-checkpoint-start` (`commands.go`) |
| Bootstrap | `apps/api/cmd/htm-medico-bootstrap` | Creates the first administrator invite; creates wrapped data keys and blind index keys (`new-data-key`, `new-blind-index-key`) |

Without `HTM_DB_DSN` and `HTM_REDIS_ADDR` the API still starts, but every non-public route answers 401/403 or 503 (`denyAll` authorizer in `cmd/api/modules.go`). Outside `dev`, config validation refuses such a start.

### 6.2 Package organisation [CODE `apps/api/internal/`]
```
internal/
  app/            assembles the middleware chain (handler.go), opens DB/Redis (connect.go), wires files and keys;
                  customermail/ and identitymail/ turn events into emails
  routes/         Register(): health + RegisterIdentity + RegisterCustomers + RegisterFiles (one file per module)
  contracttest/   test: real handlers vs contracts/openapi/api.yaml; pending_operations.txt lists unbuilt operations
  identity/       authn/ crypto/ http/ kmskeys/ lockout/ preauth/ service/ session/ store/ module.go keycheck.go
  customers/      domain/ http/ service/ store/ module.go
  files/          clamav/ domain/ http/ service/ store/ module.go
  approval/       domain/ service/ (no http yet)
  notification/   adapter/ (smtp, sendgrid, mailgun, ses, http) store/ and the service at package level
  platform/       audit (+checkpoint) awsrole clock config db dbgen health httpx idempotency ids listing logx metrics
                  naming numbering optional otelx outbox queue redisx retention safehttp scheduler shed storage tlsx
  testutil/       containers (testcontainers), certs, identitytest, idemtest, kmstest, e2email (tests only)
tools/            migrationlint, migratedsn, hadrill (developer tools, not linked into binaries)
gen/              GENERATED: api (oapi-codegen), partner, <module>db (sqlc). Never edit.
```

### 6.3 Layers inside a module
`http → service → domain`, `service → store`. [DOC `apps/api/CLAUDE.md`; CODE]
| Layer | Responsibility | Example |
| --- | --- | --- |
| `domain/` | Entities, value types, statuses, validation, permission constants. No database, HTTP or Redis imports (enforced by depguard rule `domain-purity` in `.golangci.yml`) | `internal/customers/domain/{status,validate,permission}.go` |
| `service/` | Use cases, transactions, authorisation-relevant checks, audit and outbox writes, typed errors | `internal/customers/service/customers.go`, `errors.go`, `ports.go` |
| `store/` | Thin repository over sqlc code in `gen/<module>db`; encryption of personal columns | `internal/customers/store/{store,pii}.go` |
| `http/` | Decodes requests, calls the service, maps to generated API models, writes problem+json | `internal/customers/http/{handler,codec,convert}.go` |
| `module.go` | The only exported surface: `New(Infra)`, interfaces for other modules, `Handler` | `internal/customers/module.go` (`Customers`, `Sites`, `CustomerRef`, `SiteRef`) |

**Two handler styles exist.** [CODE]
- `identity/http` adapts the generated **strict server** (`api.NewStrictHandlerWithOptions`) and registers each operation on the router by hand (`routes.go`, `routes_admin.go`, `routes_roles.go`).
- `customers/http` and `files/http` decode JSON themselves (`decodeObject`, unknown fields refused, closed schema) and convert to and from the generated models in `gen/api`.
Both register through `httpx.Router` with a permission. Reuse the style of the module you work in; ask before mixing.

**Dependency injection** is manual constructor wiring: each module has an `Infra` struct and `New(...)`; `cmd/api/modules.go` and `cmd/worker/modules.go` build them in order. There is no DI framework. [CODE]

### 6.4 Request lifecycle
```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant MW as Middleware chain (internal/app/handler.go)
  participant RT as httpx.Router
  participant H as Module handler (http/)
  participant S as Service (service/)
  participant DB as MySQL
  C->>MW: HTTP request
  Note over MW: request id → security headers → route holder → tracing → metrics → request log → load shedder → limits (body, timeout) → CSRF → authentication (session to context)
  MW->>RT: ServeMux pattern match "METHOD /v1/path"
  RT->>RT: Authorizer.Allow(permission): 401 auth.unauthenticated / 403 auth.forbidden
  RT->>H: handler
  H->>H: decode and validate shape (400 validation_failed with field errors)
  H->>S: call use case with typed input
  S->>DB: db.WithTx: change + audit_log row + outbox_events row (deadlock retry)
  S-->>H: result or *service.Error
  H-->>C: JSON (generated model) or application/problem+json
```
[CODE `internal/app/handler.go` (order of the chain), `internal/platform/httpx/router.go`, `internal/platform/db`]
Panics are recovered in the router and answered with `500 internal_error`; details go only to the log with the request id.

### 6.5 Transactions, concurrency and errors [CODE] [DOC `apps/api/CLAUDE.md`, database-design standard]
- Transactions live only in `service/`, are short, and contain no network call; side effects go to the outbox.
- `db.WithTx` retries deadlocks (MySQL 1213/1205). Isolation READ COMMITTED (also set in the local compose MySQL).
- Optimistic locking with a `version` column; HTTP uses `ETag` / `If-Match` and answers 409 on a stale version.
- Guarded state changes: `UPDATE ... WHERE id = ? AND status = ?`, zero rows means someone else won.
- Retryable creates take an `Idempotency-Key` header; keys and a keyed HMAC of the request are stored (`idempotency_keys`), replays return the first answer.
- Errors are wrapped with `%w`; services return typed errors (e.g. `customers/service.Error{Status, Code, Title, Fields}`), handlers map them to RFC 9457 problems. Codes match `^[a-z][a-z0-9_]*(\.[a-z0-9_]+)*$`. Titles never contain internals or personal data. (`internal/platform/httpx/problem.go`)

### 6.6 Middleware and cross-cutting packages [CODE `internal/platform`]
| Package | Role |
| --- | --- |
| `httpx` | Router with mandatory permission, problem+json, request id, security headers, CSRF (custom header + Origin check), route-level body and time limits |
| `config` | Reads `HTM_*` environment variables, validates per environment (`ValidateAPI`) |
| `logx` | `slog` JSON logger with redaction |
| `otelx`, `metrics` | OpenTelemetry tracing (OTLP over HTTP), Prometheus metrics named `htm_medico_*` |
| `shed` | Load shedding by in-flight limit (`HTM_HTTP_MAX_IN_FLIGHT`); health probes exempt |
| `health` | `/health/live`, `/health/ready` (checks: mysql, redis, encryption_keys, shutdown gate; writer reachability) |
| `db` | Primary and replica pools, `Reads` with replica fallback, writer probe, TLS |
| `redisx` | Redis client, Sentinel support, ACL user, TLS |
| `outbox`, `queue`, `scheduler` | Transactional outbox and relay; franz-go Redpanda producer and consumers with retry tiers, DLQ, replay, dedupe; lease-locked scheduler slots |
| `audit` (+`checkpoint`) | Hash-chained append-only audit writer and verifier; signed checkpoints to an S3 bucket |
| `numbering`, `idempotency`, `listing` | Gapless counters, idempotency keys, opaque keyset cursors |
| `retention` | Policy runner for purge and anonymise jobs (report-only at go-live) |
| `storage`, `awsrole`, `tlsx`, `safehttp` | S3 client, instance-role-only AWS credentials outside dev, TLS with private CA, SSRF-safe outbound HTTP client |
| `ids`, `clock`, `naming`, `optional` | UUIDv7, injectable clock, `htm-medico-` names and topics, tri-state PATCH fields |

### 6.7 Background work [CODE `cmd/worker`]
| Kind | Names |
| --- | --- |
| Consumers | identity mail (`identitymail`), customer export mail (`customermail`), notification send (`notification.send`), file scan (`file.uploaded`), retention runs |
| Scheduler jobs | `approval_expire` (1 min), `customers_import_recover/expire/purge`, `customers_export_run/expire/purge`, `customers_rekey`, `audit_checkpoint`, `audit_full_walk`, `audit_partitions` (daily), platform purge of `outbox_events`, `idempotency_keys`, `scheduler_job_slots`, retention |
| Operator commands | `dlq-replay`, `outbox-requeue`, `audit-checkpoint-start` |

At start the worker checks that every Redpanda topic it needs exists; in `dev` it creates them, elsewhere it refuses to start. [CODE `cmd/worker/consumers.go` `checkTopics`]

### 6.8 Configuration [CODE `internal/platform/config`, `cmd/worker/main.go`]
All settings are `HTM_*` environment variables. Groups (names only; never copy values into docs):
- Runtime: `HTM_ENV` (`dev`, `uat`, `prod` ...), `HTM_HTTP_ADDR`, `HTM_HTTP_ALLOWED_ORIGINS`, `HTM_HTTP_CSRF`, `HTM_CSRF_HEADER`, `HTM_HTTP_MAX_BODY_BYTES`, `HTM_HTTP_REQUEST_TIMEOUT`, `HTM_HTTP_MAX_IN_FLIGHT`, `HTM_TRUSTED_PROXY_HOPS`, `HTM_SHUTDOWN_DRAIN_DELAY`, `HTM_APP_URL`
- Stores: `HTM_DB_DSN`, `HTM_DB_READ_DSN`, `HTM_DB_PARTITION_DSN`, `HTM_DB_MAX_OPEN` ..., `HTM_REDIS_ADDR`, `HTM_REDIS_USERNAME`, `HTM_REDIS_PASSWORD`, `HTM_REDIS_TLS`, `HTM_REDIS_SENTINEL_*`, `HTM_TLS_CA_FILE`
- Events: `HTM_REDPANDA_BROKERS`, `HTM_REDPANDA_TLS`, `HTM_REDPANDA_SASL_USER`, `HTM_REDPANDA_SASL_PASSWORD`, `HTM_WORKER_*`
- Keys (secrets): `HTM_IDENTITY_MASTER_KEY` (dev only), `HTM_IDENTITY_WRAPPED_DATA_KEYS`, `HTM_IDENTITY_BLIND_INDEX_KEYS`, `HTM_IDENTITY_PEPPER`, `HTM_IDENTITY_KEY_VER`, `HTM_IDENTITY_BIDX_VER`, `HTM_KMS_REGION`
- Files: `HTM_FILES_BUCKET`, `HTM_FILES_S3_ENDPOINT` (dev only), `HTM_FILES_CLAMAV_ADDR`, `HTM_FILES_*`
- Audit checkpoints: `HTM_AUDIT_CHECKPOINT_*`; observability: `HTM_METRICS_ADDR`, `HTM_TRACE_SAMPLE`, `HTM_OTLP_INSECURE`; session cookie: `HTM_SESSION_COOKIE`, `HTM_SESSION_COOKIE_DEV_INSECURE`

Local values are generated once by `node scripts/dev-env.mjs` into a file outside the repository (`~/.htm-medico-dev.sh`). Outside dev, secrets come from AWS Secrets Manager / SSM and KMS through instance roles. [DOC DEVELOPER-GUIDE §1, `.claude/rules/security.md`]

---

## 7. Frontend architecture (React)

### 7.1 Stack [CODE `apps/web/package.json`]
React 19, React Router 7 (data router, `createBrowserRouter`), TanStack Query 5, TanStack Table 8, React Hook Form 7 + Zod 4 (`@hookform/resolvers`),
i18next / react-i18next (English only, i18n-ready), Tailwind CSS 4 with class-variance-authority, clsx and tailwind-merge (shadcn/ui style, components written in the repo),
lucide-react icons, `openapi-fetch` typed client, self-hosted Inter font, `lean-qr` for the MFA QR code.
Tests: Vitest 5 + Testing Library + jsdom + vitest-axe; Playwright 1.66 with axe. Node `>=26.15.1 <27`, pnpm 12.30.1 (`.nvmrc`, `packageManager`).

### 7.2 Structure [CODE `apps/web/src`]
```mermaid
flowchart TB
  main[main.tsx] --> providers[app/providers.tsx<br/>ErrorBoundary · I18n · Theme · QueryClient · Router]
  providers --> router[app/router.tsx]
  router --> public[identityPublicRoutes<br/>sign-in, mfa, password, invite, email change]
  router --> layout[app/layout/AppLayout<br/>Sidebar · Header · UserMenu · nav-config.ts]
  layout --> home[HomePage]
  layout --> account[identityAccountRoutes<br/>account/sessions]
  layout --> admin[identityAdminRoutes<br/>users, roles]
  layout --> cust[customersRoutes<br/>customers, sites, imports, exports, owner report]
  layout --> design[design gallery, DEV only]
  cust --> feat[features/customers<br/>pages, dialogs, queries.ts, customers-api.ts]
  feat --> shared[shared/<br/>ui, data-table, filter-bar, form, states, permissions, status-tag ...]
  feat --> apiw[api/client.ts<br/>openapi-fetch + gen/api.d.ts]
  apiw --> backend[(Go API /v1)]
```
- `src/app/`: providers, router, layout (`AppLayout`, `Sidebar`, `Header`, `UserMenu`, `nav-config.ts`), pages (home, no-access, not-found, route error, dev design gallery).
- `src/features/<module>/`: `identity` (+ `admin`), `customers`, `health`. Each exports through `index.ts`; ESLint `boundaries` forbids deep imports between features.
- `src/shared/`: business-agnostic components (`ui/` Button, Card, Dialog, Tabs, StatCard, QrCode ...; `data-table`, `filter-bar`, `form`, `date-picker`, `detail-header`, `breadcrumb`, `states`, `status-tag`, `permissions`, `lib`).
- `src/api/`: `client.ts` (wrapper), `api-error.ts`, `gen/` (generated `api.d.ts`, `partner.d.ts`; never edit).
- `src/styles/`: `tokens.css`, `theme.css`, `fonts.css`, `base.css`, `tokens.test.ts`. `src/i18n/`: message catalogue.

### 7.3 API integration and state [CODE]
- Types come only from `openapi-typescript` output (`make gen-ts`). `src/api/client.ts` wraps `openapi-fetch`: same origin (or `VITE_API_BASE_URL`), cookies sent, CSRF header `X-HTM-Medico-CSRF` on unsafe methods, `X-HTM-Medico-User-Activity` only for requests caused by a real user input within 10 s (so polling does not extend the idle timeout), 60 s time limit (5 min for file transfer), server clock offset from the `Date` header.
- Server state lives only in TanStack Query (`features/*/queries.ts`); query keys hold ids and exact business filters, never personal data; revealed values are never cached.
- `createQueryClient` handles 401 (clear the whole cache, go to sign-in with only the path as return address) and 403 (go to `/no-access`). [CODE `src/app/providers.tsx`]
- Forms: React Hook Form + Zod; filters, sort and page in the URL (`use-filter-params.ts`); small UI preferences in `localStorage` (only the sidebar state, `use-sidebar-pref.ts`). Zustand is mentioned in `apps/web/CLAUDE.md` but is **not** a dependency.

### 7.4 Authentication and authorisation in the UI [CODE]
- `GET /v1/me` returns the user and permissions (`useMe` in `features/identity`). `Can` and `usePermissions` (`src/shared/permissions`) gate UI; routes use a `gate('customer.read', ...)` wrapper (`features/customers/customers-routes.tsx`). Menu items carry a `permission` and `built` flag (`nav-config.ts`); unbuilt modules show disabled.
- Step-up: `StepUpProvider` / `StepUpDialog` ask for a TOTP code when the API answers `auth.step_up_required`.
- `SessionExpiryWarning` shows the idle limit; `session-channel.ts` syncs sign-out across tabs.
- UI hiding is never security; the API decides.

### 7.5 UI conventions [DOC `docs/standards/ui-design.md`, `apps/web/CLAUDE.md`]
- **The UI must follow `reference/aed-database-144.html`** (navy sidebar shell, header, KPI cards, tabs, filters, dense tables). Improvements need owner approval recorded in the module spec.
- Visual values only from tokens; `tokens.test.ts` and ESLint refuse colour literals, raw font sizes, Tailwind arbitrary values and JSX `style` (short allow-list in the standard).
- WCAG 2.2 AA, axe checks; dates `DD/MM/YYYY`; currency SGD shown as the API returns it; all text through i18n.
- The `q` URL parameter must never carry personal data.
- A UI task is done only after a screenshot comparison with the reference.

---

## 8. Database architecture

### 8.1 Engine and conventions [CODE migrations; DOC `docs/standards/database-design.md`]
- MySQL 8.4, InnoDB, `utf8mb4_0900_ai_ci`; isolation READ COMMITTED.
- Primary keys `id BINARY(16)` holding a UUIDv7 generated in Go (ADR 0004); human numbers in separate unique columns.
- Times `DATETIME(3)` in UTC; money `DECIMAL(19,4)`; booleans `TINYINT(1)`; statuses as `VARCHAR` with `CHECK` constraints (no `ENUM`); `version INT` for optimistic locking.
- Personal data encrypted per field (`*_enc VARBINARY`, AES-GCM style field cipher in `internal/identity/crypto`) with key version columns (`key_ver`, `bidx_ver`), blind indexes (`*_bidx BINARY(32)`) and masked previews (`*_masked`).
- Archive flags instead of deletion for customers and sites (`is_archived` + `archived_at`, kept equal by `CHECK`); anonymisation (`anonymised_at`) for people. No generic `deleted_at` soft delete. [CODE]
- Append-only tables: `audit_log` (partitioned by month, hash chain), approval history, later stock ledger and SLA events.

### 8.2 Migrations [CODE `apps/api/migrations`, `Makefile`, `apps/api/tools/migrationlint`]
- goose SQL files, `NNNN_snake_case.sql`, **forward-only**, one change per file, `-- irreversible: <why>` or a real `Down`.
- Number ranges per module (WORK-LANES.md): platform `0001-0099`, identity `0100-0199`, (`0200-0299` unused), shared mechanics `0300-0399`, customers `0400-0499`, AEDs and cabinets `0500-0549`, trackers and SIM `0550-0599`, inventory `0600-0699`, service `0700-0799`, helpdesk and SLA `0800-0899`, procurement `0900-0999`, contracts and billing `1000-1099`.
- `make migrate` runs goose with `-allow-missing` (lanes may land lower numbers later). `migrationlint` refuses edits to applied files, `SELECT *`, `ENUM`, text ids, float money, unbounded `:many` queries without a marker, destructive DDL without `-- approved-by:`.
- Existing files: `0001-0007, 0009` (platform), `0100-0115` (identity, seeds, audit chain head, key checks), `0300-0340` (numbering, idempotency, notification, approval, retention, files), `0400-0412` (customers). There is no `0008`.

### 8.3 Tables that exist (46 migrations) [CODE]
| Area | Tables | Notes |
| --- | --- | --- |
| Platform | `outbox_events`, `idempotency_keys`, `number_counters`, `audit_log`, `audit_chain_head`, `scheduler_job_slots`, `encryption_key_checks`, `number_sequences` | `audit_log` PK `(id, created_at)`, `RANGE COLUMNS(created_at)` partitions, no FKs (partitioned) |
| Identity | `roles`, `permissions`, `role_permissions`, `users`, `user_profiles`, `mfa_factors`, `recovery_codes`, `user_tokens`, `sessions`, `refresh_tokens` | Email stored as `email_enc` + unique `email_bidx`; `users.user_type` `staff`/`customer` with `customer_id` |
| Notification | `notification_provider`, `notification_delivery`, `notification_template` | Unique keys make a send idempotent and one template version active |
| Approval | `approval_policies`, `approval_policy_rules`, `approval_requests`, `approval_request_requirements`, `approval_decisions`, `approval_document_barred`, `approval_document_locks` | One open request per document (generated `open_key` + unique key) |
| Retention | `retention_run` | |
| Files | `files` | Name encrypted, status CHECK, scan attempts |
| Customers | `customers`, `customer_comms`, `sites`, `site_comms`, `site_notes`, `contacts`, `contact_roles`, `contact_pii`, `customer_imports`, `customer_import_errors`, `customer_exports` | Seeds: number sequences and permissions (0410, 0411) |

Seeded: 6 roles, 41 permission codes (0110, 0114, 0411), number sequences (0301, 0410). Tables for AEDs, inventory, service and helpdesk do **not** exist yet. [CODE]

### 8.4 Queries [CODE `apps/api/queries`, `apps/api/sqlc.yaml`]
sqlc 1.31.1, one block per module: `queries/<module>/*.sql` → `gen/<module>db`; platform → `internal/platform/dbgen`. Keyset pagination `(sort_col, id)`, always `LIMIT`. Every new list query ships with `EXPLAIN FORMAT=TREE` evidence in its PR or spec (examples in customers spec §4.2).

---

## 9. Entity relationships

Only tables that exist. Solid lines are foreign keys; dotted lines are logical references without a foreign key (the owning module is another one, or the table is partitioned). [CODE migrations]

```mermaid
erDiagram
  ROLES ||--o{ ROLE_PERMISSIONS : grants
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : "granted by"
  ROLES ||--o{ USERS : "role_id"
  USERS ||--o| USER_PROFILES : has
  USERS ||--o{ MFA_FACTORS : has
  USERS ||--o{ RECOVERY_CODES : has
  USERS ||--o{ USER_TOKENS : "invite / reset"
  USERS ||--o{ SESSIONS : has
  SESSIONS ||--o{ REFRESH_TOKENS : "native family"
  CUSTOMERS |o..o{ USERS : "customer_id (customer users, no FK)"
  USERS |o..o{ CUSTOMERS : "account_owner_user_id (no FK)"
  CUSTOMERS ||--o| CUSTOMER_COMMS : has
  CUSTOMERS ||--o{ SITES : has
  SITES ||--o| SITE_COMMS : has
  SITES ||--o| SITE_NOTES : has
  CUSTOMERS ||--o{ CONTACTS : has
  SITES |o--o{ CONTACTS : "site_id optional"
  CONTACTS ||--o{ CONTACT_ROLES : has
  CONTACTS ||--o| CONTACT_PII : "encrypted personal data"
  CUSTOMER_IMPORTS ||--o{ CUSTOMER_IMPORT_ERRORS : reports
  APPROVAL_POLICIES ||--o{ APPROVAL_POLICY_RULES : has
  APPROVAL_REQUESTS ||--o{ APPROVAL_REQUEST_REQUIREMENTS : needs
  APPROVAL_REQUESTS ||--o{ APPROVAL_DECISIONS : receives

  USERS {
    binary16 id PK
    varchar user_type
    binary16 customer_id
    binary16 role_id FK
    varbinary email_enc
    binary32 email_bidx UK
    varchar status
    int version
  }
  CUSTOMERS {
    binary16 id PK
    varchar customer_no UK
    varchar name
    varchar uen UK
    binary16 account_owner_user_id
    varchar status
    tinyint is_archived
    int version
  }
  SITES {
    binary16 id PK
    varchar site_no UK
    binary16 customer_id FK
    varchar status
    varchar postal_code
    int version
  }
  CONTACTS {
    binary16 id PK
    binary16 customer_id FK
    binary16 site_id FK
    tinyint is_primary
    tinyint is_main_pic
    tinyint active
    int version
  }
  CONTACT_PII {
    binary16 contact_id PK
    varbinary email_enc
    binary32 email_bidx
    varchar email_masked
    smallint key_ver
  }
  APPROVAL_REQUESTS {
    binary16 id PK
    varchar document_type
    binary16 document_id
    decimal amount
    varchar status
    int policy_version
  }
```
Standalone tables (no foreign keys): `outbox_events`, `idempotency_keys`, `number_counters`, `number_sequences`, `audit_log`, `audit_chain_head`, `scheduler_job_slots`, `encryption_key_checks`, `files`, `notification_*`, `retention_run`, `customer_exports`, `approval_document_barred`, `approval_document_locks`.
`audit_log.entity_id` and `actor_id` point at many tables logically.

The planned domain relationships (customer → site → AED → cabinet, contracts, leases, tickets, visits, stock) are in
`docs/requirements/EXISTING-SYSTEM-ANALYSIS.md` Appendix A and in each spec's data model section. They are **not** in the database yet.

---

## 10. API architecture

### 10.1 Contract [CODE `contracts/openapi/api.yaml`, `partner.yaml`]
- OpenAPI 3.1, "HTM Medico API" 1.0.0, **335 operations on 279 paths, 545 schemas, 38 tags**. It is the source of truth: Go models and a strict-server interface are generated by oapi-codegen 2.9.0 (`apps/api/oapi-codegen.yaml`), TypeScript types by openapi-typescript 7.13.0.
- **244 of the 335 operations are not implemented** and are listed in `apps/api/internal/contracttest/pending_operations.txt` (AEDs, cabinets, QR, trackers, SIM, stock, warehouses, adjustments, technicians, visits, checklists, tickets, SLA, mailboxes, intake, approvals, notification settings, inbox). The contract test fails if a registered route is still listed, or if a contract operation is neither registered nor listed.
- `partner.yaml` is a skeleton (`GET /partner/v1/ping`, OAuth2 client credentials or HMAC); **no partner route is implemented**.
- Event schemas: `contracts/events/*.v1.json` (about 90 types) sharing `_envelope.v1.json` (`id` UUIDv7, `type`, `version`, `aggregate_type`, `aggregate_id`, `occurred_at`, `trace_id`, `payload`; ids and codes only, no personal data). `make events-check` allows only additive changes.

### 10.2 Conventions [CODE contract; DOC `docs/standards/api-design.md`, `.claude/rules/openapi-contract.md`]
| Topic | Rule |
| --- | --- |
| Paths | `/v1/<plural-noun>`; partner `/partner/v1/...`; only `/health/live` and `/health/ready` without prefix (`make contracts-lint`) |
| Versioning | Additive changes inside `/v1`; breaking change = `/v2` with a dated deprecation notice |
| JSON | camelCase; ISO 8601 UTC; ids as UUID strings; money as decimal strings |
| Permission | Every operation has `x-permission` (lint-enforced); the Go route declares the same permission (contract test compares) |
| Errors | `application/problem+json`: `type`, `title`, `status`, `code`, `traceId`, `errors[{field, code}]` (never echoes input), `stepUp` hint on 401 step-up |
| Lists | `?limit` (1 to 100, default 25) `&cursor` `&sort` + filters; response `{ items: [...], nextCursor? }` (`PageInfo`) |
| Idempotency | `Idempotency-Key` header on retryable POSTs, stored 24 h, replay returns the original response |
| Concurrency | `ETag` / `If-Match`; stale version → 409 |
| Caching | Responses carry `Cache-Control: no-store` |

### 10.3 Implemented endpoint groups [CODE]
| Group | Examples | Permission |
| --- | --- | --- |
| Health | `GET /health/live`, `GET /health/ready` | public |
| Auth (public) | `POST /v1/auth/login`, `/mfa/verify`, `/mfa/recovery`, `/mfa/enrol/start`, `/mfa/enrol/confirm`, `/password/forgot`, `/password/reset`, `/password/change-required`, `/invite/accept`, `/email-change/confirm`, `/token/refresh`, `/token/revoke` | public |
| Self | `GET/PATCH /v1/me`, `POST /v1/me/password`, `/v1/me/sessions...`, `/v1/me/mfa/...`, `POST /v1/auth/step-up`, `POST /v1/auth/logout` | authenticated |
| Users | `GET/POST /v1/users`, `POST /v1/users/lookup`, `GET/PATCH /v1/users/{id}`, `PUT .../role`, `.../deactivate`, `.../reactivate`, `.../unlock`, `.../invite/resend`, `.../mfa/reset`, `.../sessions`, `.../anonymise` | `user.*`, `user_role.assign` |
| Roles | `GET/POST /v1/roles`, `GET/PATCH /v1/roles/{id}`, `PUT .../permissions`, `POST .../retire`, `GET /v1/permissions`, `POST /v1/sessions/revoke-all` | `role.read`, `role.manage`, `session.kill_all` |
| Audit | `GET /v1/audit-events` | `audit.read` |
| Customers | `GET/POST /v1/customers`, `GET/PATCH /v1/customers/{id}`, `.../status`, `.../archive`, `.../reactivate`, `.../reveal`, `.../sites`, `.../contacts`, `GET /v1/customers/owner-orphans` | `customer.*`, `site.*`, `contact.*` |
| Sites, contacts | `GET /v1/sites`, `GET/PATCH /v1/sites/{id}`, `.../notes`, `POST /v1/contacts/lookup`, `GET/PATCH /v1/contacts/{id}`, `.../anonymise` | `site.*`, `contact.*` |
| Imports, exports | `GET /v1/customer-import-templates/{kind}`, `POST /v1/customer-imports`, `.../commit`, `.../errors`, `POST /v1/customer-exports`, `GET .../file` | `customer.import`, `customer.export` |
| Files | `POST /v1/files`, `GET /v1/files/{id}`, `POST .../complete`, `POST .../download-link` | authenticated (+ purpose rules in the service) |

---

## 11. Authentication and authorisation

### 11.1 Implemented [CODE `internal/identity`, `internal/platform/httpx`]
- **Session cookie** `__Host-htm-medico-sid` (contract `cookieAuth`): HttpOnly, Secure, SameSite. Live session state in Redis; metadata in MySQL `sessions`. Idle 30 min (extended only by user-activity requests), absolute 12 h.
- **Bearer tokens** for native clients (contract `bearerAuth`): opaque access token in `Authorization` only, rotating refresh tokens (`refresh_tokens`, reuse detection event `identity.refresh.reuse_detected`).
- **Passwords:** Argon2id (`internal/identity/crypto/password.go`), pepper from `HTM_IDENTITY_PEPPER`, breached-password check (online range service with a local denylist fallback, metric `htm_medico_identity_breach_check_skipped`).
- **MFA:** TOTP for everybody, recovery codes, MFA rotation, administrator MFA reset (reason ≥ 15 characters), emergency server command for a sole administrator.
- **Lockout:** `internal/identity/lockout` (Redis), levels stored on `users`.
- **Authorisation:** `httpx.Router.Handle(pattern, permission, ...)` panics at start-up if a route has no permission; `Authorizer.Allow` (identity) returns 401 for no session and 403 for a missing permission; `httpx.Public` and `authn.Authenticated` are explicit choices. Permission codes are `module.action` strings seeded in the `permissions` table and granted to roles; roles are checked never by name.
- **Row scoping:** scopes `all`, `assigned`, `own`, `customer` are defined in the identity spec §6.3/§8; the `customer` scope primitive exists for customer users. [DOC; detailed enforcement per module is planned with those modules]
- **Step-up** for sensitive operations (contract test covers seven named operations).
- **CSRF:** unsafe methods with a session cookie need the custom header and an allowed `Origin` (`httpx.CSRF`, `HTM_HTTP_ALLOWED_ORIGINS`).

### 11.2 Planned or missing
- Cloudflare **Turnstile** after failed sign-ins: only the counter exists (task TURNSTILE, TODO). [DOC PROGRESS]
- Partner authentication (OAuth2 client credentials, HMAC; mTLS later): P8. [PLANNED]
- SSO and passkeys: out of scope for release 1. [DOC identity spec §1]
- Feature flags and kill switches (P2-04c): blocked, no spec. [DOC]

---

## 12. Security considerations

**Implemented controls** [CODE]
- Security headers on every response: `X-Frame-Options: DENY`, `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`, HSTS (`httpx/middleware.go`).
- Body size limits and request time limits per route; load shedding; panic recovery without leaking details.
- Field encryption of personal data with key versions; keys unwrapped by AWS KMS outside dev (`internal/identity/kmskeys`); `encryption_key_checks` refuses a replaced key at start-up (KEY-CHECK).
- Blind indexes (HMAC) for exact lookup; idempotency request hashes are keyed HMACs (IDEMPOTENCY-HMAC).
- Audit log: append-only, hash-chained, monthly partitions, signed checkpoints outside the database (built; not live until bucket, key and first checkpoint exist).
- Files: presigned S3, ClamAV scan before release, content-type checks, encrypted names, short-lived download links. Photo GPS stripping is **not** built (photos stay off).
- AWS credentials only from the EC2 instance role over IMDSv2 outside dev (`internal/platform/awsrole`).
- TLS to MySQL, Redis and Redpanda with a private CA (`HTM_TLS_CA_FILE`), proven against local containers only.
- Outbound HTTP only through `internal/platform/safehttp` (SSRF-safe). `os/exec` and `unsafe` banned by depguard without an ADR.
- Logs: `logx` redaction; no personal data in logs, URLs, cache keys, events or search index (rule, checked in review).
- Repository: gitleaks config (`.gitleaks.toml`), Claude Code guard hooks (`.claude/hooks/`) that block edits to `reference/`, generated code, applied migrations, `.env*`, key files, and code commits without a review stamp.

**PDPA rules** [DOC `CLAUDE.md`, `docs/specs/pdpa-data-inventory.md` (Draft, not approved), MASTER-PLAN §8.6]
Personal data in encrypted, separable columns; masked display with audited reveal; erasure by anonymisation; retention by purge jobs (report-only at launch); NRIC/FIN only after the DPO gate. Legal drafts in `docs/legal/` are drafts; lawyer review was skipped by the owner (accepted risk).

**Open security items** (see §22 and PROGRESS.md): Turnstile, KMS policy split in Terraform, checkpoint signer in KMS, Redis/Redpanda refusal without credentials in production (owner action 61), CI never run, image signatures not verified at deploy.

**CORS:** no CORS middleware exists; the design is same-origin. [CODE]

---

## 13. External integrations

| Integration | State | Evidence |
| --- | --- | --- |
| Email: SMTP, SendGrid, Mailgun adapters | Built (`internal/notification/adapter`); no provider can be configured yet because the settings routes (P3-03b) are missing; in dev no email leaves the computer | [CODE; DOC PROGRESS] |
| Amazon SES adapter | File exists (`ses.go`) but has no working implementation; owner action 90 | [CODE; DOC PROGRESS "CONTRACT-P3"] |
| SMS gateway | No provider chosen, nothing built | [DOC] |
| AWS S3 | Built (`internal/platform/storage`); SeaweedFS locally | [CODE] |
| AWS KMS | Built (`internal/identity/kmskeys`), never run against AWS | [CODE; DOC KMS-PROVIDER] |
| ClamAV | Built (`internal/files/clamav`) | [CODE] |
| Pwned-password style range check | Built inside identity (online check with fallback) | [CODE] |
| OpenTelemetry collector (Tempo), Prometheus | Instrumented; never run against a collector | [CODE; DOC P1-05] |
| Meilisearch search | Planned (P3-05c); container only | [PLANNED] |
| PDF rendering (sandboxed Chromium) | Built on branch `feat/P3-05b-pdf-worker`, **not merged**, waits for owner action 29 | [DOC] |
| Partner APIs (SAP, AED API provider, Barra, Digital Matter) | Planned P8/P11; partner documentation must come from partners | [PLANNED] |
| Telemetry (ClickHouse, `cmd/ingest`) | Planned P9 | [PLANNED] |
| AI: Claude, embeddings, Qdrant, WhatsApp, voice | Planned P8.5, **owner only** | [PLANNED] |
| Cloudflare (DNS, WAF, Turnstile) | Planned; waits for owner action 3 | [PLANNED] |

---

## 14. Infrastructure and deployment

| Part | State | Where |
| --- | --- | --- |
| Local stack | Docker Compose: MySQL 8.4.13, Redis 8.12.2, Redpanda v26.2.2, SeaweedFS 4.59 by default; profiles `scan` (ClamAV), `search` (Meilisearch), `ai` (Qdrant), `telemetry` (ClickHouse). Ports bound to 127.0.0.1. API, worker and web run outside Compose | `infra/compose/docker-compose.yml` |
| Images | `api` and `worker` Dockerfiles: Go 1.27.5 build, distroless static nonroot runtime | `infra/docker/` |
| HA data tier (local proof) | MySQL with Orchestrator + two ProxySQL, Redis Sentinel, three Redpanda brokers, encrypted backups and restore, failover drills with measured times | `infra/ha/`, `docs/runbooks/drill-log.md`, ADR 0016-0018 (Proposed) |
| Observability | Prometheus rules and tests, Alertmanager, Grafana dashboards, Loki, Tempo (config, local compose) | `infra/observability/` |
| Terraform | Modules `vpc`, `kms`, `s3`, `ecr`, `secrets`; envs `shared`, `dev`, `uat`, `prod`. `fmt`/`validate` only; **never applied** | `infra/terraform/` |
| CI/CD | CodeBuild specs `pr-verify.yml`, `ai-review.yml`, `build-image.yml` with guard scripts and tests; **never executed** | `infra/buildspec/` |
| Load | k6 smoke | `infra/load/` |
| Target hosting | AWS `ap-southeast-1`, one account with separate VPCs and keys per environment; EC2 ASG behind ALB behind Cloudflare; baked AMIs (Packer); CodeDeploy rolling; SSM only. Host names `htm-medico-app`, `-api`, `-partner`, `-ingest` `.genicsolutions.com.sg` with `-dev` / `-uat` suffixes | ADR 0006, MASTER-PLAN §0.1, §8.9 |

Environments: `dev` (developer computers today), `uat`, `prod` (both planned). Promotion: merge to `main` → Dev; tag `uat-*` → UAT; approved tag → production (`infra/buildspec/README.md`). [DOC]
Monitoring and on-call procedures: `docs/runbooks/*.md`; most steps are marked as untested design. [DOC]

---

## 15. Project directory structure

```
.
├── CLAUDE.md                 rules for every developer and agent (read first)
├── PROJECT_CONTEXT.md        this file
├── Makefile                  every command (make help)
├── .claude/                  agents, skills, rules, hooks (guard-paths, commit-gate, format), settings.json
├── apps/
│   ├── api/                  Go module: cmd/, internal/, migrations/, queries/, gen/ (generated), tools/, sqlc.yaml, oapi-codegen*.yaml
│   └── web/                  React SPA: src/, e2e/ (Playwright), vite/vitest/playwright configs, pnpm-lock.yaml
├── contracts/
│   ├── openapi/              api.yaml (staff API), partner.yaml (partner skeleton)
│   ├── events/               JSON Schema per event, _envelope.v1.json, README.md
│   └── tools/                lintspec (contract lint), eventcompat (event compatibility)
├── docs/
│   ├── plan/                 PROGRESS.md (status), MASTER-PLAN.md, HANDOVER.md, WORK-LANES.md
│   ├── DEVELOPER-GUIDE.md    setup, process, prompts
│   ├── specs/                approved module specs and P3 design notes
│   ├── adr/                  architecture decisions 0001-0018 (0015 only on the PDF branch)
│   ├── standards/            api, database, ui design, glossary, definition of done
│   ├── runbooks/             mysql, redis, redpanda, files, encryption keys, breach response, ...
│   ├── requirements/         prototype analysis (digest), phase-3 entity relationships
│   ├── legal/                processor agreement and AI consent notice (DRAFTS)
│   └── client/               public company profile and third-party logos (evidence only, never in the app)
├── infra/                    compose, docker, ha, observability, terraform, buildspec, load
├── reference/                aed-database-144.html: read-only HTML prototype, UI/UX source of truth
├── scripts/                  dev-env.mjs (local settings), review-stamp.sh (AI review stamp)
└── local-doc/                private notes, git-ignored (not committed)
```

---

## 16. Development setup

Source: `docs/DEVELOPER-GUIDE.md` §1 (follow it; this is a summary). Commands below exist in the `Makefile` or the guide. [DOC; Makefile checked]

**Prerequisites:** Git, Make, curl, Python ≥ 3.9 (hooks), a C compiler, Docker with Compose, Claude Code; Go 1.27.5; Node 26.15.1 (`.nvmrc`); pnpm runs through `npx --yes pnpm@12.30.1`. Keep ≥ 20 GB disk free.

1. `git switch integration` (everybody starts from `integration`).
2. `make tools` (goose, sqlc, oapi-codegen, golangci-lint, govulncheck, gitleaks), add `$(go env GOPATH)/bin` to `PATH`, then `make tools-check doctor`.
3. Local settings once, outside the repo: `(umask 077; node scripts/dev-env.mjs > ~/.htm-medico-dev.sh)`. Regenerating it makes existing local personal data unreadable.
4. `make up` (MySQL, Redis, Redpanda, SeaweedFS). Wait until `docker compose -f infra/compose/docker-compose.yml ps` shows mysql and redis healthy. Files also need `make up PROFILES=scan` and the `HTM_FILES_*` values from the compose file comment.
5. In every terminal: `source ~/.htm-medico-dev.sh`, then `make migrate` (again after pulls that bring migrations).
6. Run, each in its own terminal: API `cd apps/api && go run ./cmd/api` (:8080) · worker `cd apps/api && go run ./cmd/worker` (health :8081) · web `cd apps/web && npx --yes pnpm@12.30.1 install --frozen-lockfile && npx --yes pnpm@12.30.1 dev` (:5173).
7. First administrator (invented data): `cd apps/api && HTM_BOOTSTRAP_EMAIL=first.admin@example.test HTM_BOOTSTRAP_NAME="First Admin" HTM_APP_URL=http://localhost:5173 go run ./cmd/htm-medico-bootstrap`, open the printed link.
8. `make verify` in a terminal **without** the local settings; it must end with `verify OK`.

Notes: no email leaves a developer computer, so only the bootstrap administrator can sign in locally. `make down` removes containers and data; use `docker compose -f infra/compose/docker-compose.yml stop` to pause. Two copies of the repo share the same containers.
**Port conflicts:** another project on the same computer may already use these ports or container names; check `docker ps` before `make up` or `make down`.

---

## 17. Build and run commands

All from the repository root (`make help` lists them). [CODE `Makefile`]

| Command | What it does |
| --- | --- |
| `make up` / `make down` | Start / remove the local stack (`PROFILES="scan search ai telemetry"`) |
| `make migrate` | goose up with `HTM_MIGRATE_DSN` (and `HTM_ENV`); TLS rules checked by `tools/migratedsn` |
| `make gen` | oapi-codegen (api, partner) + sqlc |
| `make gen-ts` | openapi-typescript → `apps/web/src/api/gen` |
| `make gen-check` | Regenerate and fail on any diff in generated directories |
| `make lint` | contracts-lint, events-lint, events-check, migrate-lint, `go vet`, golangci-lint |
| `make test` | `go test -race -count=1 ./...` in `apps/api` (unit tests; integration tests are behind the `integration` build tag) |
| `make test-integration` | Integration tests with throwaway Docker containers (MySQL, Redis, Redpanda), up to 40 min |
| `make test-contract` | Real handlers against the OpenAPI contract |
| `make web-verify` | pnpm install (frozen), typecheck, lint, Vitest with coverage, build |
| `make e2e` | Playwright fast suite, then real journeys with their own containers |
| `make verify` | `gen-check lint test web-verify` → prints `verify OK` |
| `make verify-fast` | `go vet` + race tests of the API |
| `make scan` | gitleaks + govulncheck |
| `make load-smoke` | k6 smoke against `BASE_URL` |
| `make ha-up G=…`, `ha-drill D=…`, `ha-test`, `ha-down` | Local HA stack and drills |
| `make prom-test` | Prometheus rule tests in Docker |
| `make doctor`, `make tools`, `make tools-check` | Tooling |

Binaries: `go build ./cmd/api`, `./cmd/worker`, `./cmd/htm-medico-bootstrap` in `apps/api`; web `pnpm build` (Vite, hidden source maps).

---

## 18. Testing strategy

[DOC `.claude/rules/testing.md`, `apps/api/CLAUDE.md`, DEVELOPER-GUIDE §3 step 7; CODE]
- **Go unit tests:** table-driven domain and service tests next to the code. 228 `_test.go` files in `apps/api`.
- **Go integration tests** (`//go:build integration`, `*_integration_test.go`): real MySQL, Redis, Redpanda, SeaweedFS through `internal/testutil/containers`; no database mocks. Examples: `internal/identity/authz_matrix_integration_test.go` (negative authorisation matrix), `internal/customers/*_integration_test.go`, `cmd/worker/*_integration_test.go`.
- **Contract test:** `internal/contracttest` validates real responses against `api.yaml` and route permissions against `x-permission`.
- **Web unit tests:** Vitest + Testing Library + vitest-axe next to components (`*.test.tsx`).
- **Browser tests:** Playwright `apps/web/e2e/*.spec.ts` (fast, no database) and `apps/web/e2e/real/*.spec.ts` (journeys with a real sign-in against their own containers: sign-in, users and roles, customers, customer files).
- **Other:** k6 smoke, Prometheus rule tests, HA drills, hook test cases (`.claude/hooks/tests`), CI gate tests (`infra/buildspec/tests`), `contracts/tools` tests.
- **Expectations:** a bug fix starts with a failing test; 80 % coverage floor on service and domain; negative authorisation tests for every route; one Playwright journey per module; `EXPLAIN` for each list query; concurrency tests where races are possible (e.g. 1,000 parallel numbers, 200 stock consumers planned).

---

## 19. Coding standards

Full rules: `.claude/rules/*.md` (loaded automatically by Claude Code for matching paths) and `docs/standards/`. The essentials:

**Go** (`.claude/rules/go.md`, `apps/api/CLAUDE.md`, `.golangci.yml`)
- `context.Context` first; wrap errors with `%w`; typed app errors → problem+json with a stable `code`.
- Transactions only in `service/`, short, without network calls; outbox for side effects.
- SQL only in `queries/` through sqlc; no `SELECT *`; always `LIMIT`; keyset pagination.
- Guarded updates, `version` columns, idempotency keys on retryable creates.
- golangci-lint v2 with gosec, depguard (domain purity, no testutil in production, no `os/exec`/`unsafe` without ADR), errorlint, bodyclose, noctx.

**React / TypeScript** (`.claude/rules/react-ts.md`, `apps/web/CLAUDE.md`)
- Generated API types only; one owner per state (Query / RHF + Zod / URL); no tokens or server data in browser storage.
- Permissions through `Can` / `usePermissions`; never compare role names.
- No `any`, no unexplained `!`, no `dangerouslySetInnerHTML`; named exports; `kebab-case` files, `PascalCase.tsx` components.
- Tokens only; UI matches the reference; WCAG 2.2 AA.

**Naming** (MASTER-PLAN §8.9): every artefact, topic, bucket, key alias and AWS resource carries `htm-medico-` (`internal/platform/naming`). Permission codes `module.action[.sub]`. Event types dotted lower case (`customer.created`), schema files `<type>.v<N>.json`.

**API contract** (`.claude/rules/openapi-contract.md`): edit the contract first, then `make gen gen-ts`; never hand-write API types; never edit `gen/`.

**Migrations** (`.claude/rules/sql-migrations.md`): your module's number range; forward-only; never edit an applied file; a migration may depend only on its own range or on migrations already on `integration`.

**Dependencies:** latest stable release, exact pin, upgrade in its own commit with `make verify` green; one-line justification for any new dependency, an ADR if it adds a capability (`CLAUDE.md`).

---

## 20. Multi-developer collaboration guidelines

Based on `CLAUDE.md`, `.claude/rules/git-workflow.md`, `docs/plan/WORK-LANES.md` and `docs/DEVELOPER-GUIDE.md`. Do not invent another process.

**Lanes and ownership**
| Lane | Owns |
| --- | --- |
| A Contracts, identity, helpdesk | `contracts/**` (only A edits it) and generated code, `internal/{identity,helpdesk}` |
| B AED register, then service | `internal/{assets,service,customers}` |
| C Shared mechanics, inventory | `internal/{platform,approval,notification,files,inventory}` |
| D Web app | `apps/web/**` except `e2e/**`; `src/shared` is D only |
| E Ops and quality | `infra/**`, `docs/runbooks/**`, `internal/testutil/**`, `apps/web/e2e/**`, CI |
| Project owner | `docs/specs/**`, `docs/adr/**`, and everything with AI in the product (`internal/agent/**`, P8.5) |

**Branches and claiming**
- Shared branch: `integration`. Task branches `feat/<task-id>-slug` from `origin/integration`. `main`, `dev`, `uat`, `prod` change only from `integration` by pull request after an AI review of everything new (skill `promote`) and human approval. Never push to them; never force push; never rewrite shared history.
- Claim a task by pushing your branch with its PROGRESS.md row set to `IN PROGRESS (name, date)`; check `git ls-remote --heads origin 'feat/<task-id>-*'` first. Never take a claimed task.
- Bring `integration` into your branch daily (`git merge origin/integration`, no rebase of pushed branches).

**Order of work per task:** approved spec → contract (lane A) → database → backend → frontend → tests → `make verify` → AI review `VERDICT: PASS` + stamp (`scripts/review-stamp.sh`) → PROGRESS.md → commit → merge into `integration`. Changes to `internal/identity`, `contracts/**`, migrations or `infra/**` go through a pull request to `integration` with one other developer's OK.

**Avoid collisions**
- Contract changes: ask lane A (PR comment or a one-line task in PROGRESS.md), wait for the merge, then `make gen gen-ts`.
- Database changes: only your module's migration range; never edit a merged migration; tell the team when a migration lands.
- Routes: each lane adds its own `Register<Module>` file in `internal/routes`; `routes.go` only calls them. Remove your lines from `contracttest/pending_operations.txt` when your routes land.
- Shared files (`go.mod`, `Makefile`, `.golangci.yml`) belong to lane E or need a justification; merge `integration` before merging.
- Frontend: one module per developer under `src/features/<module>`; shared UI only by lane D.
- Reuse what exists: `platform/listing` for lists, `platform/numbering` for numbers, `platform/idempotency`, `platform/audit`, `platform/outbox`, `src/shared` components, the approval engine for any second-person approval. The customers module is the most complete example of a business module end to end.
- Backward compatibility: API changes are additive inside `/v1`; event schemas additive only (`make events-check`); migrations expand → deploy → contract.
- Business rules: never guess. Write the question under "Owner actions" in PROGRESS.md and take the next task.
- Documentation: update PROGRESS.md (own rows only), the affected spec/ADR/runbook, and this file when its content changes.

---

## 21. Current implementation status

Status in the project's records is from `docs/plan/PROGRESS.md` (24 to 25/12/2026). "Verified here" means checked during this discovery on 28/12/2026.

### 21.1 Implemented and verified
What I checked myself (28/12/2026):
- Code for identity, customers, files, approval engine, notification, audit, outbox/queue/scheduler, retention, numbering/idempotency/listing exists and is wired in `cmd/api` and `cmd/worker` (read in source).
- 91 of 335 contract operations are registered (335 minus 244 pending lines).
- Go: `go vet ./...` and unit tests `go test -count=1 ./...` in `apps/api`, run offline (results in §21.6).

What the project records as verified with evidence (tests, review PASS) but I did not re-run: identity suite on real MySQL/Redis (129 of 130 passed, 1 expected skip), customers database tests, contract test, Playwright journeys (sign-in, users and roles, customers, files), TLS proof against local containers, HA drills (except two), Prometheus rule tests. [DOC PROGRESS]

### 21.2 Implemented but not fully verified
- KMS key provider and instance-role credentials: code only, never run against AWS.
- Audit checkpoints and audit partitions jobs: built, not live (bucket, key, account and first checkpoint missing).
- OpenTelemetry tracing: never run against a collector.
- Terraform: `validate` only, never applied. CodeBuild specs: never executed.
- Runbook steps: mostly "untested design".
- Web app: not built or tested here (Node 26 and `node_modules` were not available on this computer).

### 21.3 Partially implemented
- Approvals: engine and tables, no HTTP routes (P3-04b) and no screens (P3-06).
- Notification: service, adapters and worker sending; no settings routes (P3-03b), no inbox (P3-05d), SES/SMS not working.
- Files: built, but photo GPS stripping missing; retention of uploads waits for owner action 25.
- Retention: framework report-only; anonymisation of former users blocked (owner action 68).
- Identity: Turnstile missing; user history tab missing in the UI; several owner questions open (41 to 45).
- P0 governance: hooks and local AI review done; server-side review and gates need AWS.

### 21.4 Planned or documented but not implemented
- AED register (P4b), inventory (P5), service and helpdesk (P6): specs approved, contracts and events written, **no tables, no backend, no screens**.
- Procurement (P5.5), contracts and billing (P7), reports (P7.5), partner platform (P8), telemetry (P9), hardening (P10), SAP (P11): plan only, no spec.
- AI intake (P8.5): owner only.
- Search (Meilisearch) and live notices (SSE): P3-05c TODO. PDF worker: on an unmerged branch.
- Feature flags and kill switches (P2-04c): blocked, no spec.
- Customer portal screens and endpoints: need their own specs.

### 21.5 Missing or requiring clarification
See §26 and "Owner actions" in PROGRESS.md (actions 2 to 97, many open).

### 21.6 Checks run during this discovery
| Check | Command | Result |
| --- | --- | --- |
| Go vet | `cd apps/api && GOPROXY=off GOFLAGS=-mod=readonly go vet ./...` | exit 0 |
| Go unit tests | `cd apps/api && GOPROXY=off GOFLAGS=-mod=readonly go test -count=1 ./...` | exit 0: 56 packages `ok`, 24 without test files, 0 failures; this includes `internal/contracttest` (routes and permissions against the contract) |

Not run: `-race` (as `make test` uses), `make lint` (golangci-lint is not installed on that computer), integration tests (`-tags integration`), `make gen-check`, all web checks (Node 24 installed, the project needs 26; no `node_modules`), Playwright, `make up`/`make migrate` (other containers on the same computer), any AWS or CI step. **These are not verified here.**

---

## 22. Known limitations and technical debt

**Recorded by the project** (details in PROGRESS.md "Follow-ups from the reviews" and task rows):
- Contracts of P3, P4b, P5, P6 were merged after AI review only, without a second human approver; their open points (CONTRACT-OPEN) must be settled before the backends build on them.
- ~38 new event topics must exist outside dev before a worker deployment (`docs/runbooks/redpanda.md` §5a).
- Two HA drills not run (planned switch, stuck promotion); MySQL failover can stop writes when the replica holds half a transaction (ADR 0016 known gap); possible data loss on long replication breaks (owner action 49).
- Reads from a lagging replica are not detected (owner action 67).
- Redpanda client time-outs: a dead broker stalls publishing for 29 s (P1-07e).
- KEY-CHECK-2 remarks (worker has no `encryption_keys` readiness check, missing key versions checked only in `users`, ...).
- `files.sha256` kept after release (FILES-HASH).
- Cancelled browser requests logged as ERROR 500/503 (false alarms).
- Duplicate copies of form fields, `RequirePermission` and `use-submission` between customers and identity screens in the web app.
- CI: licence check fails on some licences (OFL-1.1 for Inter, ...); `make e2e` and `make prom-test`, `make ha-test` not in CI.
- govulncheck findings were reported earlier (22 to 23/12/2026); later dependency upgrades were made. Current state not verified here.
- Old review notes: CSRF same-origin check compares the host only, not the scheme.

**Found during this discovery** (architectural inconsistencies; no code was changed):
| Item | Evidence |
| --- | --- |
| `MASTER-PLAN.md` §3 still describes `chi` as router, `{items, page, total}` lists, `BIGINT` ids and `DATETIME(6)`. The code uses the standard library `http.ServeMux` behind `httpx.Router`, keyset `{items, nextCursor}`, `BINARY(16)` UUIDv7 and `DATETIME(3)`. §0.1 corrects the ids; `docs/standards/` match the code. Treat MASTER-PLAN §1 to §10 as background only. | `apps/api/go.mod` (no chi), `internal/platform/httpx/router.go`, contract `PageInfo` |
| MASTER-PLAN §4 names Ant Design; §0.1 corrects to shadcn/ui + Tailwind. The web app has no shadcn or Radix package: components are hand-written with Tailwind, CVA and tailwind-merge. | `apps/web/package.json`, `src/shared/ui` |
| `apps/web/CLAUDE.md` says "small UI prefs = Zustand"; Zustand is not installed (the one preference uses `localStorage` directly). MASTER-PLAN P1-02 mentions MSW mocks; MSW is not installed. | `apps/web/package.json`, `use-sidebar-pref.ts` |
| Two handler styles (generated strict server in identity; hand-written decoding with generated models in customers and files). | `internal/identity/http/routes.go`, `internal/customers/http/handler.go` |
| `internal/customers` imports `internal/identity/crypto` and `internal/identity/session` directly, not only through `identity/module.go`. No depguard rule checks cross-module imports (stated in `apps/api/CLAUDE.md`). | `internal/customers/module.go` |
| Identity spec names the bootstrap command `htm-medico-api bootstrap-admin`; the code has a separate binary `cmd/htm-medico-bootstrap`. | `docs/specs/identity.md` §6.3, `apps/api/cmd/` |
| `apps/api/CLAUDE.md` mentions a later `cmd/ingest`; it does not exist (planned P9). | `apps/api/cmd/` |
| Glossary defines Customer as "organisation or individual"; owner decision 22/12/2026 limits customers to organisations. Glossary "AI agent: our Claude-based agent" refers to owner-only work. | `docs/standards/glossary.md`, MASTER-PLAN §0.4.1 |
| PROGRESS.md says the old prototype is on `dev` at `ced65fd`; `origin/dev` now has one more commit (`788fbfb` "manage ui", 28/12/2026) on top of the prototype, not from `integration`, although the rule says `dev` changes only from `integration`. | `git log origin/dev` |
| `partner.yaml` lists `http://localhost:8081` as the local partner server; 8081 is also the default worker health address. No partner server exists yet. | `contracts/openapi/partner.yaml`, `cmd/worker/main.go` |
| ADR 0015 (PDF converter) is referenced in PROGRESS.md but exists only on `feat/P3-05b-pdf-worker`. | `docs/adr/` |
| Migration number `0008` is unused (no explanation found). | `apps/api/migrations/` |
| `docs/specs/pdpa-data-inventory.md` is still Draft, although other specs and legal drafts depend on it. | its status line |

**Performance concerns** [DOC]: the plan targets lists p95 < 300 ms, 200 concurrent stock consumers without overselling, 20,000 telemetry messages per second; only a k6 smoke (p95 0.84 ms on a laptop) has been run. Replica lag handling is missing.

---

## 23. Important dependencies

Exact versions are pinned in `apps/api/go.mod`, `apps/web/package.json` / `pnpm-lock.yaml`, `Makefile`, Dockerfiles and the compose file. Check them there; the list below is a guide. [CODE]

**Go:** `go-sql-driver/mysql` 1.11, `redis/go-redis/v9` 9.24, `twmb/franz-go` 1.22 (+`kadm`), `aws-sdk-go-v2` (s3, kms, imds, config), `oapi-codegen/runtime` 1.10, `getkin/kin-openapi` 0.154 (contract test), `prometheus/client_golang` 1.25, `go.opentelemetry.io/otel` 1.48, `golang.org/x/crypto` (Argon2id), `golang.org/x/text`.
**Go tools (Makefile):** oapi-codegen v2.9.0, sqlc v1.31.1, goose v3.30.2, golangci-lint v2.16.0, govulncheck v1.11.0, gitleaks v8.30.1.
**Web:** react 19.3, react-router-dom 7.18, @tanstack/react-query 5.108, @tanstack/react-table 8.21, react-hook-form 7.94, zod 4.6, i18next 27, openapi-fetch 0.17, tailwindcss 4.3, vite 8.4, typescript 6.0.3, vitest 5.1, @playwright/test 1.66, eslint 9.39 with `eslint-plugin-boundaries`, `jsx-a11y`.
**Runtime images:** mysql 8.4.13, redis 8.12.2, redpanda v26.2.2 (v26.3.2 in `infra/ha`; licence question ADR 0018), seaweedfs 4.59, clamav 1.5.5, meilisearch v1.60.2, qdrant v1.21.0, clickhouse 26.12.3.7, golang 1.27.5, distroless static-debian13.
Known upgrade holds: TypeScript 7 waits for `typescript-eslint`; ESLint 10 waits for the owner. [DOC PROGRESS]

---

## 24. Glossary

The project glossary is `docs/standards/glossary.md` ("use these words; no synonyms"). Most used terms:

| Term | Meaning |
| --- | --- |
| AED | Automated external defibrillator, the main tracked asset |
| Cabinet | Housing that holds an AED at a site (at most one AED) |
| Customer / Site / Contact | Customer company / its physical location / a person at either (personal data) |
| PIC | Person in charge at a site (`is_main_pic`) |
| Service visit | A technician's visit to a site (inspection, repair, replacement) |
| Helpdesk ticket | A request or fault report tracked against an SLA |
| SLA | Response and resolution targets on a working-hours calendar |
| Stock code / Warehouse / Stock ledger | Spare part or consumable identifier / place where stock is held / append-only record of every movement |
| Lot | A batch of a stock code with one expiry date |
| UEN | Singapore Unique Entity Number of a company (`customers.uen`) |
| PDPA, DPO, NRIC/FIN | Singapore personal data law, Data Protection Officer, identity numbers (blocked until the DPO gate) |
| Outbox | Table written in the same transaction as a change, relayed to Redpanda by the worker |
| DLQ | Dead-letter topic for messages that still fail after all retries |
| Blind index | Keyed hash of an encrypted value for exact lookup |
| Keyset pagination | Next page from the last row seen (`nextCursor`), not a page number |
| Step-up | Fresh TOTP proof before a sensitive action |
| Idempotency key | Client-chosen key that makes a retried create return the first answer |
| Spec gate | No module code before the owner approves its spec |
| Lane / Task id / Claim | Developer area / plan id such as `P4b-02c` / reserving a task by pushing its branch |
| Stamp | Record that the AI review passed for exactly the staged content |
| Digest | `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md`, the analysis of the prototype |
| Reference | `reference/aed-database-144.html`, the prototype and UI source of truth |
| DEC-n / OQ-n / owner action n | Numbered decisions in a spec / open questions in a spec / questions for the owner in PROGRESS.md |

---

## 25. References to important files and documentation

| Need | File |
| --- | --- |
| Rules for everybody | `CLAUDE.md`, `apps/api/CLAUDE.md`, `apps/web/CLAUDE.md`, `.claude/rules/*.md` |
| Where we are, what is next, owner questions | `docs/plan/PROGRESS.md` |
| Plan, phases, tasks | `docs/plan/MASTER-PLAN.md` §0 |
| Handover, lanes, process | `docs/plan/HANDOVER.md`, `docs/plan/WORK-LANES.md`, `docs/DEVELOPER-GUIDE.md` |
| Business rules | `docs/specs/identity.md`, `customers-sites-contacts.md`, `aed-register.md`, `inventory.md`, `service-helpdesk.md`, `p3-*.md`, `pdpa-data-inventory.md` |
| Prototype analysis | `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md`, `docs/requirements/PHASE-3-ENTITY-RELATIONSHIPS.md` |
| Company background | `docs/client/htm-medico-company-profile.md` |
| Decisions | `docs/adr/0001` to `0018` |
| Standards | `docs/standards/{api-design,database-design,ui-design,glossary,definition-of-done,security-pdpa}.md` |
| Operations | `docs/runbooks/*.md` |
| API contract and events | `contracts/openapi/api.yaml`, `contracts/openapi/partner.yaml`, `contracts/events/` |
| Unbuilt operations | `apps/api/internal/contracttest/pending_operations.txt` |
| API wiring | `apps/api/cmd/api/main.go`, `modules.go`, `internal/routes/`, `internal/app/handler.go` |
| Worker wiring | `apps/api/cmd/worker/main.go`, `modules.go`, `jobs.go`, `consumers.go`, `eventtypes.go` |
| Router and errors | `apps/api/internal/platform/httpx/router.go`, `problem.go`, `middleware.go` |
| Reference business module | `apps/api/internal/customers/` and `apps/web/src/features/customers/` |
| Schema | `apps/api/migrations/`, queries `apps/api/queries/`, `apps/api/sqlc.yaml` |
| Web entry | `apps/web/src/app/{providers,router}.tsx`, `src/app/layout/nav-config.ts`, `src/api/client.ts` |
| Design tokens | `apps/web/src/styles/`, `docs/standards/ui-design.md` |
| Local stack, CI, infra | `infra/compose/docker-compose.yml`, `infra/buildspec/README.md`, `infra/terraform/`, `infra/ha/` |
| Hooks and AI review | `.claude/hooks/`, `.claude/settings.json`, `scripts/review-stamp.sh`, `.claude/skills/review` |

---

## 26. Open questions and areas requiring confirmation

The authoritative list is "Owner actions" in `docs/plan/PROGRESS.md`. Highlights that block work:
1. **AWS and Cloudflare access** (owner actions 2, 3): blocks P0-08b, P0-09, P0-10b, P0-11, P1-07c and every real deployment.
2. **PDF worker placement** (action 29): blocks P3-05b, P4b-02g, P6-07.
3. **Inventory notes privacy** (action 94) before the first inventory migration; returns (93); opening count reload (95).
4. **AED past staff** (action 96) before P4b-02e.
5. **Service safety and privacy questions** (32 to 40, 46, 47) before P6-02c/d; helpdesk questions (52 to 60), SLA rule precedence (54) before P6-03b.
6. **Inbox events and retention periods** (74, 75) before P3-05d. Email/SMS providers (90).
7. **Database failover** choices (48, 49, 67, 78), backups (50), Redpanda licence (51).
8. ADRs 0011, 0012, 0013, 0016, 0017, 0018 still "Proposed"; PDPA data inventory still Draft; legal drafts unsigned.
9. Lane owners and the two approvers are not named (action 27); the team channel link is not in the repo.

Questions raised by this discovery (not in PROGRESS.md):
- Who maintains the `dev` branch commit `788fbfb` (28/12/2026), and should `dev` be reset to come only from `integration`? (needs owner; do not change it without approval)
- Should MASTER-PLAN §1 to §10 be marked superseded where they disagree with the code and standards (router, list shape, UI library, Zustand, MSW)?
- Is the direct import of `identity/crypto` and `identity/session` from `customers` accepted, or should a depguard rule and an identity interface cover it?
- Which developer company builds the system (the Genic Solutions inference in §1) and which domain will be used in production? [UNKNOWN]
- Was migration number `0008` skipped on purpose? [UNKNOWN]
