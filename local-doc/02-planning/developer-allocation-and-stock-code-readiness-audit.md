# Developer allocation and Stock Code readiness audit

> Private note (git-ignored). Read-only investigation, 28/12/2026. No code, contract, migration, branch or document was changed.
> Labels:
> - **Verified**: direct evidence in current code or approved docs.
> - **Inferred**: strongly suggested, not stated.
> - **Unknown**: cannot be established.
> - **Blocked**: needs an owner decision, approval or another developer's work.
>
> Line numbers are for the files as they are on the local branch `dev-rohan` (same commit as `integration`, `03b106d`). The old UI is `origin/dev` at `788fbfb`.

## 1. Executive summary

- **What Stock Code is** (Verified):
  - It is the **inventory catalogue (item master)**: one record per stock code (the SAP item number), used by every module. AEDs, cabinets, trackers, SIM cards, consumables, spare parts, signage, accessories and service items are all *types* of stock code.
  - It is **not** quantity, a warehouse balance or a stock transaction. Those are separate entities (balances, ledger) in the same `inventory` module.
  - Sources: `docs/specs/inventory.md:12-16` (scope), `:33-40` (rules I1–I7), `:86-105` (fields), contract schema `StockItemType` `contracts/openapi/api.yaml:16776-16779`.
- **"Spare Parts" is not a separate module** (Verified):
  - In the approved spec and the reference, "Spare Parts & Consumables" is the **Inventory page**, with tabs Items · SIM Cards · Trackers · Consumables & accessories · Stock Overview (`inventory.md:330-334`). `spare_part` is one item type of a stock code.
  - The Items tab is the catalogue; Consumables and Stock Overview are ledger screens.
- **Where it is managed:**
  - **Reference and spec:** Administration → Settings → "Stock codes" card (administrator only). The Items tab of Spare Parts & Consumables shows the same list, and an administrator can "Add stock code" there (`inventory.md:330-360`; `reference/aed-database-144.html:12091-12133`).
  - **dev UI:** Inventory → **Products** (`/products`), a "product" form with a stock code field (`origin/dev:apps/web/src/modules/product/*`).
  - The two UIs differ: see §10.
- **Can it be built before the AED Register?** **Yes, technically** (Verified):
  - The dependency is one way, assets → inventory (`aed-register.md:124`, S2).
  - The catalogue needs no AED, cabinet, warehouse, ledger, approval or procurement.
  - It needs identity permissions (not seeded yet), files (built, for pictures) and the import pattern (built for customers).
- **But it is gated** (Blocked):
  - The **inventory part of CONTRACT-OPEN** (lane A) and **owner action 94** are recorded as "before P5-02b", the inventory migration task (`docs/plan/PROGRESS.md:143`).
  - Action 94 concerns receipt notes in the ledger, not the catalogue. Whether a catalogue-only migration may go first is a **lead decision**.
  - The cabinet-type field of a cabinet stock code points at a list the AED module owns, which creates a dependency question (see §6.3).
- **AED Register and Cabinets** do not need Stock Code (Verified): stock code is optional typed text on an AED and required typed text on a cabinet until P5 (`aed-register.md:195, 227, 462+`; `inventory.md:485` Q-L12).
- **Recommendation for Rohan:** a gated version of Approach C. Start with the **Stock Code catalogue** (backend and Settings screen), *if* the lead approves the split and lane A closes the inventory contract points within days. Meanwhile prepare the AED migrations. Then **AED Register core**, then **Cabinets** (picking real cabinet stock codes), then **Spare Parts** stock screens (these need warehouses, the ledger and the approval routes).
- **Shubham (Customers, Sites):**
  - Built and DONE (P4a).
  - He owes Rohan **one interface addition**: a site lookup that runs in the caller's transaction with a shared lock (`internal/customers/module.go:85-87` has only `Site(ctx, id)`). He also owes an answer on OQ-12 (archive a site that still has AEDs).
- **Gaurav (Technician; Zones & Postal Codes):**
  - **Technician** has a contract (4 paths, `api.yaml:9384-9593`) and an approved spec, but no tables or backend. It depends only on identity, so it can start now. Splitting the technician tables out of P6-02a is a lead decision.
  - **Zones & Postal Codes** has **no spec, no contract, no tables and no dev UI page**. It is not a prerequisite for customers, AEDs or service (`customers-sites-contacts.md:60, 433`; `service-helpdesk.md:40`). It needs a spec approved by the owner before any code (spec gate).
- **Process conflict to resolve first** (Blocked):
  - The request says the `dev` UI has priority over the reference HTML.
  - `CLAUDE.md` ("UI/UX source of truth, owner rule 22/12/2026") and both specs say **`reference/aed-database-144.html` is the source of truth**.
  - The owner must confirm which rule applies, and record it in the specs, before screens are built.
- **Allocation conflict** (Blocked):
  - `docs/plan/WORK-LANES.md:10-14` puts `customers`, `assets` and `service` in lane B, and `inventory` in lane C.
  - The owner's allocation splits customers (Shubham), assets + inventory catalogue + spare parts (Rohan), and technicians (Gaurav).
  - The lane table needs updating so file ownership and the "two agents never write the same files" rule stay clear.

## 2. Original developer allocation (as given) and what it maps to

