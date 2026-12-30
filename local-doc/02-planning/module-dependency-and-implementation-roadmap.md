# HTM Medico: module dependencies and implementation roadmap

> Private note (git-ignored). Read-only investigation, 28/12/2026.
> Labels:
> - **[CODE]** read in the Go/SQL/contract source on the local branch.
> - **[SPEC]** an approved spec in `docs/specs/`.
> - **[PLAN]** `docs/plan/*`.
> - **[DEV-UI]** the old `origin/dev` frontend (mock only).
> - **[INFERENCE]** my own reasoning.
> - **[OWNER]** a decision that belongs to the project owner.
>
> Nothing in this report is a business decision. Where I recommend something the owner must decide, it says so.

## 1. Executive summary

- **AED Register first is correct, but only a narrow slice, and behind one small gate.** AED registration needs no product master, no inventory, no warehouse, no technician and no contract.
  - The approved spec makes stock code and storage location typed text until P5.
  - Technician on a component is a free reference until P6.
  - Brand and model come from the register's own lookup list (`asset_lookups`).
  - [SPEC `aed-register.md` §4.1, §4.3, §5, §11]
- **What it does need already exists** [CODE]: customers and sites through the `customers.Sites` Go interface, identity and permissions, the audit log, the outbox, numbering (sequence `AED` seeded in `0301`), idempotency and files.
- **Before it can start:**
  1. **CONTRACT-OPEN (AED part)**: contract and spec gaps, owner action 96. [PLAN PROGRESS rows 73, 131]
  2. The `aed.*` and `cabinet.*` permission codes added to the identity catalogue. None are seeded today [CODE `migrations/0110`, `0411`].
  3. A transaction-aware "lock the site" method on the customers interface, which the spec's concurrency rules require and the interface does not yet offer [CODE `internal/customers/module.go` `Sites.Site(ctx,id)`; SPEC §10].
- **The existing sequence is mostly right, with four corrections** [WORK-LANES "Sequence and dependencies"; PROGRESS P4b/P5/P6 rows]:
  1. **Technicians:** the records depend only on identity, so they can be built before P4b finishes. Only *visits* need AEDs.
  2. **Inventory:** the catalogue and warehouses (P5-02b/c) do not depend on P4b at all (assets → inventory, never back). They can run fully in parallel, gated by owner action 94, not by AEDs.
  3. **Helpdesk tickets:** they do not need AEDs (AED is optional on a ticket, spec H2). Only "create a visit from a ticket" needs P6-02b.
  4. **Trackers, SIMs, QR codes, files, import and export (P4b-02d/f/g):** nothing on the critical path to service visits needs them. They can follow the core rather than block it.
- **The critical path to a usable service operation:**
  1. CONTRACT-OPEN (AED)
  2. P4b-02c AED tables
  3. P4b-02e AED core backend
  4. P6-02a/b visits
  5. P6-02c checklists (owner actions 32–36, 46, 47)
  6. P6-02d parts used (also needs P5-02d)
  7. P6-07 signature and report (needs the PDF worker, owner action 29)
  8. P6-09a screens
- **Old `dev` UI:** Contracts, Billing, PM schedules, Technician skills and Reports are fully built there against a mock. In the current project they have **no spec** (P7, P7.5), so the spec gate forbids building them now. [CLAUDE.md "Spec gate"]

## 2. Sources inspected and limitations

| Source | What I used | Evidence |
| --- | --- | --- |
| Approved specs | AED register (all sections), inventory (scope, rules, boundaries, decisions), service-helpdesk (scope, rules, rollout, decisions), customers (interface rules via PROJECT_CONTEXT) | `docs/specs/aed-register.md`, `inventory.md`, `service-helpdesk.md` |
| Plan | Task rows P3–P6, lanes, migration ranges, open contract points, owner actions 25–96 | `docs/plan/PROGRESS.md`, `docs/plan/WORK-LANES.md` |
| Code | Module list, customers interface, identity staff lookup, seeded permissions and sequences, share-lock queries, pending operations (250 lines) | `apps/api/internal/*`, `apps/api/migrations/*`, `apps/api/queries/*`, `internal/contracttest/pending_operations.txt` |
| Contract | Path groups and event schemas (89 files in `contracts/events`) | `contracts/openapi/api.yaml`, `contracts/events/` |
| Old dev UI | Form schemas, mock routes, cross-module wiring | `origin/dev:apps/web/src/app/install-mock-api.ts`, `modules/*/schemas`, `modules/*/mock.ts` (see `local-doc/01-discovery/dev-frontend-implementation-audit.md`) |
| Earlier notes | Module map, built status, discrepancies | `PROJECT_CONTEXT.md`, `local-doc/*.md` |

**Limitations:**
- I did not run anything: no build, tests or app.
- I read the specs as text. I did not read every contract operation body, only path groups and event names.
- I did not read the MASTER-PLAN phase text again; I relied on PROGRESS and WORK-LANES, which are newer.
- Contract counts (82 AED, 49 inventory, 38 service, 52 helpdesk) come from PROGRESS rows, not from my own count.
- The local branch was `dev-rohan` during this investigation. The files I read match `integration` content as far as I could see, but I did not diff the branches.

## 3. Existing module implementation status

| Capability | Go backend | Tables | Contract | Frontend (integration) | Old dev UI | Spec |
| --- | --- | --- | --- | --- | --- | --- |
| Identity: users, roles, permissions, MFA, sessions | **Built** (~59 routes) | 0100–0115 | yes | built | mock | Approved |
| Customers, sites, contacts, import/export | **Built** (34 routes) | 0400–0412 | yes | built | mock (no contacts module) | Approved |
| Files (upload, scan) | **Built** (4 routes) | yes | yes | used by customers | none | design note |
| Audit log, outbox, numbering, idempotency, listing, retention, scheduler | **Built** (platform) | 0001–0009, 0300–0340 | n/a | n/a | n/a | design notes |
| Approval engine | Service only; **routes TODO (P3-04b)** | 0320–0326 | yes (CONTRACT-P3) | none | none | design note |
| Notification | Service and worker; **routes TODO (P3-03b)** | yes | yes | none | none | design note |
| PDF worker | **Unmerged branch**, blocked by owner action 29 | n/a | n/a | n/a | n/a | ADR 0015 on branch |
| AED register (AEDs, cabinets, components, replace, links) | **None** | none (range 0500–0549 empty) | yes, 82 ops incl. trackers/SIM; 18 events | none | **mock** (AED full; cabinets data only, page placeholder) | Approved 23/12 |
| Trackers, SIM cards | **None** | none (0550–0599) | yes | none | none | Approved (same spec) |
| QR codes, asset files, asset import/export | **None** | none | yes | none | none | Approved |
| Inventory (stock codes, warehouses, ledger, adjustments) | **None** | none (0600–0699) | yes, 49 ops, 6 events | none | **mock** ("Products", Warehouses, Inventory) | Approved 23/12 |
| Technicians | **None** | none (0700–0799) | yes (4 paths) | none | **mock** (plus skills and certificates) | Approved 23/12 |
| Service visits, checklists, signatures, parts used | **None** | none | yes, 38 ops, 6 events | none | **mock** (visits, checklists, service catalogue) | Approved 23/12 |
| Helpdesk, SLA, intake, mailbox | **None** | none (0800–0899) | yes, 52 ops, 8 events | none | read-only mock tickets; SLA page has fixed values | Approved 23/12 |
| PM schedules | **None** | none | not found in contract groups | none | **mock** | **No spec** (P7 per service spec non-goals) |
| Contracts, coverage, invoices, payments, billing | **None** | none | none | none | **mock** | **No spec** (P7) |
| Procurement, quotations | **None** | none | none | none | placeholder | **No spec** (P5.5, P7) |
| Reports | **None** | none | none | none | placeholder | **No spec** (P7.5) |
| Assignments, Settings (general) | **None** | none | settings parts in P3/P6 contracts | none | placeholder | partly in P3/P6 specs |

Sources: [CODE] `apps/api/internal` has only `app, approval, contracttest, customers, files, identity, notification, platform, routes, testutil`. Migration ranges are from `WORK-LANES.md`. The rest is from [PLAN PROGRESS] and [DEV-UI audit].

## 4. Old `dev` frontend workflow findings (what users do, and what each screen needs)

All from `origin/dev`. This is mock behaviour, used as evidence of intent only.

| Workflow | Screen → hook → mock route | Data the action needs | Notes |
| --- | --- | --- | --- |
| Register an AED | `AedListPage` → `AedFormDialog` → `useSaveAed` → `POST /aeds` (`modules/aed/mock.ts`) | serial, brand (fixed list), model (text), optional **stockCode text**; optional customer + site + installation date, all or none (`aed.schemas.ts:63-89`) | New AED is `Available`; with a place it is installed at once. Stock code is matched to products by text only (`install-mock-api.ts:116`) |
| Allocate an AED | `AedAllocationDialog` → `PUT /aeds/:id/allocation` | customer, site (required) | `relationships.checkPlace` checks the site belongs to the customer |
| Retire / delete an AED | `RetireAedDialog`, `DeleteAedDialog` | reason | **Delete is mock only**; the spec forbids it (A11) |
| Cabinets | dashboard total only; `/cabinets` is the "Planned module" placeholder | `cabinet/mock.ts` has 11 routes, including `PUT /cabinets/:id/aed` | Coverage has `Cabinet: null` ("links to customers and sites by name only") |
| Product master | `ProductListPage` → `POST /products` | stock code, name, `takesInventory` | Product usage counts AEDs by stock code text |
| Warehouses and stock | `StockOverviewPage`, `ReceiptDialog`, `IssueDialog`, `AdjustmentDialog`, `TransferDialog` → `/inventory/*` | **productId + warehouseId required** on every stock line (`inventory.schemas.ts:28-87`) | Inventory hard-needs products and warehouses. No approval on adjustments (the spec requires one, A1) |
| Technicians | `TechnicianListPage` → `POST /technicians` | name, work email, skills | Technician is a separate record, **not linked to a user account** (the spec T5 proposes a link) |
| Service visit | `VisitFormDialog` → `POST /service-visits` | **customer, site, service type required**; technician optional; AEDs of that site optional (max N) (`service-visit.schemas.ts:56-62`) | Assign, reschedule, start, stop, cancel, notes, checklists; checklist chosen by AED brand (`findTemplate: checklistTemplateDirectory.findForBrand`) |
| PM schedules | `ScheduleListPage` → plan visit | customer, site, service type, technician, AEDs at site | Completing a visit updates the schedule (`onCompleted`) |
| Contracts | `ContractFormDialog` → `POST /contracts` | **customer + contract type required, site optional**; coverage of Site/AED/Service category/Service type | AED coverage only for `Active` AEDs |
| Invoices / payments | `InvoiceFormDialog` → `POST /invoices` | **contract required**; lines refer to service type or product | Payment requires an invoice |
| Helpdesk / SLA | read-only `GET /tickets`, `GET /tickets/sla-summary` | none | SLA status is a fixed pattern |