| Developer | Module (owner's name) | Project module / tasks | Lane today (WORK-LANES) |
| --- | --- | --- | --- |
| Shubham | Customer, Site | `internal/customers`, `features/customers`; P4a (DONE) | lane B (with assets and service) |
| Rohan | AED Database, Cabinets | `internal/assets`; P4b-02c/e, P4b-03a | lane B |
| Rohan | Stock Code | `internal/inventory` catalogue: `stock_items`, P5-02b (part), P5-02c (part), stock-code import, Settings card | lane C |
| Rohan | Spare Parts | Inventory page "Spare Parts & Consumables": warehouses, lots, balances, ledger, receipts, issues, reservations, adjustments (P5-02b to P5-02e, P5-03a) | lane C |
| Gaurav | Technician | `internal/service` technician part of P6-02a/b; screens part of P6-09a | lane B |
| Gaurav | Zones & Postal Codes | No module or spec. MASTER-PLAN §5 lists zones under `customers` (`docs/plan/MASTER-PLAN.md:224`) | none |

- **Inferred:** "Spare Parts" as a full module means most of the inventory module, not just a list. That is the largest item in Rohan's list.
- **Inferred:** "Zones" inside `customers` (MASTER-PLAN:224) would put Gaurav's work in Shubham's module. A boundary decision is needed.

## 3. Stock Code: business definition (evidence)

| Finding | Label | Evidence |
| --- | --- | --- |
| One catalogue ("product catalogue (stock codes): one master for every module") | Verified | `docs/specs/inventory.md:14` |
| A code is unique ignoring case; entered exactly as the SAP item number; fixed once created | Verified | `inventory.md:34-35, 38`; reference `:12094` "Fixed once created" |
| Only an administrator maintains stock codes | Verified | `inventory.md:36` (I3); permission table `:278+` (`stock_item.create/update/deactivate/import` administrator only) |
| Item types: `aed, cabinet, tracker, sim_card, consumable, spare_part, signage, accessory, service_item, other` | Verified | `inventory.md:103` (DEC-9 `:452`); contract `api.yaml:16776-16779` |
| Tracking derived from type: serial (AED, cabinet, tracker, SIM), lot (standard consumable), quantity (others), none (service) | Verified | `inventory.md:37` (I4); contract `StockTracking` `:16781-16784` |
| Type locked once the code is used, including by AEDs, cabinets, trackers and SIMs (reported through `MarkItemUsed`) | Verified rule; mechanism PROPOSED | `inventory.md:38` (I5) |
| Active/Inactive, never deleted | Verified | `inventory.md:40` (I7) |
| Separate from quantities: balances, ledger, lots and warehouses are other entities | Verified | `inventory.md:107-180` (§3.2–3.9), `:190-203` (tables) |
| Serial items (AED, cabinet, tracker, SIM) have **no** quantity here; their units are AED-module records | Verified | `inventory.md:64` (T6), DEC-6; `aed-register.md:123-124` (S1, S2) |
| Composition (parts list) and compatibility with models: a later slice | Verified | `inventory.md:25`, Q-L3 |
| dev UI: the "product" with `stockCode` as key; types `AED, Cabinet, Spare Part, Consumable, Accessory, Service Item, Other` | Verified (dev) | `origin/dev:apps/web/src/modules/product/schemas/product.schemas.ts:17-31`, `types/product.types.ts:2-10` |

**Answer:** Stock Code is a **product/item identifier in the inventory catalogue**, with the AED-related and spare-part identifiers as *types* within it. It is not a warehouse stock identifier and not a separate concept.

## 4. Stock Code: UI location and creation workflow

### 4.1 Reference HTML (`reference/aed-database-144.html`)
- **Navigation** (`:2248`): sidebar groups Asset Management (… Technicians, **Zones & Postal Codes**, …), Service Operations, **Inventory → Spare Parts & Consumables**, Commercial, **Administration → Settings**.
- **Settings page** (`:12115-12124`, `showSettings`, administrator only, otherwise "Settings are for an Administrator"):
  - A "Stock codes" card: "One list for AEDs, cabinets, SIM cards, trackers, consumables, signage and accessories. SAP is the source: upload the item list, or add one code."
  - Type filter, search, count, table (Stock code, Description, Type, Tracked by, Brand, Edit).
- **Add stock code** (`openScForm`, `:12091-12100`):
  1. An administrator opens Settings, or the Items tab, and presses "Add stock code".
  2. **Stock code\***: max 40, "Exactly as in SAP", 2–40 letters, digits, spaces, `-` `.` `_` `/`; refuses Excel-mangled values (`e+NN`).
  3. **Type\***: shows "Tracked by …", which follows the type. The type is locked when the code is in use (`scUsed`).
  4. **Description\***: max 120. **Brand**: optional, max 60.
  5. Save → "added to the stock-code list". Duplicate (ignoring case) is refused (`scFind`).
- **Upload** (`MU_DEF.stockcode`, `:12102-12105`): CSV with Stock Code\* (aliases Item No. …), Description\*, Type\*. Existing codes are skipped.
- **Use by other screens:**
  - A non-administrator who tries to add an item is told "Stock codes come from SAP and are kept by an Administrator" (`:11959`).
  - The cabinet form picks cabinet stock codes from the catalogue (`p92Codes`, `:12133`).
  - The reference's "Items" tab is "a view of the same list; adding and changing is done in Settings" (`:12129-12130`).

### 4.2 Approved spec additions (`inventory.md:342-360`, DEC-11 U-5)
- The form adds **Selling price (SGD)**, **Unit cost (SGD)** (an approved improvement), **Picture**, and **Cabinet type** (cabinet codes only).
- The Settings card also has "Upload pictures" and "Upload compositions" (`:358-360`). Compositions are a later slice (Q-L3).

### 4.3 dev UI (`origin/dev`)
- **Navigation:** sidebar group **Inventory → Products** (`/products`), permission `product:view` (`app/router/navigation.ts:229-242`). There is no Settings page (`/settings` is the "Planned module" placeholder).
- **Workflow:**
  1. On the Product list, "Add product" opens `ProductFormDialog`, then `POST /products` (mock).
  2. Fields: **Stock code\*** (max 40, cannot change after creation, unique ignoring case: `product/mock.ts:98-100`), Product name\*, Product type\*, Category (required for some types), Sub-category, Brand, Manufacturer, Model, Manufacturer part no., Unit of measure\*, Description, Notes (`product.schemas.ts:17-31`).
  3. Status change: Active / Inactive / **Discontinued** (`ProductStatusDialog`). Delete is refused when the product is in use.
  4. Product detail tabs: Overview, **Stock** (from the inventory module), activity; it counts AEDs with the same stock code text.
- **Who:** any role with `product:create` (dev permission model), **not administrator-only**.

## 5. Stock Code: backend, schema and contract status

| Item | Status | Label | Evidence |
| --- | --- | --- | --- |
| Contract operations | **Present**: `GET/POST /v1/stock-items`, `GET /v1/stock-items/summary`, `GET/PATCH /v1/stock-items/{id}`, `/deactivate`, `/reactivate`, `/levels`, `/lots`; inventory imports | Verified | `contracts/openapi/api.yaml:7304-7652`; permissions `stock_item.read` (3 ops), `.create` (1), `.update` (1), `.deactivate` (2), `.import` (5) |
| Schemas | `StockItemType`, `StockTracking`, stock item create/update with `cabinetType` (cabinet only, else 400) | Verified | `api.yaml:16776-16890` |
| Event | `inventory.item.changed.v1` | Verified | `contracts/events/inventory.item.changed.v1.json` |
| Contract review | AI review only, no second human approver; open points listed | Verified / Blocked | `PROGRESS.md:142`, "Open points of the inventory contract" `:341-350` |
| Tables | **None**. Range 0600–0699 is empty; planned `stock_items` with `uq_items_code(code_key)` | Verified | `apps/api/migrations/` (no 06xx); `inventory.md:192` |
| Go module | **None** (`internal/inventory` does not exist) | Verified | `apps/api/internal/` listing |
| Routes | 0 registered; all inventory operations in `pending_operations.txt` | Verified | `apps/api/internal/contracttest/pending_operations.txt` (250 lines) |
| Permissions in DB | Not seeded (identity seeds only identity, settings, audit and customer codes) | Verified | `migrations/0110_*`, `0411_*` |
| Frontend (integration) | None | Verified | `apps/web/src/features/` = customers, health, identity |
| Task rows | P5-02b database (owner action 94 first), P5-02c backend stock codes, warehouses, lots, levels, import; P5-03a screens | Verified | `PROGRESS.md:143-148` |

## 6. Stock Code dependencies: can it be implemented independently?

### 6.1 Question by question
| # | Question | Answer | Label | Evidence |
| --- | --- | --- | --- | --- |
| 1 | Without AED Register? | **Yes** | Verified | `aed-register.md:124` S2 (assets → inventory only); `inventory.md:411` |
| 2 | Without Cabinets? | **Yes**, except validating `cabinetType` (see 6.3) | Verified / Blocked | `inventory.md:93` |
| 3 | Without Spare Parts (stock screens)? | **Yes**: the catalogue is the base of the stock screens, not the other way | Verified | `inventory.md` §3.1 vs §3.4–3.5 |
| 4 | Needs catalogue or ledger? | It **is** the catalogue; the ledger is **not** needed | Verified | `inventory.md:190-203` |
| 5 | Needs warehouses? | **No** (warehouses are separate; levels per warehouse need them) | Verified | `inventory.md:107-117`; `/levels` operation |
| 6 | Needs products or another module? | No products module exists; the catalogue *is* the product list. Needs **identity** (permissions), **files** (picture), **audit**, **outbox** | Verified | §5 above; `inventory.md:96` |
| 7 | Shared services first? | Permission seed (missing); files (built); import pattern (built in customers); audit, outbox, idempotency, keyset (built) | Verified | PROJECT_CONTEXT §6.6 |
| 8 | Backend and UI independently? | **Yes**: the Settings card + form + upload, and the Items tab as a read view | Inferred | the spec screens are self-contained (`inventory.md:335-360`) |
| 9 | Deferred until inventory/spare-parts integration | "Available quantity" and "Expiry alerts" columns, item page Stock tab, lots, levels, KPI counts of AEDs/cabinets/trackers/SIMs (from the asset API), I5 type lock through `MarkItemUsed`, the report of AED/cabinet codes that match nothing (P5-02f) | Verified | `inventory.md:337-341, 361-365, 406, 485` |

### 6.2 Classification
- **Independent and buildable now** (after the gates in 6.3):
  - `stock_items` table.
  - Create, edit, deactivate, reactivate and list with search and type filter, plus summary.
  - Stock-code CSV import (dry run and commit).
  - Picture upload.
  - Settings "Stock codes" card and form.
  - The `ItemsByID` interface for other modules.
- **Buildable now, integrated later:**
  - `MarkItemUsed` (the interface exists, but nobody calls it until assets do).
  - The Items-tab KPI counts for AED, cabinet, tracker and SIM types (read from assets when they exist).
- **Needs another module first:**
  - Quantities, lots, levels, expiry and stock status (the ledger, P5-02d).
  - The AED/cabinet stock-code picker and the "unmatched codes" report (P5-02f, needs assets).
  - Composition and compatibility (later slice).

### 6.3 Gates and open points that touch the catalogue
| Gate | Why | Label |
| --- | --- | --- |
| CONTRACT-OPEN inventory part (lane A) | Recorded as "before P5-02b". Its catalogue-related items: permission names in `identity.md` (four placeholders), the export events, the import path per kind | Blocked (`PROGRESS.md:73, 341-350`) |
| Owner action 94 | Recorded "before the first migration" of inventory. The content is receipt notes in the ledger (`PROGRESS.md:265`), which does **not** touch `stock_items`. Whether a catalogue-only migration may go first is a lead/owner call | Blocked |
| `cabinetType` source | The spec says "value from the cabinet type list" (`inventory.md:93`); that list is `asset_lookups`, owned by assets (`aed-register.md` §5). Inventory must never call assets (S2). So either inventory keeps its own copy, the AED module owns the validation, or the field is free text until assets exist | Blocked (not addressed in either spec; my finding) |
| Selling price / unit cost visibility | `stock.read_cost` hides cost from office staff (DEC-10) | Verified, no gate |

## 7. AED Database, Cabinets, Spare Parts: dependency analysis

### 7.1 Status per module
| Module | dev UI | Reference HTML | Contract | Tables | Backend | Dependencies | Gates |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **AED Database** | Full mock: list with tabs, presets, filters, export; add/edit; allocate; retire; **delete** (`modules/aed/*`) | AED Database list, Add/Edit, Allocate wizard, AED profile, Replace, components, tracker, QR (`aed-register.md` §12) | 25 `/v1/aeds*` paths; 11 `aed.*` events (`api.yaml`, `contracts/events/aed.*`) | none (0500–0549) | none | customers/sites (allocate), identity, audit, outbox, numbering `AED` (seeded `0301`) | CONTRACT-OPEN AED part; owner action 96 (`PROGRESS.md:131, 267`) |
| **Cabinets** | Data layer and 11 mock routes, **no page** (`/cabinets` placeholder) | Cabinet Database, profile, link AED, QR codes (`aed-register.md` §12.6–12.7) | 17 `/v1/cabinets*` paths; 3 `cabinet.*` events | none | none | AED core (link-aed, A16); customers/sites; stock code **text** (required) | CONTRACT-OPEN: no events for cabinet transfer, return, retire or status (`PROGRESS.md:335`) |
| **Spare Parts** (inventory page) | Products, Inventory (stock overview, balances, movements, receipt/issue/adjust/transfer/reorder dialogs), Warehouses as separate menu entries | One page, 5 tabs; Warehouses not in the menu (`inventory.md:330-334`) | `/v1/stock-*`, `/v1/warehouses*`, `/v1/stock-adjustments*` | none | none | **Stock Code** (hard), warehouses (hard), approval routes P3-04b (hard for adjustments), files | Owner actions 93, 94, 95; CONTRACT-OPEN inventory part |
| **Stock Code** | see §4.3 | see §4.1 | see §5 | none | none | see §6 | see §6.3 |

### 7.2 The real dependency graph (Verified unless marked)
```
identity (permissions) ─┬─► Stock Code catalogue ─┬─► Spare Parts: warehouses ─► ledger, receipts, issues ─► adjustments (+ P3-04b approvals)
files, audit, outbox ───┘                         │
                                                  └─(soft, P5-02f)─► AED / Cabinet stock-code picker
customers.Sites (+ tx lock) ─► AED core ─► Cabinets (+ link-aed) ─► Replace AED
                                  └─► trackers, SIMs, QR (later)
```
- `AED → Cabinets` is hard for the cabinet–AED link (L2, L6) and Replace. A cabinet without an AED can exist (L4), but the cabinet code is in the same module and shares the lifecycle code.
- `Stock Code → AED/Cabinets` is **soft**: typed text until P5-02f (Q-L12, `inventory.md:485`).
- `Spare Parts → Stock Code` is **hard**: every stock line needs a stock code.
- **The proposed order `AED → Cabinets → Spare Parts → Stock Code` is wrong.** Stock Code comes before Spare Parts, and it is independent of AED/Cabinets.

## 8. Shubham: Customers and Sites

| Item | Status | Label | Evidence |
| --- | --- | --- | --- |
| Customers, sites, contacts, import/export, anonymise | **Built**, P4a DONE; 34 routes; screens in `apps/web/src/features/customers/*` (sites: `SiteDetailPage.tsx`, `SiteFormDialog.tsx`, `CustomerSitesPanel.tsx`) | Verified | `PROGRESS.md:89, 105-106`; `features/customers/` |
| Interface for other modules | `Customers.Customer(ctx,id)`, `Sites.Site(ctx,id)` returning `SiteRef{ID, CustomerID, SiteNo, Name, Status, Archived}` | Verified | `internal/customers/module.go:47-87` |
| Enough for AED allocation (A6, A7) and transfer (A14: same customer)? | **Data yes** (status + customer id). **Safety no:** the spec requires the site check "in the same transaction with a shared lock" (`aed-register.md` §10). `Site(ctx,id)` has no transaction parameter; a `FOR SHARE` query exists only for customers (`queries/customers/customers.sql:18-20`) | Verified gap |
| Archive or deactivate a site that has AEDs (OQ-12) | Open: "Yes with a warning; lane A confirms". Customers may not call assets (no cycles), so the warning would have to come from the screen calling the AED API | Blocked / Inferred |
| Site inactive → open visits cancelled (service V6) | Needs a customers event (exists: `site.*` events) consumed by service | Verified events exist (`contracts/events/site.*`) |
| Zones | Sites keep postal code + free-text zone override + reason only (DEC-2) | Verified (`customers-sites-contacts.md:60, 116, 433`) |

**Shubham's work that unblocks others:**
1. A transaction-aware site lookup with a share lock, exported in `module.go`. Rohan needs it before allocate/transfer goes live.
2. The OQ-12 answer with lane A.
3. Customer and site follow-ups already in PROGRESS.

He can do these **now and independently**.

## 9. Gaurav: Technician; Zones & Postal Codes

### 9.1 Technician
| Item | Status | Label | Evidence |
| --- | --- | --- | --- |
| Spec | Approved (service-helpdesk §2.1, §4.1): name, technicianId, work email/mobile (encrypted), status, optional `userId` (T5), capacities, qualifications | Verified | `service-helpdesk.md:52-57, 197-211` |
| Contract | `GET/POST /v1/technicians`, `GET/PATCH /v1/technicians/{id}`, `/activate`, `/deactivate`; `technician.read`, `technician.manage` | Verified | `api.yaml:9384-9593` |
| Tables / backend / screens | None (range 0700–0799 empty); P6-02a plans **one** migration task for all service tables | Verified | `PROGRESS.md:159` |
| Depends on | identity (user link, `IsActiveStaff` exists in `internal/identity`); encryption of work email/mobile (platform crypto, built) | Verified |
| AED Register depends on Technician? | **No.** Component `technician` is a free reference until P6; technicians get no register access until P6 (DEC-10) | Verified (`aed-register.md` §4.3, §7) |
| Service visits depend on Technician? | **Soft**: a visit can be unassigned; assignment needs an active technician (T3) | Verified |
| dev UI | Technicians list/detail/form, **skills**, **certificates**, **certificate types**, day/night **zones** (fixed list `Central, East, North, North-East, West`) | Verified (`origin/dev:modules/technician/types/technician.types.ts:3-4`) |
| Differences from the spec | The spec has "qualifications (name, expiry)"; it **leaves out day and night zones** (zone module) and geofencing | Verified (`service-helpdesk.md:211`) |
| Gates | Service contract open points (403 vs 404 for other technicians' records; no name/phone search); splitting P6-02a is a lead decision | Blocked (`PROGRESS.md` "Open points of the service contract") |

**Can start now:** yes, technician tables and backend, after the lead agrees to split P6-02a and lane A fixes the 403/404 text.

### 9.2 Zones & Postal Codes
| Item | Status | Label | Evidence |
| --- | --- | --- | --- |
| Spec | **None**; explicitly a "later zone module" | Verified | `customers-sites-contacts.md:26, 433`; `service-helpdesk.md:40` |
| Contract / tables / backend | None (only site `zoneOverrideName/Reason`) | Verified | `api.yaml:15228-15287` |
| dev UI | **No page**; only the fixed zone list on technicians | Verified |
| Reference HTML | **Has a page**: nav "Zones & Postal Codes" (`:2248`), sections around `:10907, :10954`; the Technicians page header says "Zone coverage, job capacity, qualifications and geofencing" (`:1486`) | Verified |
| Prerequisite for others? | **No** for customers, AEDs and service in the first release; yes for technician allocation by zone (later) | Verified |
| Module placement | MASTER-PLAN §5 lists zones under `customers` (`MASTER-PLAN.md:224`), not under service | Verified / Blocked (boundary decision) |
| Data | MASTER-PLAN mentions a postal-code dataset of about 0.9 MB in the prototype (`:611`); licence and source not established | Unknown |

**Can start now:** only as **spec work** with the architect, to be approved by the owner. No code before approval.

## 10. dev UI vs reference HTML vs contract

> **Priority conflict:** the request gives `dev` priority. `CLAUDE.md` and the specs give the reference priority. The rows show both; the "Decision" column names what the owner must settle.

| Feature / workflow | dev branch UI | Reference HTML | Backend contract | Gap / decision |
| --- | --- | --- | --- | --- |
| Where stock codes are created | Inventory → Products → Add product | Administration → Settings → Stock codes (and Items tab, administrator) | `POST /v1/stock-items` (`stock_item.create`, administrator) | **Decision:** menu location. The spec follows the reference |
| Who may create | anyone with `product:create` | administrator only | administrator only (DEC-10) | dev differs from the spec. Security and authorisation follow the backend |
| Stock code field | required, max 40, immutable, unique ignoring case | same, plus SAP hint, character rule, Excel guard | `stockCode` 2–40 with character rule | dev lacks the character rule (minor) |
| Type list | 7 types: AED, Cabinet, Spare Part, Consumable, Accessory, Service Item, Other | AED, AED Cabinet, Standard Consumable, Tracker, SIM Card, Signage, accessory types, Other accessory | 10 codes: aed, cabinet, tracker, sim_card, consumable, spare_part, signage, accessory, service_item, other | dev has no tracker/SIM/signage; the contract wins for stored values. **Decision:** screen labels |
| Tracking method | not shown | "Tracked by" derived from type | `tracking` derived, read-only | dev lacks it |
| Category / sub-category / manufacturer / model / manufacturer part no. / notes | present | earlier wizard only; superseded by the final form | **not in the contract** | **Decision:** keep dev's extra fields? They need a spec and contract change (lane A) |
| Name vs description | "Product name" + description | Description\* (SAP Item Description) | `description` required, 120 | label difference |
| Selling price, unit cost, picture, cabinet type | not present | price in a later section; picture; cabinet type for cabinet codes | in the contract (unitCost hidden without `stock.read_cost`) | dev lacks them |
| Statuses | Active, Inactive, **Discontinued** | Active/Inactive (`status!=='Discontinued'` appears in older code) | `active`, `inactive` | **Decision:** Discontinued is not approved |
| Delete | refused when in use | no delete | no delete (I7) | consistent |
| Upload from SAP | not present | CSV with aliases | inventory imports | dev lacks it |
| Items list | Product list: stock code, name, type, status, … | Items tab: KPIs, filters, quick filters, columns incl. Available quantity | `GET /v1/stock-items`, `/summary` | quantities need the ledger |
| AED form stock code | optional text; product usage matched by text | AED form shows stock code (`REF 11352`) | optional text (P4b) | consistent until P5-02f |
| Cabinet form stock code | cabinet data layer only, no page | picked from the catalogue (`p92Codes`, `:12133`) | required text (P4b) | **Decision:** a picker from the start (needs Stock Code first) or text until P5-02f (Q-L12) |
| AED delete | allowed for in-stock AEDs | not allowed | no delete endpoint (A11) | dev behaviour must not be ported |
| Spare Parts navigation | three menu entries: Products, Inventory, Warehouses | one entry, five tabs; Warehouses not in the menu | — | **Decision:** menu structure |
| Stock adjustment | direct, no approval | typed "Approved by" | approval by a second person (A1, U-1) | the backend rule wins |
| Technician zones | day/night zones from a fixed list | zone coverage on the Technicians page | not in the contract | waits for the zone spec |
| Zones & Postal Codes page | none | present | none | needs a spec |

## 11. Developer-wise implementation matrix

| Developer | Module | Current status | Dependencies | Can start now? | Blockers |
| --- | --- | --- | --- | --- | --- |
| Shubham | Customer | **Built** (P4a DONE): backend, screens, import, export | identity, files | Yes (follow-ups) | none for others |
| Shubham | Site | **Built**; interface `Sites.Site(ctx,id)` | customers | **Yes**: add a tx-aware share-locked site lookup for assets | OQ-12 answer (lane A, owner may override) |
| Rohan | Stock Code | Contract present, **no tables or backend**; dev mock "Products" | identity permission seed, files, audit, outbox | **Conditionally** | CONTRACT-OPEN inventory part; owner action 94 (scope to clarify); `cabinetType` source; UI priority decision |
| Rohan | AED Database | Contract present (25 paths, 11 events), **no tables or backend**; dev mock full | customers.Sites (+ lock), identity permission seed, numbering `AED` | **Conditionally**: migrations (P4b-02c) yes; P4b-02e after the gate | CONTRACT-OPEN AED part; owner action 96; Shubham's site lock |
| Rohan | Cabinets | Contract present (17 paths), **no tables or backend**; dev has no page | AED core (link, replace); stock code text or catalogue | After AED core | cabinet events missing (CONTRACT-OPEN); picker decision |
| Rohan | Spare Parts | Contract present, **no tables or backend**; dev mock full | **Stock Code** (hard), warehouses, ledger, P3-04b approval routes (for adjustments), P3-06 inbox screens | No | owner actions 93, 94, 95; CONTRACT-OPEN inventory; P3-04b (lane C); size |
| Gaurav | Technician | Contract present (4 paths), **no tables or backend**; dev mock with skills, certificates, zones | identity (`IsActiveStaff`), platform crypto | **Yes**, after the lead splits P6-02a | 403/404 contract text; zone fields wait |
| Gaurav | Zones & Postal Codes | **Nothing** (no spec, contract or tables); the reference has a page | customers (sites' postal code), technicians | Only spec work | spec gate; boundary (`customers` per MASTER-PLAN:224); postal dataset source (Unknown) |

## 12. Recommended implementation sequence

### 12.1 Approaches compared
| Approach | For | Against | Verdict |
| --- | --- | --- | --- |
| **A**: AED → Cabinets → Spare Parts → Stock Code | Follows the earlier lane plan; AED is on the path to service visits | **Wrong order**: Spare Parts cannot come before Stock Code. Ignores the owner's Stock Code instruction. Cabinets would be built with typed codes and fixed up later (P5-02f) | Reject |
| **B**: Stock Code first, then AED and the rest | Owner's instruction; independent; small (one table, about 7 operations, import, one Settings screen); cabinets and AEDs can use a real picker from the start, removing the later "unmatched codes" step | Gated by the inventory contract points and owner action 94; the `cabinetType` source is unresolved; delays AED by the catalogue's duration | Good if the gates clear quickly |
| **C**: independent parts in parallel across developers | Uses all three developers; respects one-way dependencies | Needs clear file ownership (WORK-LANES lanes no longer match the allocation); more integration points | **Recommended**, with B's order inside Rohan's queue |

### 12.2 Recommended roadmap
**Before anyone codes (days):**
- **Owner:**
  - Decide the UI source of truth (dev vs reference; §10) and record it in the specs.
  - Confirm the new allocation, and update `WORK-LANES.md` lanes and file ownership.
  - Answer action 96, and say whether action 94 blocks a catalogue-only migration.
  - Decide the `cabinetType` source and whether cabinets pick stock codes from the catalogue at once.
- **Lane A** (the contract editor): close CONTRACT-OPEN AED and inventory parts, starting with the catalogue-related items (permission names, export events).

**Rohan:**
1. **Stock Code catalogue**:
   - Backend: the `stock_items` migration in 0600–0699, the identity permission seed for `stock_item.*`, `ItemsByID`, and the six stock-item operations (no levels or lots yet).
   - Stock-code import, picture via files.
   - Screens: the Settings "Stock codes" card and form, as decided in step 0.
   - Out of scope: warehouses, the ledger, quantities, compositions.
2. In parallel with the end of step 1: **AED migrations** (P4b-02c), which don't wait for the AED contract points except permission names.
3. **AED Register core** (P4b-02e, AED part): create/list/profile/edit, allocate (with Shubham's site lock), transfer, return, retire, components. The stock code is a picker from the catalogue if the owner chooses that in step 0; otherwise text.
4. **Cabinets**: register, lifecycle, link-aed, Replace AED. The cabinet stock code is required, ideally picked from catalogue codes of type `cabinet`.
5. **Spare Parts**: warehouses, then ledger operations, then adjustments. The last needs lane C's P3-04b and owner actions 93/95. Then the Spare Parts & Consumables page. This is large; consider handing the ledger to lane C as WORK-LANES planned.

**Shubham** (now, independent):
1. A tx-aware share-locked site lookup in `customers` `module.go`, before Rohan's allocate goes live.
2. The OQ-12 answer with lane A.
3. Customer follow-ups.
4. Later, if the owner confirms that zones live in `customers` (MASTER-PLAN:224), the zone tables in his module, with Gaurav supplying the spec and data.

**Gaurav** (now, independent):
1. Technician records (tables, backend, screens) after the P6-02a split, without zones.
2. In parallel, draft the **Zones & Postal Codes spec** with the architect: postal-code directory, zone mapping, technician coverage. The owner approves it before code.
3. Later, visits (P6-02b) once AED core exists, if the owner assigns them to him.

**Integrate later:**
- P5-02f (AED/cabinet codes against the catalogue, if the text option was chosen).
- Items-tab counts from the asset API.
- `MarkItemUsed` calls from assets.
- Technician zones after the zone spec.
- Parts used on visits (P6-02d).

**Do not start yet:**
- Spare Parts ledger and adjustments (owner actions 93–95, P3-04b).
- Zones code (no spec).
- Technician zones, skills and certificates beyond the spec's qualifications.
- dev-only fields (category, sub-category, Discontinued) without a spec and contract change.
- Porting AED delete or the dev UI's direct adjustments.

## 13. Parallel development opportunities

| Track | Who | Starts | Needs from others |
| --- | --- | --- | --- |
| Stock Code catalogue | Rohan | after lane A's catalogue points and the action 94 clarification | lane A contract; permission seed |
| AED migrations | Rohan | now | none |
| Site lock interface | Shubham | now | none |
| Technician records | Gaurav | after the P6-02a split | lead decision; lane A 403/404 text |
| Zone spec | Gaurav + architect | now | owner approval |
| Approval routes P3-04b | lane C | now | none |
| Contract fixes | lane A | now | owner actions 94, 96 |

## 14. Blockers and pending owner decisions

| # | Decision | Affects | Blocks | Approver |
| --- | --- | --- | --- | --- |
| D1 | UI source of truth: dev branch or `reference/aed-database-144.html` (CLAUDE.md currently says reference) | all screens | all screen tasks | Owner (record in specs and CLAUDE.md) |
| D2 | New developer allocation vs WORK-LANES lanes and file ownership | all | parallel work without collisions | Owner / lead |
| D3 | Does owner action 94 block a catalogue-only inventory migration? | Stock Code | Rohan step 1 | Owner + DPO / lead |
| D4 | `cabinetType` on a stock code: its own list, validation in assets, or free text | Stock Code, Cabinets | the cabinet stock-code form | Lead (owner may override) |
| D5 | Pick stock codes from the catalogue in AED/cabinet forms from the start, or keep Q-L12 (text) | AED, Cabinets | AED/cabinet forms | Owner |
| D6 | Keep dev-only product fields (category, sub-category, manufacturer, model, part no., Discontinued)? | Stock Code | the form, if kept | Owner; then lane A contract change |
| 96 | Leavers named on past work | AED | P4b-02e | Owner |
| 93, 95 | Returns location rules; reload of an opening count | Spare Parts | P5-02d, P5-02e | Owner |
| OQ-12 | Archive a site with active AEDs | Site, AED | the archive warning | Lane A (owner may override) |
| Zone spec | Content, data source, module placement | Zones | all zone code | Owner |
| P6-02a split | Technician tables before the other service tables | Technician | Gaurav step 1 | Lead |
| CONTRACT-OPEN | AED and inventory parts | AED, Cabinets, Stock Code | P4b-02e, P5-02b | Lane A + one developer |

## 15. Risks and integration considerations

1. **UI rule conflict** (D1): building from the dev UI breaks the written owner rule. Building from the reference ignores the new instruction. Either way, screens could be rejected in review.
2. **Lane and ownership drift:** WORK-LANES says one person owns `assets`, `service` and `customers` together. The new allocation splits them. Without an update, two developers may edit `internal/customers` or `internal/routes` at once.
3. **Spare Parts size:** Rohan's list includes most of inventory (ledger, partitions, reconciliation, approvals). That is much more work than Stock Code, so the schedule risk sits with Rohan.
4. **Dependency cycle trap:** cabinet type validation and the Items KPI counts tempt inventory to call assets. The spec forbids that (S2). Keep reads screen-side or one-way.
5. **dev mock behaviour** (delete AED, direct adjustments, non-admin stock codes, readable sequential ids, page paging): must not reach the backend. The backend rules come from the approved specs.
6. **Contracts without a second human reviewer** (P4b, P5, P6): fix CONTRACT-OPEN before code depends on them.
7. **Site lock gap:** without it, an AED can be allocated to a site that is being deactivated (the race named in `aed-register.md` §10).
8. **Integration branch rule:** all work goes through `feat/<task-id>-slug` from `integration`. Migrations, contracts and identity changes (permission seeds) need one other developer's OK in a PR.

## 16. Final recommendation: what Rohan should implement first, and why

**First: the Stock Code catalogue** (backend and the Settings "Stock codes" screen), *once* three quick gates are cleared:
1. Lane A closes the catalogue items of CONTRACT-OPEN.
2. The owner or lead confirms that action 94 does not block a `stock_items`-only migration.
3. The owner decides D1 (UI source) and D4/D5 (cabinet type, picker).

**Why:**
- **The owner asked for it.**
- **It has no dependency on AEDs, cabinets, warehouses or the ledger** (one-way assets → inventory, S2).
- **It is small and self-contained:** one table, about seven operations, an import and one screen.
- **Spare Parts cannot start without it,** and Cabinets need a stock code (required).
- **Building it first lets AED and cabinet forms pick real codes** instead of typed text, which removes the later P5-02f clean-up.

**While those gates are open:**
- Write the AED migrations (P4b-02c), which don't depend on them.
- Ask Shubham for the site-lock method.

**Then:**
1. AED Register core.
2. Cabinets (with link and replace).
3. Spare Parts stock screens, after warehouses, the ledger and the approval routes exist.

**If the gates don't clear within a few days:** switch the order and do the AED Register core first (Approach A for that part only). It is equally independent, and its gate (CONTRACT-OPEN AED part + action 96) may clear sooner.

Nothing should be implemented until the owner approves this sequence.

## Sources inspected
- **Specs:** `docs/specs/inventory.md` (full catalogue, screen and decision sections), `aed-register.md` (§1–§11, §14), `service-helpdesk.md` (§1, §2.1, §4.1, §13), `customers-sites-contacts.md` (zone lines).
- **Plan:** `docs/plan/PROGRESS.md` (rows 73, 126–174, open points 331–360, owner actions 25–96), `docs/plan/WORK-LANES.md`, `docs/plan/MASTER-PLAN.md` (lines 224, 611).
- **Code and contract:**
  - `apps/api/internal/` listing and `apps/api/internal/customers/module.go`.
  - Migrations `0110`, `0301`, `0411` and the share-lock query in `apps/api/queries/customers/customers.sql`.
  - `contracts/openapi/api.yaml`: path groups and permissions, `StockItemType` and `StockTracking`.
  - `contracts/events/` listing.
- **Reference HTML:** `reference/aed-database-144.html` lines 1486, 2248, 4635–4707, 8112–8485, 11959, 12080–12135.
- **dev UI** (`origin/dev`, read via the scratch copy from the earlier audit): `modules/product/*`, `modules/inventory/schemas/*`, `modules/technician/*`, `app/router/navigation.ts`, `app/install-mock-api.ts`.
- **Branches:** local `dev-rohan` = `integration` = `main` = remote `feature/customer-dev` (`03b106d`); `dev` and `Rajan` = `788fbfb`; `dev-shubham` = `989f73a` (old prototype base). Checked with `git ls-remote` (no fetch).

**Not done:** no build, test or app run; the reference was read as text only.