**What the dev UI confirms about dependencies** [DEV-UI, INFERENCE]:
- An AED needs a customer and site only when it is installed.
- An AED never needs a product or a warehouse; it does not need a cabinet either.
- Stock needs product + warehouse.
- A visit needs customer + site + service type, and needs AEDs only for scope.
- Billing needs contracts, and contracts need customers.

These match the approved specs, except where noted (delete, technician–user link, adjustment approval).

## 5. Business dependency matrix

Classification: **H** hard, **S** soft, **O** optional (one workflow only), **F** shared foundation, **R** historical/reference.

| Dependent capability | Depends on | Class | Reason and evidence |
| --- | --- | --- | --- |
| Register AED (available) | Brand/model lookup (`asset_lookups`) | H | A2 brand and model required; lists are owned by the register [SPEC §4.1, §5] |
| Register AED (available) | Customer/site | **none** | A5: a new AED enters as `available`, without a place |
| Allocate AED | Customer + Site (active, same customer) | H | A6, A7: set together; the site must be `Active` and belong to the customer [SPEC §2.1] |
| Allocate AED | Components (battery/pads expiry) | S | A12: unknown expiry → warning + reason, not a block; expired → block. Works without components, with a reason |
| AED | Product / stock code master | S (until P5), then O | `stockCode` optional typed text; from P5 a lookup [SPEC §4.1, §11] |
| AED | Warehouse | S | `storageLocation` typed until P5, then a warehouse id [SPEC §4.1] |
| AED | Cabinet | **O** | An AED can be without a cabinet (L4; `hasCabinet` filter) [SPEC §2.3, §6] |
| Cabinet | Cabinet stock code | H as text | B2: `stockCode` required, but typed text until P5 [SPEC §4.2, §11] |
| Cabinet ↔ AED link | AED + same customer + same site | H | L2, L6/DEC-9 |
| Replace AED | Two AEDs, components (A12) | H | R1, R2 |
| Retire AED | Tracker/SIM disposition | O | S10/DEC-6 applies only when a tracker or SIM is linked; with none, retire works |
| Component "technician" | Technician | R | Free reference until P6 [SPEC §4.3]; owner action 96 asks about leavers |
| AED "salesman" | Staff user | R | OQ-11 recommends a staff user; owner action 96 |
| Contract cover on AED | Contracts (P7) | O | Replace AED only warns until P7 [SPEC §11] |
| Stock movement | Stock code + warehouse | H | Every stock line has both [SPEC inventory §3.4–3.5; DEV-UI] |
| Stock adjustment | Approval engine + routes | H | A1, A3: a second person approves, fail closed [SPEC inventory §2] |
| Stock receipt | Procurement | **none** | Receipts exist without purchase orders; procurement is P5.5 [SPEC inventory §1] |
| Serial units in stock | AED register | **none** for inventory | T6: inventory holds no serial units; S2: inventory never calls assets |
| Technician record | Identity user (role `technician`) | S | T5 [PROPOSED]: a technician who uses the system has a user account |
| Service visit | Customer + Site (active) + service type | H | V2, V6 [SPEC service §2.2] |
| Service visit | AED/cabinet in scope | S (H for PM and Inspection, per owner action 37 recommendation) | V5: the scope is AEDs and cabinets at that site; owner action 37 is open |
| Service visit | Technician | S | It may be created unscheduled or unassigned (state diagram) |
| Complete visit | Approved checklist template | H | DEC-5: no checklist used before written technical approval; every item needs a result |
| Complete visit | Signature, PDF report | S | DEC-4: it may complete unsigned with a reason; the report PDF needs P3-05b |
| Parts used on visit | Inventory ledger + AED components | H | One transaction for stock, visit and AED [SPEC service §1; PROGRESS P6-02d] |
| Helpdesk ticket | Customer + site + contact | H | H2 |
| Helpdesk ticket | AED | O | H2: "AED not identified" is a normal state |
| Ticket SLA | SLA settings, calendars, teams | H | DEC-1/DEC-2: values come from Settings; owner action 54 |
| Ticket → visit | Service visits | O | H14 |
| Email intake | Mailbox adapter, files scan | H for intake only | P6-05, P6-06 |
| Contracts (P7) | Customer, site, AED, service types | H | DEV-UI contract and coverage schemas; no spec |
| Invoices (P7) | Contracts | H | DEV-UI `invoiceFieldsSchema.contractId` required; no spec |
| Reports (P7.5) | Completed transactions of all modules | H | Nothing to report before them; no spec |
| AED "last service" | `service_visit.completed.v1` | R | The asset module stores a copy from the event [SPEC service §8] |

## 6. Technical dependency matrix

| Module | Needs (Go interface / platform) | Exists? | Gap | Evidence |
| --- | --- | --- | --- | --- |
| assets (AED register) | `customers.Sites` / `Customers` | **Yes**, `Site(ctx,id)` returns `SiteRef{ID, CustomerID, Status, Archived}` | **No transaction-aware, share-locked site check.** The spec's §10 says "the customers interface checks the site in the same transaction with a shared lock". A `FOR SHARE` query exists for customers, but no site variant is exported. | `internal/customers/module.go:80-87`; `queries/customers/customers.sql:18-20`; SPEC aed §10 |
| assets | Identity: permission catalogue | Partly | `aed.*`, `cabinet.*`, `qr.*`, `device_unit.*` are not seeded (only identity, settings, audit and customer codes are) | `migrations/0110`, `0411`; PROGRESS AED open points |
| assets | Identity: active staff lookup (technician, salesman ids) | **Yes**, `IsActiveStaff` | Owner action 96 (leavers) | `internal/customers/service/ports.go:11`, `identity/lookups_integration_test.go` |
| assets | Numbering | `AED` (width 6) seeded | `CAB`, `QR` sequences missing (P4b-02c adds them) | `migrations/0301`; SPEC §15 |
| assets | Audit, outbox, idempotency, keyset listing | Yes | none | PROJECT_CONTEXT §6.6 |
| assets | Event schemas | Yes: 11 `aed.*`, 3 `cabinet.*`, `sim.*`, `asset.export.*` | No event for cabinet transfer, return, retire or status changes (open point); topics must exist outside dev | `contracts/events/`; PROGRESS AED open points |
| assets | Files | Built | Photos off until GPS stripping; PDF print of QR sheets needs P3-05b | SPEC §4.4; PROGRESS P4b-02g |
| assets | Inventory `ItemsByID`, `MarkItemUsed` | No (P5) | Soft: typed text until P5-02f | SPEC aed §11 |
| inventory | Approval engine + `SubmitTx` | Engine yes | Routes (P3-04b) needed for approve/reject | PROGRESS P5-02e |
| inventory | Files (pictures, imports) | Yes | none | PROGRESS P5-02c |
| inventory | Numbering prefixes `RLS`, `REV` | No | Not in spec yet (open point) | PROGRESS inventory open points |
| service | assets `GetAED`, `AEDsBySite`, `RecordComponentReplacement`, `SetOperationalStatus` | No | P4b-02e must export them | SPEC aed §11 |
| service | inventory issue interface | No | P5-02d; the ledger movement type for "part used" is undecided (open point) | PROGRESS service open points |
| service | customers interface + site lock | Partly | Same gap as assets | SPEC service §10 |
| service | notification | Service yes | Routes (P3-03b) only for settings; sending works | PROGRESS P6-02b |
| service | PDF worker | Branch only | Owner action 29 | PROGRESS P3-05b, P6-07 |
| service | file purposes `service_signature`, `service_visit_photo`, `checklist_approval` | No | Register in the file service | PROGRESS service open points |
| helpdesk | customers (contact), service (visit), scheduler | Partly | P6-03a/b; owner action 54 | PROGRESS P6-03b |
| web (integration) | generated client from contract | Yes | Screens follow routes (lane D) | WORK-LANES §2 |

**No foreign keys across modules** [SPEC aed §5]. Every cross-module check is a Go-interface call in the same transaction. That is why the site-lock gap matters: without it, A7 (site must be active) is open to the race that §10 lists.

## 7. AED-first scenario analysis

**Minimum workflow traced (dev UI → approved spec):**
1. Staff open the AED Database and press Add AED. They enter serial, brand and model, plus optional fields. → `POST /v1/aeds`, state `available`.
2. They allocate it: customer, active site of that customer, installation date, safety checks. → `POST /v1/aeds/{id}/allocate`, state `active`.
3. Later they transfer it, return it to stock, replace it or retire it.

| Dependency | Required before AED Register? | Reason | Minimum capability needed |
| --- | --- | --- | --- |
| Product / Model | **No** (brand/model lookup: **Yes, inside the register**) | Stock code is optional text until P5 [SPEC §4.1]. Brand and model come from `asset_lookups`, owned by the register [SPEC §5]. | Seed brand/model lookup values (migration in 0500–0549) plus `GET /v1/asset-lookups/{list}`. **No inventory stock-code master.** |
| Customer / Site | **Partial** | Needed only to allocate (A6, A7), not to create | Already built. Add a transaction-aware site check with a share lock to the `customers` interface (lane B owns `customers`). |
| Cabinet | **No** | An AED may have no cabinet (L4). Cabinets are the same module and come right after the AED core. | none |
| Inventory | **No** | Boundary table [SPEC §11]: "stock code, storage location and part details are typed; no stock is deducted, and the screen says so" | none |
| Warehouse / stockroom | **No** | `storageLocation` typed until P5 | none |
| Technician | **No** | Component `technician` is a free reference until P6 [SPEC §4.3]; technicians have no access until P6 (DEC-10) | If ids are used: `IsActiveStaff` (exists) plus the answer to owner action 96 |
| Contracts / coverage | **No** | P7; Replace AED only warns [SPEC §11, R3, R7] | none |
| File uploads | **No** for the core; Partial for photos and docs | P4b-02g; photos off until GPS stripping | Files built; GPS stripping before photos |
| Permissions | **Yes** | Every route needs a declared permission, or startup fails [CLAUDE.md principle 6] | Seed `aed.read/create/update/assign/replace/retire/release/export/import`, `cabinet.*`, and role grants per SPEC §7 |
| Audit logging | **Yes** | G2: every change audited with actor, time and reason | Built (`internal/platform/audit`) |
| Numbering | **Yes** | A1 `AED-nnnnnn` | `AED` seeded; `CAB` and `QR` added in P4b-02c |
| Outbox / events | **Yes** for writes | Events in the same transaction (ADR 0013) | Built; topics need creating outside dev |
| Contract gaps | **Yes** (gate) | PROGRESS: CONTRACT-OPEN (AED part) before P4b-02e | Lane A: missing endpoints, cabinet events, permission names; owner action 96 |

**Conclusion:**
- **Start:** the AED register can start now with the CONTRACT-OPEN AED part plus a permission seed.
- **Not first:** do **not** build Products, Warehouses or Inventory first because AEDs show a stock code. That is a soft text field by an approved decision.
- **Dev-UI behaviour not to copy:**
  - AED delete (forbidden by A11).
  - Allocation without safety checks (A12).
  - Text-matched product usage.

## 8. Minimum viable foundation capabilities

| Foundation | Status | Needed by | When | Size |
| --- | --- | --- | --- | --- |
| Domain permission catalogue (aed, cabinet, qr, device_unit, stock, warehouse, service_visit, technician, ticket, sla) | Missing | Every new module | With each module's first migration; AED set first | Small (identity migration + role grants; lane A owns the contract, the backend task adds codes per PROGRESS row 127) |
| Transaction-aware customer/site checks with share lock | Missing | assets (A7), service (V6), helpdesk | Before P4b-02e | Small (lane B owns `customers`) |
| Approval HTTP routes (P3-04b) | Missing | inventory adjustments, P3-06 screens, any approval-based flow | Before P5-02e | Medium (lane C) |
| PDF worker (P3-05b) | Built, unmerged; owner action 29 | QR print sheet (P4b-02g), service reports (P6-07) | Before P4b-02g / P6-07 | Merge only |
| File GPS stripping | Missing | AED/cabinet photos, visit photos | Before photos switch on | Small to medium |
| Event topics outside dev | Missing (~38 topics) | Any deployment with workers | Before uat | Ops (lane E) |
| Shared list/KPI/tab UI patterns in `apps/web` | Customer screens exist | AED Database, Cabinet Database, inventory, visits | Lane D, during P4b-02e | Medium; reuse customer screens, compare with the reference |
| Search indexer (P3-05c) | Missing | Search across AEDs etc. | Not needed for keyset lists | Defer |

Foundations that are **not** needed first: the stock-code master, warehouses, procurement, contracts, the SLA engine, search, live notices.

## 9. Recommended implementation sequence

Each phase lists why, prerequisites, unlocks, out of scope, parallel work, risks and acceptance. Task ids are PROGRESS ids.

### Phase 0: gates (days, lane A and the owner)
- **What:** CONTRACT-OPEN AED part, and the owner's answer to action 96.
- **Why:** PROGRESS makes it a hard gate before P4b-02e. The contract has no human approver yet.
- **Unlocks:** P4b-02e.
- **Out of scope:** the inventory part (it can follow in parallel, before P5-02b).
- **Acceptance:**
  - The contract and specs agree on endpoints, permission names and cabinet events.
  - `make gen gen-ts` is clean.
  - One other developer approves the contract PR (rule for contracts).

### Phase 1: AED register core (lane B), **first implementation**
- **Scope:**
  - P4b-02c tables for AEDs, placements, lookups, secrets and components, plus the `CAB`/`QR` sequences.
  - P4b-02e AED part: create, list (filters and summary), profile, edit (PATCH with version), allocate with A12 safety checks, transfer, return to stock, retire, availability, components (add, replace, battery-low), activity and placement history.
  - The exported Go interface `GetAED` and `AEDsBySite`.
  - Permission seed.
  - The customers site-lock method.
- **Why first:** it is on the critical path; service visits (P6-02b) hard-depend on it, and contracts and telemetry (P7, P9) need it later. Its prerequisites are all built.
- **Prerequisites:** Phase 0; P4a-02 (done); audit, outbox, idempotency (done).
- **Unlocks:** P4b-03a screens; P6-02b visits; P5-02f (later); cabinets.
- **Out of scope:**
  - Inventory stock codes and warehouses (typed text).
  - Trackers and SIMs (P4b-02d/f).
  - QR codes, files, import and export (P4b-02g).
  - Contracts.
  - AED delete.
- **Parallel:** lane C P3-04b; lane A CONTRACT-OPEN inventory part, then P6-03a; lane D shared list/KPI components and the AED screen shell against generated types; technician records (see Phase 3a).
- **Risks:**
  - The site-lock gap.
  - The contract was AI-reviewed only.
  - Five-secondary-index limit on `aeds`.
  - OQ-8, OQ-9, OQ-11–OQ-15, OQ-20 are lead points with defaults.
- **Acceptance:**
  - SPEC §13 tests for these endpoints: races (two allocations → one 409), negative authorisation per role (technician 403 before P6), A12 blocks and warnings, EXPLAIN for the list queries.
  - The `pending_operations.txt` lines are removed for the routes that landed.
  - `make verify` is green; AI review PASS; one other developer's OK (migrations).

### Phase 2: cabinets, cabinet–AED link, Replace AED (lane B), **second implementation**
- **Scope:** the rest of P4b-02e: cabinet register and lifecycle, `link-aed` (L1–L6), Replace AED (R1–R8), and the cabinet access read (`cabinet.read_access`, audited).
- **Why second:**
  - Replace needs two AEDs and the component checks from Phase 1.
  - The cabinet link needs AEDs at a site.
  - The dev UI shows cabinets as a central register; the dev page itself was never built.
- **Unlocks:** P4b-03a complete; the service visit scope can include cabinets.
- **Out of scope:** QR, trackers and SIMs.
- **Risks:** a cabinet event gap (Phase 0 must settle it); lock order (site → AEDs → cabinets).
- **Acceptance:** L1/L3 races; A16 `CABINET_NOT_EMPTY`; a cabinet key read is audited and `no-store`.

### Phase 3a (parallel with Phases 1–2): technician records (lane B or C, after P6-02a technician tables)
- **Why early:** technicians depend only on identity (T5, `IsActiveStaff`). Building them removes one item from the P6-02b critical path.
- **Out of scope:** visits, qualifications that block (LQ-1), zones.
- **Risk:** P6-02a is planned as one service-tables migration. Splitting it is a lead decision, not an owner decision.

### Phase 3: service visits (lane B), **third implementation**
- **Scope:** P6-02a and P6-02b: visits with guarded state changes, assign/accept/start/stop/cancel/reschedule, and notifications.
- **Prerequisites:** P4b-02e (hard: visit scope uses `AEDsBySite`); P3-03 (done).
- **Unlocks:** P6-02c, P6-04 ticket-to-visit, P6-09a.
- **Blocked by:** none for this part (owner actions 32–36, 46 and 47 block P6-02c/d; 37 affects completion rules).
- **Acceptance:** status races; technician scope "assigned" only; V6 (inactive site cancels open visits) through a customers event or interface.

### Phase 4 (parallel track, lane C): inventory foundation
- **Order:**
  1. P5-02b tables (**owner action 94 first**).
  2. P5-02c stock codes, warehouses, lots, levels.
  3. P5-02d ledger, receive, issue, transfer, reserve (**owner action 93**).
  4. P5-02e adjustments with approval (needs P3-04b; **owner action 95**).
  5. P5-02f the AED module uses stock codes and warehouses (needs P4b-02f per PROGRESS; I infer it really needs only P4b-02e/c for AEDs and cabinets, but PROGRESS links it to trackers and SIMs).
- **Why parallel:** inventory never calls assets (S2/T6), so nothing in P4b blocks P5-02b to P5-02e.
- **Unlocks:** P6-02d parts used; P5-03a screens.
- **Out of scope:** procurement, van stock (DEC-10), serial units.

### Phase 5: checklists, then parts used (lane B)
- **Order:** P6-02c (owner actions 32–36, 46, 47), then P6-02d (also needs P5-02d and the undecided ledger movement type).
- **Acceptance:** one transaction across stock, visit and AED component; a technician has no `stock.*` permission.

### Phase 6: trackers, SIMs, QR codes, files, import and export (lane B)
- **Order:** P4b-02d, P4b-02f, P4b-02g (PDF print needs P3-05b; photos need GPS stripping).
- **Why not earlier:** no service, inventory or helpdesk capability hard-depends on them.
- **Risk:** retire with devices (S10) only works fully after P4b-02f. Until then, "no devices recorded" is the only case, which is safe.
- **Owner/lead choice:** the alternative is to do this before Phase 3 if the business needs tracker records in the first release. The specs do not say which comes first.

### Phase 7 (parallel, lane A): helpdesk and SLA
- **Order:**
  1. P6-03a tables.
  2. P6-03b SLA engine (**owner action 54**).
  3. P6-04 tickets (owner actions 52, 55, 56; the visit link needs P6-02b).
  4. P6-05/06 intake and mailbox (owner actions 53, 57, 58; HTM's mail provider).
- **Why parallel:** tickets need customers, sites and contacts (built), not AEDs.

### Phase 8: screens and tests per module (lane D, then lane E)
- **Order:**
  1. P4b-03a after Phase 1/2.
  2. P5-03a after P5-02d/e and P3-06.
  3. P6-09a after P6-02d and P6-07.
  4. P6-09b and P6-09c.
  5. Then the test tasks P4b-04, P5-04, P6-08.
- **Rule:** each screen is compared with `reference/aed-database-144.html` (not with the dev UI).

### Phase 9 (needs specs first): contracts and coverage, PM schedules, billing, quotations, reports, procurement
- **Status:** no approved spec exists. The dev UI is evidence of intent only.
- **Order once specs exist:**
  1. Contracts and coverage (needs AEDs and service types).
  2. PM schedules (the service spec puts PM generation in P7).
  3. Invoices and payments (need contracts).
  4. Reports last.

## 10. Parallel development opportunities

| Track | Can start now? | Waits for | Collides with |
| --- | --- | --- | --- |
| Lane A: CONTRACT-OPEN AED part → inventory part → P6-03a | Yes | owner 96 (AED), 93–95 (inventory) | Only lane A edits `contracts/**` |
| Lane B: P4b-02c migrations | Yes (the migration is independent of the open contract points, except permission names) | — | migration range 0500–0549 only |
| Lane B: P4b-02e | After CONTRACT-OPEN AED part | site-lock method (lane B itself) | `internal/routes` own `Register<Module>` |
| Lane C: P3-04b approval routes | Yes | — | — |
| Lane C: P5-02b inventory tables | After owner action 94 and the inventory part of CONTRACT-OPEN | — | range 0600–0699 |
| Lane D: shared UI pieces for dense lists, KPI cards, tabs; AED screen shell | Yes, against generated types | real routes before integration testing | `apps/web/**` |
| Technician records | After P6-02a tables (could be split) | lead decision on splitting P6-02a | lane B workload |
| Lane E: topics outside dev, CI steps | Needs AWS | owner AWS access | — |

**Bottlenecks** [INFERENCE]:
1. **Lane B** owns assets, customers and service: AED core, cabinets, technicians, visits, checklists and parts all sit in one lane. Consider moving the technician records or P4b-02g to another lane (a lead decision).
2. **Lane A** is the only contract editor, and every gap fix goes through it.
3. **Owner answers:** 29, 32–36, 46, 47, 54 and 93–96 gate specific tasks.

## 11. Critical path

```
CONTRACT-OPEN (AED) ─► P4b-02c ─► P4b-02e (AED core ─► cabinets/replace) ─► P6-02a/b visits
   owner 96                                                                     │
                                                                                ▼
P3-04b ─► P5-02e        P5-02b (owner 94) ─► P5-02c ─► P5-02d (owner 93) ─► P6-02d parts used ◄─ P6-02c checklists (owner 32–36, 46, 47)
                                                                                │
                                                     P3-05b PDF (owner 29) ─► P6-07 signature/report
                                                                                ▼
                                                                         P6-09a screens ─► P6-08 tests ─► P6-10 go-live
```

The longest chain is lane B's AED → visits → checklists → parts, which joins the inventory ledger at P6-02d. The PDF worker and owner actions 29 and 32–36 are the most likely stalls.

## 12. Open decisions and blockers

| # | Decision / question | Module | Blocks? | Phase blocked | Recommended (from the docs) | Approver |
| --- | --- | --- | --- | --- | --- | --- |
| 96 | May a technician or salesperson who has left be named for past work? | AED | **Yes** (P4b-02e per PROGRESS) | 1 | Yes, for dates before the person left [PROGRESS] | Owner |
| CONTRACT-OPEN AED | Missing endpoints (battery-low set, QR reprint, cabinet status, export status, link histories); cabinet events; permission names; unchanged removed lookup values | AED | **Yes** | 1, 2 | Lane A settles | Lead + one developer |
| OQ-8, 9, 11–15, 20 | Operational status by hand, asset type overlap, salesman, archive with units, empty columns, serial across brands, delete, availability changes | AED | No (defaults given) | 1 | Spec §14.2 defaults | Lead (owner may override) |
| OQ-12 | Archive a site/customer with active units | AED / customers | No | 1 | Yes with a warning; lane A confirms (touches the customers spec) | Lead / owner |
| 94 | Receipt notes with names in the immutable ledger | Inventory | **Yes, before the first migration** | 4 | Separate erasable notes table | Owner + DPO |
| 93 | Reasons and roles for returns-location moves | Inventory | Yes | P5-02d | as drafted in PROGRESS | Owner |
| 95 | Reload an opening count after a cancelled approval | Inventory | Yes | P5-02e | Yes | Owner |
| CONTRACT-OPEN inventory | `RLS`/`REV` prefixes, `previousQuantity`, export events, `SubmitTx`, ... | Inventory | Yes | 4 | Lane A settles | Lead |
| 32–36, 46, 47 | Fault status, unit identification, photos, technician stock view, checklist selection, component type of a stock code, readiness without expiry | Service | **Yes** | 5 (P6-02c, P6-02d) | Recommendations in PROGRESS | Owner |
| 37–40 | Visits without assets, admin acting for a technician, repeated sign-off, contact details for technicians | Service | Partly | 3, 5 | Recommendations in PROGRESS | Owner |
| Ledger type for parts used | `consumption` reserved | Service / inventory | Yes | P6-02d | Lane C settles | Lead |
| 52–58 | Cancel/reopen, email category, SLA rule precedence, night cover, takeover, review undo, SPF/DKIM | Helpdesk | Yes (54 for P6-03b) | 7 | Recommendations in PROGRESS | Owner |
| 29 | PDF converter placement and limits | Platform | Yes | 6 (QR print), P6-07 | ADR 0015 on branch | Owner |
| 25 | File service values; photo GPS | Files | Partly | 6 (photos) | — | Owner |
| 90 | SES and SMS providers | Notification | Partly (production delivery) | 3+ | — | Owner |
| Spec gate P7, P7.5 | No specs for contracts, PM schedules, billing, quotations, reports | Several | **Yes** | 9 | Write specs; use the dev UI and the reference as evidence | Owner |
| OQ-19 | When SIM records are built | AED | No | 6 | Records and API in P4b; the tabs with the Inventory page in P5 | Lead |
| Phase 6 vs 3 order | Trackers/SIM before visits? | AED | No | 3, 6 | My inference: after visits; the business may prefer otherwise | Owner / lead |

## 13. Risks and architectural recommendations

1. **Cross-module transactions:**
   - **Risk:** assets and service must check a site in the *same* transaction (SPEC aed §10, service §10), but `customers.Sites.Site(ctx,id)` takes no transaction.
   - **Recommendation:** add a tx-aware, share-locked lookup to the customers module's exported interface. This changes no contract or table. Lane B owns `customers`, and the check should be confirmed in review.
2. **Contracts without a human approver:** all P4b, P5 and P6 contracts were merged after AI review only (PROGRESS rows 127–158). Settle CONTRACT-OPEN before code builds on them.
3. **Mock behaviour leaking in:** the dev UI allows AED delete, adjustments without approval, page-number paging, a bearer token and readable sequential URLs. None of these apply. Follow the specs and the existing customers module patterns (keyset, ETag/If-Match, Idempotency-Key, problem+json).
4. **Permissions:** add codes to the identity catalogue together with each module's first routes, or the router refuses to start. Prefer one seed migration per module in the identity range, as the customers module did (`0411`).
5. **Index budget:** `aeds` already has five secondary indexes (the standard's limit). Attach EXPLAIN output before adding filters.
6. **Lane B overload:** see §10. A lead decision; no change to architecture.
7. **Events:** cabinet movement events are missing (open point). Without them, search and service would show old sites for cabinets.
8. **Do not pre-build inventory for AEDs:** the spec deliberately keeps stock code and storage location as text until P5-02f. Building inventory first would delay the critical path with no AED benefit.
9. **Two handler styles exist** (strict server in identity, hand-decoding in customers and files). Pick the customers style for assets, which is the newer domain module, unless an ADR says otherwise. This is my inference; check `apps/api/CLAUDE.md` before starting.

## 14. Final recommendation

**Recommended first implementation:** the **AED Register core**:
- P4b-02c tables for AEDs, placements, lookups, secrets and components, plus the `CAB`/`QR` sequences.
- The AED part of P4b-02e: create, list and summary, profile, edit, allocate with A12 safety checks, transfer, return to stock, retire, availability, components, history, and the exported `GetAED`/`AEDsBySite`.
- Before it: the AED part of **CONTRACT-OPEN** and owner action 96.

**Why first:**
- **Business:** every downstream operation is about a registered, placed AED: visits, parts, contracts, telemetry, tickets that name an asset.
- **Technical:** all its prerequisites are built (customers, identity, audit, outbox, numbering, idempotency), and nothing it needs is unbuilt except permission codes and a site-lock method.
- **Ordering:** it is the head of the longest chain (AED → visits → checklists → parts).

**Minimum prerequisites:**
1. CONTRACT-OPEN (AED part), approved by one other developer.
2. Owner answer to action 96.
3. AED and cabinet permission codes seeded, with role grants per SPEC §7.
4. A transaction-aware, share-locked site check on the `customers` interface.
5. Brand and model lookup seed values.

**Second implementation:** cabinets, cabinet–AED link and Replace AED (rest of P4b-02e), then the AED/Cabinet Database screens (P4b-03a).

**Third implementation:** service visits (P6-02a, P6-02b), with technician records started earlier in parallel.

**Next implementation sequence:**
1. P6-02c checklists (after owner actions 32–36, 46, 47).
2. P6-02d parts used (after P5-02d).
3. P6-07 signature and report (after the PDF worker, owner action 29).
4. P6-09a service screens.
5. P4b-02d/f trackers and SIMs; P4b-02g QR codes, files, import and export; P4b-03b; P4b-04.
6. P5-02f and P5-03a/b inventory link and screens.
7. P6-03b → P6-04 → P6-05/06 helpdesk (lane A, in parallel from P6-03a).
8. P6-09b/c, P6-08, P6-10.
9. Specs, then contracts and coverage, PM schedules, billing, quotations, reports.

**Parallel work:**
- **Lane C:** P3-04b approval routes now, then inventory P5-02b → P5-02e (after owner actions 94, 93, 95).
- **Lane A:** the CONTRACT-OPEN inventory part, then helpdesk tables and the SLA engine (after owner action 54).
- **Lane D:** shared list, KPI and tab components and the AED screen shell.
- **Lane E:** event topics and CI steps when AWS access exists.

**Critical blockers:**
- Owner actions 96 (AED), 94 (inventory, before the first migration), 32–36, 46, 47 (checklists, parts), 54 (SLA) and 29 (PDF).
- CONTRACT-OPEN (AED and inventory parts).
- The missing domain permission codes.
- The missing transaction-aware site lock in the customers interface.
- No specs for P7 and P7.5 (contracts, billing, PM schedules, reports), so the dev UI for these cannot be ported yet.
