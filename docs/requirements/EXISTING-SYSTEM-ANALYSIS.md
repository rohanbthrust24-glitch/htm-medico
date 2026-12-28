# Existing System Analysis — AED Management System HTML Prototype

| | |
| --- | --- |
| Source | `reference/aed-database-144.html` (read-only) |
| SHA-256 | `4d87075f06396fa654ca5c1630225be6e202855253bb52325c0a65c130a4bc37` |
| Size | 4,725,606 bytes · 13,520 lines · title "AED Database — AED Management System" |
| Prototype version | v144 (the file's own change markers run from Phase 1A … v144) |
| Analysed | 18/12/2026 |
| Status | Reference digest. **Not** an approved requirements specification. |

This document is the digest of the prototype that later phases work from. It records
what the prototype shows and how mature each part is. It does not decide requirements.
Items in §8–§10 need business answers before they are built.

---

## 0. How the prototype was inspected

| Method | Coverage |
| --- | --- |
| Static reading of markup, CSS and the ~400 section/version comments in the script | Whole file (comments, view markup, CSS tokens, routing, persistence keys, action routing) |
| Headless Chrome run of a **scratch copy** with an added read-only probe script (the original was never opened for writing; checksum verified before and after) | Every sidebar entry (22), every list tab, every primary action button, first record of every list, every profile tab |
| Second scratch run with the `NAV_OFF` switch turned off in the copy | Dashboard and Reports & Analytics (disabled in the delivered prototype) |
| Targeted runs of secondary forms | SIM, tracker, stock receipt/adjustment, QR generation, zone, SLA override, hold reason, work order, credit hold, allocation, QR linking |

**Limits of this inspection**

- Forms were opened and their fields recorded. **Saving was not exercised.** Where this
  document says a form saves, that comes from the code and its comments.
- Not every row-menu action, every combination of filters or every error message was run.
- Behaviour that depends on time (SLA clocks, overdue states), generated telemetry or
  file uploads was read from code, not observed end to end.
- The prototype's clock is fixed: its "today" is **14/09/2026**. All counts quoted
  below (e.g. "55 AEDs") are sample data, not requirements.
- The prototype refers to source documents that are **not available** here (see §10.1).

### Classification used in this document

| Code | Meaning |
| --- | --- |
| **I** | Implemented in the browser: working logic that saves to browser storage (`localStorage` / IndexedDB). There is no server behind it. |
| **S** | Simulated: logic runs on generated or seeded data (telemetry, API events, trend history, offline capture, live SLA timers). |
| **U** | UI-only: displays or derives information; no state change of its own. |
| **P** | Placeholder: toast-only action ("… opens here"), or a `demo()` dialog with no real form. The prototype **hides** most of these at runtime (§9). |
| **H** | Hidden/disabled: code is present but switched off by a later patch. |
| **N** | Not verifiable from static inspection or the headless run; needs business confirmation. |

**A visible button does not mean the behaviour exists**, and nothing in the prototype
exists on a server. Every "I" item still has to be specified and built in the Go API.

---

## 1. Module inventory

| # | Module | Menu group | Entry screen(s) | Maturity |
| --- | --- | --- | --- | --- |
| 1 | Dashboard (operations command centre) | Asset Management | `viewDashboard` | **H** (switched off; code present, rich) |
| 2 | AED Database (AED asset register) | Asset Management | `viewList`, `viewProfile` | I |
| 3 | Cabinets (cabinet asset register) | Asset Management | `viewCabList`, `viewCabProfile` | I |
| 4 | QR Codes (standalone QR pool) | reached from AED/Cabinet lists | `viewQr` | I |
| 5 | Asset Map | Asset Management | `viewAssetMap` | S (schematic map, simulated tracker data) |
| 6 | Customers (+ Customer Insights) | Asset Management | `viewCustomerList`, `viewCustomerInsights`, `viewCustomerProfile` | I |
| 7 | Sites | Asset Management | `viewSiteList`, `viewSiteProfile` | I |
| 8 | Technicians | Asset Management | `viewTechList`, `viewTechProfile` | I |
| 9 | Zones & Postal Codes | Asset Management | `viewZones` | I |
| 10 | Contracts (PM contracts) | Asset Management | `viewContractList`, `viewContractProfile` | I |
| 11 | Leasing | Asset Management | `viewLeaseList`, `viewLeaseProfile` | I |
| 12 | Reports & Analytics | Asset Management | `viewReports` | **H** (switched off; 19 report views in code) |
| 13 | Service Visits (jobs, planned visits, work orders) | Service Operations | `viewVisitList`, `viewVisitProfile` | I + S |
| 14 | Helpdesk Tickets (with SLA engine) | Service Operations | `viewHelpdeskList`, `viewHelpdeskProfile` | I + S |
| 15 | RMA cases | Service Operations | `viewCaseList` (type RMA) | I (no sample cases) |
| 16 | AED Activation cases | Service Operations | `viewCaseList` (type AED Activation) | I (no sample cases) |
| 17 | API Events (integration event log) | Service Operations | `viewApiEvents` | S (read-only log of seeded events) |
| 18 | Service Programmes (programme → IO/PO → batch → units) | Service Operations | `viewProgList`, `viewProgProfile` | I + S |
| 19 | SLA & Service Configuration | Service Operations | `viewSlaPolicies` | I |
| 20 | Spare Parts & Consumables (items, SIMs, trackers, consumables, stock) | Inventory | `viewProductList`, `viewProductProfile`, `viewStock` | I |
| 21 | Quotations | Commercial | `viewQuotList`, `viewQuotProfile` | I |
| 22 | Invoices (+ SAP payment status, credit hold) | Commercial | `viewInvList`, `viewInvProfile` | I |
| 23 | Settings (administrator lists, stock-code master) | Administration | `viewSettings` | I (shown to the Administrator only) |
| — | Movement History | not in menu | `viewMoveHist` | N (view exists; not reached in the run) |
| — | Warehouses, Stock Transactions | not in menu | `viewWarehouses`, `viewStockTxns` | **H** (routed to Stock Overview / Items) |
| — | Payments, Customer Credit Control | not in menu | `viewPayList`, `viewCreditList` | **H** (v73: "credit control and payment entry are not part of this system"; routes land on Invoices) |

---

## 2. Navigation hierarchy

### 2.1 Sidebar (as rendered by v144, signed in as Administrator)

```
Asset Management
├── Dashboard ................ hidden (NAV_OFF) — any link lands on AED Database
├── AED Database [count]
├── Cabinets [count]
├── Asset Map
├── Customers [count]
├── Sites [count]
├── Technicians
├── Zones & Postal Codes
├── Contracts [count]
├── Leasing [count]            (inserted after Contracts, v63)
└── Reports .................. hidden (NAV_OFF) — any link lands on AED Database
Service Operations
├── Service Visits [n overdue]
├── Helpdesk Tickets [n critical]
├── RMA [count]                (moved under Helpdesk, v75)
├── AED Activation [count]
├── API Events                 (inserted by the Phase 5 patch)
├── Service Programmes
└── SLA & Service Config
Inventory
└── Spare Parts & Consumables [count]
    tabs: Items · SIM Cards · Trackers · Consumables & accessories · Stock Overview
Commercial
├── Quotations [count]
└── Invoices [count]
Administration                 (group and item hidden unless the user is Administrator)
└── Settings
```

There are no nested submenus in the sidebar. Second-level navigation is done with
**tabs and segmented buttons inside each page** (§3).

The sidebar collapses to a 64 px icon rail with tooltips (button at the bottom, state
saved in the browser) and collapses automatically below 1180 px.

### 2.2 Header

Breadcrumb · global search box ("Search AED, serial, customer, site, cabinet…",
`/` shortcut) · notifications bell (**P**: toast "4 AEDs overdue · 1 API issue · 1
fault reported") · help (**P**: toast "Help centre opens here") · user menu (switches
between two hard-coded users: *Rachel Tan — Service Coordinator* and *Admin User —
Administrator*). Global search results were not observed in the headless run (**N**).

### 2.3 Deep links (hash routes)

The prototype keeps the current view in the URL hash, e.g. `#/aed`, `#/aed/AED-000063/<tab>`,
`#/cabinets`, `#/cabinet/CAB-00195`, `#/contract/<id>/<tab>`, `#/lease/<id>`,
`#/programme/PRG-…/<tab>/BATCH-…`, `#/technician/TECH-…`, `#/technicians`, `#/zones`,
`#/rma`, `#/activation`, `#/qr-codes`, `#/spare-parts/(items|sims|trackers|stock|transactions)`,
`#/reports/<id>`. Shareable, bookmarkable record and tab URLs are an established expectation.

---

## 3. Screen inventory

Notation: **KPIs** = clickable summary cards; **Tabs** = list tabs with counts;
**Quick filters** = toggle chips; **Filters** = filter dropdowns in the filter bar;
**Columns** = default table columns.

### 3.1 AED Database — list (`viewList`)
- **KPIs**: Total AEDs, Active, Available, Service due ≤30d, Service overdue, Battery low / replace, Pads expiring, AED API issues.
- **Tabs**: All AEDs · Active AEDs · Available AEDs · Retired / replaced.
- **Search**: AED, serial, customer, site, cabinet, stock code.
- **Filters**: Customer, Site, Brand, Model, Operational status, Device health, AED API, Battery, Pads, Service status, PM contract, Cabinet ID, Installation date, Technician, Location status. Applied filters show as removable chips.
- **Columns (Active/All)**: AED, Serial number, QR code, Customer / Site, Cabinet ID, Device health, Battery, Pads, AED API, PM contract, Last service, Next PM.
- **Columns (Available)**: AED ID, Brand / model, Serial, QR code, Battery, Pads, Warranty, Storage location, AED API, Condition, Availability, row action **Allocate**.
- **Table tools**: density (Comfortable/Compact), column chooser, column presets (Standard, Service, Compliance, Inventory), sortable headers, pagination 25/50/100, row selection.
- **Page actions**: QR codes, Refresh, Export (CSV — I), Mass upload (I), Add AED (I).
- **Bulk bar** (Create Service Job, Assign Technician, Update Contract, Transfer, Export, Decommission): **P — hidden at runtime**.
- **Row menu**: View AED, Edit AED, Create service job, Create inspection, Replace component, View location.
- Retired/replaced units show which unit replaced them, and the other way round (v120–v122).

### 3.2 AED profile (`viewProfile`)
Header actions: Edit AED, Replace AED (v120), Link a QR code, Add photos, Link tracker (AED with tracker support).
Tabs:
| Tab | Content |
| --- | --- |
| Overview | identity, stock code/description, warranty (customer + factory), purchase/order details (DO No., Customer PO No., SO Confirmation No., Salesman), Support team, ID code (SAP), Connection type, Geo-location, Shelf life expiry, PM report references 1–4, site photos (close-up, from afar), composition check |
| Location | location sources (registered, installation GPS, tracker), comparison threshold, address/floor/zone/exact placement, capture/verification metadata, location change history; Open in Google Maps / Directions |
| Tracking | tracker (Barra Edge / Digital Matter) timeline and playback when a tracker is linked (S) |
| Components | composition check (stock codes that must be present vs recorded), battery/pads cards with expiry and remaining life, replacement history; Add / Replace from stock (v89, v132) |
| Service & Inspections | service history (job, technician, contract, result, battery, pads, AED test, report, attachments) and inspections (checklist, PDF, photos, GPS, signature) |
| Contracts | current contract link, purchaser/bill-to (v89), contract history |
| Cabinet History | current cabinet assignment and movement history |
| API / Premedic | external registration, sync status, field-by-field mismatch table with "source of truth", API call log (S) |
| Documents | uploads with category, start/end/reminder dates (files in IndexedDB) |
| Activity | merged timeline filtered by Service, Components, Cabinet, Contract, API, Documents, Administration |

### 3.3 Cabinet Database — list (`viewCabList`) and profile (`viewCabProfile`)
- **KPIs**: Total cabinets, Active, Available, Service overdue, Inspection due ≤30d, Inspection overdue, No PM contract, Fault / attention.
- **Tabs**: Active Cabinets · Available Cabinets.
- **Filters**: Customer, Site, Cabinet model, Cabinet type, Cabinet status, Current AED, With AED / Empty, PM contract, Service status, Inspection status, Installation date, Technician.
- **Columns**: Cabinet, Cabinet type, QR, Customer, Site / location, Current AED, Cabinet status, Contract (via AED), Last service, Last inspection, Next service. Available tab: Cabinet ID, Model, Serial, QR, Cabinet type, Condition, Storage location, Warranty, Availability + Allocate.
- **Actions**: QR codes, Refresh, Export, Mass upload, Add Cabinet. Bulk bar **P (hidden)**. Row menu: View cabinet, Edit cabinet, View QR, Allocate cabinet.
- **Profile tabs**: Overview (stock code, locked/key, linked AED, contract and next service read from the AED inside), Location, Current AED, AED History (assignment and change log with photos/signature), Service & Inspections (inspection fields: condition, AED present, correct AED, QR readable, alarm), Contracts, Components (composition check; Add, Add extra item), Documents, Activity.
- Rule shown in code: cabinet status is the recorded physical condition, never derived from service dates or telemetry; the cabinet's contract comes from the AED inside it.

### 3.4 QR Codes (`viewQr`)
Tabs All / Available / Linked / Void; columns QR code, Status, Linked to, Batch, Generated, Linked; actions Generate QR codes (How many, Batch note), Download print sheet, Link, Reprint, Unlink, Void. QR images are generated in the browser by an embedded encoder (ISO/IEC 18004).

### 3.5 Asset Map (`viewAssetMap`)
Toggle AEDs / Cabinets / Both; KPIs: Total AEDs, Total cabinets, Online / reporting, Movement alerts, Offline / no recent data, Location exceptions; filters: Asset type, Customer, Site, Asset status, Tracker status, Movement status, Location exception, Contract, Last seen; quick filters; location tolerance (m); side list of assets with last-seen time. **The map is a schematic SVG of Singapore, not a real map (S).**

### 3.6 Customers — list, Insights, profile
- **List KPIs**: Total customers, Active customers, AEDs, Cabinets, Active contracts, Overdue service, Expiring ≤90 days.
- **Tabs**: All customers · Active · Attention required · Inactive; sub-tabs Customers | Insights.
- **Quick filters**: No active contract, Overdue service, Critical asset issues, Contract expiring ≤30/≤60/≤90 days, SAP ID pending (filter Pending/Recorded, v140).
- **Columns**: Customer, SAP Company ID (editable in the row, v119), Classification, Customer type, Primary contact, Account owner, Sites, AEDs, Cabinets, Active contracts, Open service issues, Customer status.
- **Actions**: Export, Show archived, Mass upload, Upload SAP IDs, Add Customer.
- **Row menu**: View, Edit, Add site, Add contact, Upload document, AEDs in AED Database, Cabinets in Cabinet Database, Export customer record, Reactivate, Archive.
- **Insights** (U): KPIs (active customers, annual contract value, average value, sites, AEDs, cabinets, renewals ≤90 days, overdue customers); tables of expiring contracts and customers needing attention.
- **Profile tabs**: Overview · Billing (several billing organisations, one default, v116) · Purchaser (several purchasers, one default) · Sites · AEDs · Cabinets · Spares (spares given under contracts/leases, on hand/used) · Contracts · Service & Inspections · Contacts · Financial / Value · Commercial (credit terms, manual hold, overdue invoices, payments, quotations) · Documents (categories: Customer Agreement, Contract, Quotation, Purchase Order, Service Document, Compliance Certificate, Insurance, Correspondence, Other) · Activity · Service Configuration · Managed accounts (v83) · Site conversion (v117, when the customer was a site).

### 3.7 Sites — list and profile
- **KPIs**: Total sites, Active sites, Sites with/without contract, AEDs/Cabinets across sites, Service due ≤30 days, Service overdue, Sites with open issues.
- **Tabs**: Operational · All · Active · Attention Required · Critical · Temporarily Closed · Inactive · Decommissioned.
- **Filters**: Customer, Site status, Clearance required, Site type, Industry, Region, Service owner, Has AED, Has cabinet, Active contract, Contract renewal, Service status, Site health, Open jobs, Open tickets, counts of AEDs/cabinets/areas; quick filters (No active contract, Service overdue, Due ≤30 days, Critical AED, Cabinet offline, Open critical ticket, Renewal ≤90 days, No recent service).
- **Columns**: Site, Customer, Site status, Address / postal code, Site contact, Site clearance, Areas / sub-sites, AEDs, Cabinets, Contracts, Last service, Next service, Open tickets, Site health.
- **Actions**: Export, Map view, Show archived, Mass upload, Add Site. Row menu: View, Edit, Create contract, Create service visit, Create helpdesk ticket, Add contact, Open map, Export site record.
- **Profile actions**: Create service visit, Create contract, Edit site, **Convert to customer** (v117–v119), Archive, Add site representative.
- **Profile tabs**: Overview (site access: clearance, PPE, working days/hours, delivery instruction, special instructions; zone and technicians; service and ticket counters) · Areas / Sub-sites (list/tree) · AEDs · Cabinets · Contracts · Service Visits · Helpdesk Tickets · Contacts (several PICs, v99) · Location (asset coordinates, GPS mismatch) · Documents (Site, Floor Plan, Contract, Service, Inspection, AED, Cabinet, Compliance, Risk Assessment, Access Instructions, Emergency Plan, Warranty, Other) · Activity.

### 3.8 Technicians
List columns: Technician Name, Technician ID, Work Mobile, Status, Day Shift Zones, Night Shift Zones, Geofencing, Jobs assigned; filters by zone/status/geofencing; actions Export, Performance report (**broken**: routes to Reports, which is switched off, so it lands on AED Database), Add Technician. Row menu: View profile, Edit, Set Inactive. Profile: details, shift zones, daily/weekly job capacity, residence and residence zone, geofencing (Start/Stop Job radius, outside-boundary behaviour), emergency contact, qualifications and passes (Add qualification, Add pass).

### 3.9 Zones & Postal Codes
Tabs: **Zones** (zone, parent districts, postal codes, sites, primary/backup technician, status; New zone, Edit, Block) · **Postal codes** (district/postal code directory with address lines; Add postal codes, Block district) · **Technician allocation** (zone → primary/backup, share of jobs; after-hours regions with L1/L2 technicians; day → zone rota) · **Not serviced** (every blocked zone/district/postal code; Block form). Uses Singapore URA postal districts and an embedded Singapore street/postal directory.

### 3.10 Contracts — list and profile
- **KPIs**: Active contracts, Annual contract value, Renewal due ≤30 / ≤90 days, Expired contracts.
- **Tabs**: All · Draft · Pending Approval · Active · Suspended · On Hold · Renewal Due · Expired · Renewed · Completed · Terminated · Cancelled · Archived.
- **Filters**: Status, Customer, Purchaser / bill-to, Contract type, Site, Has AED, Renewal due, Start, End, Value range, Service frequency, Account owner, Service owner, With overdue service, With open issues; quick filters incl. High value (≥ SGD 20k), No upcoming service, Missing signed contract.
- **Columns**: Contract, Customer, Purchaser, Bill-to, Sites and AEDs, Billing, Invoices, Contract type, Status, Annual value, Start, End, Visits, Last service, Next service, Renewal.
- **Actions**: Export, Mass upload (one row per AED line), New Contract (full-page 5-step stepper). Row menu: View, Edit, Add site, Create service job, View schedule.
- **Profile actions**: Create service job, Add AEDs, Renew contract, Edit contract, Edit parties, Edit commercial configuration.
- **Profile tabs**: Overview (references, parties and notice routing, dates, renewal, PM terms, SLA, commercial, corrective cover, included parts/VAS, amendments) · Manage AEDs (coverage rows with effective from/to and change log) · Sites · AEDs · Spares · Service Schedule (contractual plan vs visit execution; Change contractual plan, Move appointment) · Service History · Financial (billing schedule/invoices) · Documents (Signed Contract, Customer PO, Signed Quotation, Proposal, Quotation, Purchase Order, Amendment, Renewal, Service Report, Inspection, Invoice, Correspondence, Other) · Activity · Service Configuration.
- Settings drive automatic **draft** invoices and renewal drafts (v105; a person reviews and issues them).

### 3.11 Leasing — list and profile
List KPIs: Leases, Active, Draft, Suspended, Ended, Pending allocation, Outstanding returns; filters: search, status, customer, date; columns: Lease Contract ID, Customer, Start, End, Lease status, Contracted, Linked, Allocation & returns, Charging basis, Monthly rate, Billing frequency, Next billing date. Actions: Billing export for SAP review, Create Lease.
Profile actions: Suspend, Extend, End Lease, Edit terms & coverage, Create installation visit. Tabs: Overview (terms history) · Leased AEDs (Assign AEDs — from stock only, Replace, Remove) · Extras (spares given) · Handover & Returns · Billing (cycles, amounts, linked invoice) · Documents (Signed Lease, Schedule, Amendment, Handover Acknowledgement, Return Record, Correspondence, Other) · Activity.

### 3.12 Service Visits
- **KPIs**: Total open visits, Due today, Due ≤7 days, Overdue, In progress, Awaiting customer, Completed today, Unassigned.
- **Work views** (segmented): All work · Planned PM · Corrective · Ad-hoc · Partial / incomplete; and **Jobs** · **All Planned Visits** (dispatcher worklist) · **Corrective Work Orders** · **Master-data approvals** (modal).
- **Status tabs (Jobs)**: All · Unscheduled · Scheduled · Assigned · Accepted · Travelling · On Site · In Progress · Awaiting Customer · Completed · Cancelled · Overdue.
- **Columns (Jobs)**: Job / visit, Due / scheduled, Customer, Site, Scope, Contract, Service type, Service classification, Programme / batch, Priority, Technician, Job status, SLA / due status, Last update.
- **All Planned Visits** columns: Contract / job, Customer, Site, Job type and equipment, Planned month, Original PM due, Current PM due, Allowed window, Appointment, Booked date, Technician, Outcome / completion, Next action; views This Month / Next Month / Next 90 Days / Overdue / Unscheduled / Ready for dispatch / Return visit required; actions Book, Slots (ranked slot suggestions), Move.
- **Corrective Work Orders** columns: Work order, Customer / site, Asset, Fault, Source, Coverage, Quotation, Stage, Technician, Target date, Next action; actions Raise work order, Create quotation, Assign technician, Open visit, Record outcome. A gate stops assignment/start until the work is covered or approved.
- **Page actions**: Upload DO (delivery-order upload creates installation/delivery visits), Export, Dispatch board (**N** — the button produced no separate view in the run), New Visit.
- **Row menu**: View visit, Reassign technician, Reschedule, Start Job, Open customer/site/contract/asset, Add note, Cancel visit.

### 3.13 Service Visit / job page (`viewVisitProfile`)
Header actions: Open RMA case, Start/Stop Job (geofenced), Reassign, Reschedule, Add note, Contract schedule, Edit, Edit fault details.
Tabs: Overview (service type, classification, programme/IO/PO/batch, priority, SLA policy, fault details, outcome, site access, technician coverage/zone match/capacity, geofence) · Appointment & Comms (planned messages with intended trigger/recipient/channel, Suggest slots, Confirm route, Propose contact change, Log call) · **Technician Work** (per-asset checklist: expected vs observed, inspection items with pass/fail/evidence, faults with entitlement, "Visit cannot be completed" with two-level reason codes, evidence or photo exemption, signature, Simulate offline capture) · SLA & Process (milestones, escalation levels) · Assets / Scope · Checklist (versioned templates from an SOP draft) · Service Report (draft preview, e-service report print) · Parts & Materials (requirement, reserve, issue to technician, record usage, returns, completion check, corrections by reversal) · Commercial (contract coverage decision, required documents, references, Finance handoff, payment policy, Generate FSM DO) · Photos & Attachments · Timeline.

### 3.14 Helpdesk Tickets — list and ticket page
- **KPIs**: Total tickets, Critical open, Awaiting acceptance, Escalated, Supervisor queue, SLA met (acceptance) %, Avg acceptance, Avg resolution, Closed today.
- **Tabs**: All · Critical · Awaiting Acceptance · Team 1 · Team 2 · Supervisor · In Progress · Overdue · Closed Today.
- **Quick filters**: AED not identified, AI-created (**N** — no AI in the prototype), Acceptance breached, Resolution paused, Has service job, System alerts.
- **Columns**: Ticket, Opened, Customer / contact, AED asset, Cabinet, Site / location, Intake, Priority, Category, Escalation journey, Current queue, Current owner, Acceptance SLA, Resolution SLA, Contract SLA, Status (live timers — S).
- **Actions**: SLA config, New Ticket. Row menu: View ticket, Add note, Open site (only transitions allowed for the ticket's state are offered).
- **Ticket page tabs**: Overview · Process & SLA · Conversation · Asset & Location · Escalation & SLA (holds/pauses, stages, SLA re-application history; Recalculate SLA, Place on hold) · Service Jobs · Attachments · Activity. Header: Create service job, Resolve, Add note (plus Accept/Assign/Escalate/Close per state).
- SLA rules visible in code: Team 1 → Team 2 → Supervisor acceptance escalation; SLA snapshot fixed at creation; rule precedence Customer/Contract → Category/Source override → Priority default; hold reasons pause selected clocks; duplicate-incident detection (same asset + category).

### 3.15 RMA and AED Activation cases
Separate list per type (Open / Closed / All); columns: Case, Customer and site, AED, Owner, Where it stands, Next action, Visits, Ticket, Opened. New case form (AED, Case owner, Linked Helpdesk ticket, Summary). RMA = supplier return (coverage check, claim, swap/repair, closure). AED Activation = post-use follow-up (event data, consumable replacement, return to service). **No sample cases exist, so case pages were not observed (N).**

### 3.16 API Events
Read-only log: KPIs (events received, AED API, Barra API, providers, with a linked ticket, unmapped devices); columns Received at, Source type, Provider, Device ID, Event type, Severity, Linked ticket; event detail with readable summary and raw payload; create or link a ticket from an event. **All events are seeded (S).**

### 3.17 Service Programmes
Programme list (KPIs: active programmes, planned AEDs, released in batches, physically installed, awaiting verification, rectification required, accepted/completed) and batch table. Programme page tabs: Overview · Batches · Deployment units (unit stage: installed, commissioned, submitted, accepted, evidence) · Jobs & tickets · Service configuration. Includes reconciliation findings between programme records and the operational master (Phase 5/6 code).

### 3.18 SLA & Service Configuration
Tables: SLA policies (per customer/contract/programme, service type, priority, start event, ack/assign/on-site/restore targets, escalation); service configurations (PM, SLA, CM SLA, acceptance, batch, IO, PO, payment, escalation); priority defaults (acceptance Team 1/Team 2 windows, resolution); overrides with precedence; hold reasons and which clocks they pause. Actions: Add override, Add hold reason.

### 3.19 Spare Parts & Consumables
- **Items** tab: KPIs (total items, AED models, cabinet models, spare parts, consumables, expiry controlled, inactive); filters (item type, category, brand, tracking method, status, expiry controlled, compatible AED, supplier; serial/lot tracked, model-specific); columns Stock code / SKU, Description, Item type, Unit of measure, Tracking method, Stock on hand / available, Expiry alerts, Compatible with, Status. Item page tabs: Overview, Stock, Compatibility, Lifecycle, Commercial, Documents, Activity.
- **SIM Cards** tab: All / Available / AED SIMs / Tracker SIMs / Retired; columns SIM, Linked as, Stock code / description, SIM Supplier, ICCID, Mobile number, SIM expiry, Customer contract expiry, Status, Linked device / stock location, Associated AED; Add SIM, Bulk Add SIMs, Mass upload, Link/Unlink/Replace.
- **Trackers** tab: All / Linked / Unlinked; columns Tracker serial, Stock code, Description, Supplier, Warranty expiry, Tracker status, Connected AED, Linked AED / location, Tracker SIM; Add tracker (one stock code, many serials), Replace SIM, Link Tracker SIM.
- **Consumables & accessories** tab: All / Expiring within 90 days / Expired; columns Stock code, Description, Type, Lot, Shelf life / expiry, Quantity, Supplier, Received, Location; Add stock, Upload — stock, Upload — on AEDs.
- **Stock Overview** (Main Stockroom): KPIs (items in stock, on hand, reserved, available, issued to jobs, low stock, out of stock, outside stockroom); filters (stock status, expiry 30/60/90, quarantine); tables: stockroom balances, stock issued to jobs (technician custody), balances outside the stockroom; Receive Stock, Adjust Stock.
- Rules in code: append-only transaction engine, FEFO picking, all-or-nothing posting, one stockroom in normal operations (v56), custody follows the stock to the technician, unused returns exactly once.

### 3.20 Quotations
KPIs: Draft, Awaiting approval, Approved, Rejected, Expired, Converted to invoice, Total quoted value; quick filters Expiring ≤7 days, From jobs; columns Quotation no., Customer, Site, Job / reference, Contract, Type, Quotation date, Expiry date, Amount, Status, Created by. Row menu: Open, Record approval, Duplicate. Quotation page: Approve, Reject, Cancel, Duplicate, Preview / download, Override coverage; tabs Overview, Line Items, Related Records, Activity. A contract can be created from an approved quotation (v104).

### 3.21 Invoices
KPIs: Draft, Issued, Partially paid, Paid, Overdue, Cancelled, Outstanding amount, Overdue amount; quick filters Outstanding, Overdue, Payment before service; columns Invoice no., Customer, Site, Reference, Invoice date, Due date, Amount, Paid, Outstanding, Payment status, Service status. Actions: Credit hold settings, Export, **Upload SAP status file** (payment status comes from SAP; no payment entry), New Invoice (manual/ad hoc). Invoice page: Log reminder, Preview / download; tabs Overview, Line Items, Payment Status, Related Records, Activity. Automatic draft invoices: per billing schedule, and on completion of each PM visit for per-visit contracts (v114).

### 3.22 Settings (Administrator only)
- **Stock codes** — one master for AEDs, cabinets, SIMs, trackers, consumables, signage, accessories, service items: picture, stock code, description, type, tracked by (serial / lot and expiry / quantity only / not stocked), brand, selling price, cabinet type (v141), **composition** (BOM: component stock code, type, qty, must-have, serial required, tag). Upload stock codes, Upload pictures (file name = stock code), Upload compositions, Add stock code.
- **Contracts — automatic drafts**: defaults for draft invoices and renewal drafts, lead times, "Check now".
- **Other lists**: AED brands/models/suppliers · Cabinet types and manufacturers · Tracker API and suppliers · SIM suppliers · Industries and sub-industries · Designations · Salutations and relationships · Zones and postal codes · AED replacement reasons.
- Also referenced from other screens: credit-hold grace days, incomplete-job reason codes, SLA defaults.

### 3.23 Dashboard (switched off — **H**)
Period selector (Today, 7 Days, 30 Days, MTD, QTD, YTD); tabs Operations · Programme Operations · Assets & Compliance · Helpdesk · Sales & Quotations · Contracts · Financial · Workforce; KPI cards (today's visits, overdue, in progress, completed, unassigned, critical issues, due next 7 days); tables of today's visits, technician status, visit schedule; alert feed filterable by AED/Cabinet/Service/Helpdesk/Contract/Component/Premedic. Trend history is synthetic (S).

### 3.24 Reports & Analytics (switched off — **H**)
19 report views: Overview (Programme Operations Overview), Live Operations, Deployment Progress, Installation Exceptions, AED Asset Reconciliation, Preventive Maintenance, Event-Driven Intervention, CM & SLA Performance, Inquiry & Channels, Replacement & Inventory, Operational Exceptions, Authority Outputs, Executive Summary, Service Operations, AED Network & Connectivity, Stock Position, Commercial, Customer & Contract, Technician Performance. Shared filters, drill-down to source records, Export CSV, Print / Save as PDF.

---

## 4. Functional capabilities

| Area | Capability | Class |
| --- | --- | --- |
| Asset register | Add/edit AED and cabinet; stock → allocate (wizard: customer, site) → active; retire; **Replace AED** linking old and new unit; cabinet ↔ AED link changes with history | I |
| Asset register | Composition (BOM) check per stock code; add/replace components from stock with serial/lot/expiry; extras | I |
| Asset register | Standalone QR pool: generate batch, print sheet, link/unlink/void to cabinet or AED | I |
| Asset register | Photos (reference picture from stock code + actual photos) | I (browser file store) |
| Tracking | Tracker (Barra Edge / Digital Matter) link with serial validation; SIM in tracker with explicit decision on replacement; heartbeat timeline, playback, movement and location exceptions | I (links) / S (telemetry) |
| Integration | AED API ("Premedic"/"Primedic") registration, sync status, mismatch reconciliation, API log | S |
| Integration | API Events log; create/link ticket from an event | S |
| Integration | SAP via files: stock codes, SAP Company IDs, payment status file, billing CSV for SAP review, contract/lease IDs from SAP accepted | I (file import/export only) |
| Customers & sites | Customer master with classification, group, managed accounts, several billing organisations and purchasers (one default each), contacts, representatives (site only, v138), documents, archive/reactivate | I |
| Customers & sites | Site master: status (inactive/dormant sites take no jobs and cancel open ones, v99), access requirements, several PICs, zone from postal code with override + reason, areas/sub-sites, convert site to customer with contract review | I |
| Customers & sites | Address entry: postal code first, line 1 from the postal directory, line 2/unit; phone with country code; designation dropdowns (v86) | I |
| Workforce | Technicians: zones per shift, daily/weekly capacity, qualifications/passes, geofence radii for Start/Stop Job, emergency contact | I |
| Workforce | Zones: districts and postal codes → zones; primary/backup technician; block zone/district/postal code; after-hours regions | I |
| Contracts | 5-step contract creation; parties (customer, purchaser, bill-to + contacts) and notice routing; term-first date entry with computed end date; AED coverage with "one contract in force per AED"; contractual PM plan and schedule; amendments; renewal; customer confirmation; contract from approved quotation; mass upload | I |
| Contracts | Automatic draft invoices and renewal drafts (reviewed and issued by a person) | I |
| Leasing | Lease terms first, AEDs from stock assigned later, sites, extras, handover and returns, billing cycles, lifecycle (activate/suspend/resume/extend/end), linked zero-cost maintenance contract, installation visit with DO lines | I |
| Service | Create/edit/cancel visits; DO upload creating installation/delivery visits; scheduling and booking with ranked slots (zone, backup technician, earliest); reschedule with capacity and zone checks; assign/reassign | I |
| Service | Technician field work: geofenced Start/Stop Job, per-asset checklist, evidence or exemption, faults with entitlement, incomplete reasons (two-level codes), signature, e-service report, master-data change proposals | I / S (offline capture) |
| Service | Parts on jobs: requirement, reservation, issue to technician custody, usage, reversal corrections, unused returns, stock requests | I |
| Service | Corrective work orders with coverage/approval gate; credit hold blocks upcoming jobs on overdue invoices (grace days) | I |
| Service | Service programmes with IO/PO, batches, deployment units, acceptance and reconciliation | I / S |
| Helpdesk | Ticket intake, queues (Team 1/Team 2/Supervisor), accept/assign/escalate, hold/resume, resolve/close, SLA engine with snapshot and audit, duplicate detection, link asset, create service job, attachments | I / S (live timers) |
| Helpdesk | RMA and AED Activation cases | I (not observed) |
| Inventory | Item master, SIMs, trackers, consumables (lot + expiry), stock receipt/adjustment, FEFO, expiry alerts, technician custody | I |
| Commercial | Quotations (line items from the item master; approve/reject/cancel/duplicate; coverage override), invoices (manual, automatic drafts), SAP payment status import, reminders log | I |
| Data import/export | Mass upload with templates and validation for Customers → Sites → AEDs → Cabinets (order enforced), Contracts, DO lines, SIMs, trackers, consumables (stock and on AEDs), stock codes, pictures, compositions, SAP IDs; "records already in the system are skipped, not changed" | I |
| Data import/export | CSV exports on lists (v114 "real exports") | I |
| Administration | Settings lists, stock-code master, contract automation defaults; Administrator-only visibility | I (client-side only) |
| Reporting | Dashboard and 19 reports | H |

---

## 5. Existing UI patterns and design reference

The new application must **reproduce this visual language with Ant Design theme tokens
and Tailwind layout**, not by copying the CSS.

### 5.1 Design tokens (from `:root`)

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#F3F4F6` | App background |
| `--surface` / `--surface-2` | `#FFFFFF` / `#F9FAFB` | Cards / table headers, filter bars, footers |
| `--line` / `--line-2` | `#E5E7EB` / `#D1D5DB` | Borders / input and button borders |
| `--ink` … `--ink-4` | `#111827`, `#374151`, `#6B7280`, `#9CA3AF` | Text hierarchy |
| `--accent` / `--accent-2` | `#1D4ED8` / `#1E40AF` | Primary action, active tab, links / hover |
| `--accent-soft` / `--accent-line` | `#EEF3FF` / `#C7D6FB` | Selected rows, chips, focus ring |
| `--ok` / `--ok-soft` | `#15803D` / `#E8F5EC` | Success status |
| `--warn` / `--warn-soft` | `#B45309` / `#FEF3E2` | Warning status |
| `--bad` / `--bad-soft` | `#B91C1C` / `#FDECEC` | Error/critical status, required marker |
| `--info` / `--info-soft` | `#0E7490` / `#E6F6FA` | Informational status |
| `--muted-soft` | `#F1F2F4` | Neutral badges |
| Sidebar | `#0F172A` background, `#CBD5E1` text, active item `rgba(29,78,216,.28)` with `#60A5FA` left bar | Navigation |
| `--r` / `--r-lg` | 6 px / 10 px | Control radius / card radius (modals 12 px) |
| `--shadow` / `--shadow-lg` | subtle 1–3 px / `0 10px 30px rgba(17,24,39,.14)` | Cards / overlays, toasts |
| Map markers | AED `#1D4ED8`, cabinet `#7C3AED`, paired `#0F766E`, critical `#DC2626`, offline `#374151`, due `#F59E0B` | Asset Map |

### 5.2 Typography
Inter, falling back to Segoe UI / system UI; base size **13 px**, line height 1.45;
page title 20 px / 600; KPI value 20 px / 600; section and modal titles 15 px / 600;
table header 11.5 px / 600 in `--ink-3`; secondary text 11–12.5 px; monospace for IDs
and serials. The UI is dense: most text is 11.5–12.5 px.

### 5.3 Layout
- **Shell**: fixed dark sidebar 232 px (64 px collapsed) + sticky white header 56 px +
  page area with 18/24 px padding and 14 px vertical gap.
- **Header**: breadcrumb left; global search (280 px), notifications, help, user menu right.
- **List page anatomy**: title + one-line description + action buttons (right) → KPI
  strip (8 cards; 4 below 1500 px; 2 below 900 px; cards are clickable filters) → card
  containing tabs with count badges and table tools (density, presets, columns) → filter
  bar on grey surface → active filter chips → result count and sort hint → dark sticky
  bulk-action bar on selection → table → pager.
- **Record page anatomy**: header (identity, status tags, primary actions) → summary
  strip → card with profile tabs (with counts) → panel with key/value grids, sub-tables,
  timelines.

### 5.4 Components and interaction patterns
| Pattern | Prototype behaviour |
| --- | --- |
| Buttons | 34 px (30 px small); default outlined, primary filled accent, danger red text, ghost |
| Tabs | 46 px underline tabs; accent underline when active; count badge per tab |
| KPI card | icon tile in semantic colour + label + value; click toggles a filter; selected state outlined |
| Filter bar | dropdown filters + quick-filter toggles; chips with remove and "clear all" |
| Data table | sticky 38 px header; rows 66 px (comfortable) / 48 px (compact); sortable headers; row hover; selected row tint; wide tables (1,400–2,080 px) scroll horizontally; row click opens the record; row kebab menu |
| Status pill/tag | semantic colours (ok / warn / bad / info / neutral) with text |
| Drawer | right side, 480 px (full width below 900 px), header/body/footer |
| Modal | 640 px default, 760–860 px wide variants, full-screen stepper for contracts; header with icon, title, subtitle; grey footer with Cancel left, actions right |
| Stepper | 5 steps with done/active states; validation per step; final review step |
| Wizard | Allocate AED/cabinet: customer → site → confirm |
| Form grid | 2 columns, full-width rows; 12 px/500 labels, red `*` for required; 34 px inputs; accent focus ring (3 px soft); hints under fields; radio groups as bordered chips; dates shown and typed as DD/MM/YYYY |
| Mass upload dialog | column table (Column, Required, Accepted values), download template, choose CSV, preview/validation, import |
| Toasts | dark, bottom-right, 3.2 s, success/info icons |
| Activity timeline | vertical line with typed events and category filters |
| Documents tab | category filter chips, table with dates/reminders, upload, download |
| Empty values | "Not recorded" in muted text |
| Accessibility | `:focus-visible` outline, `prefers-reduced-motion` respected, some `aria-label`s; many interactive elements are clickable rows/divs (not to be repeated) |

### 5.5 Responsive behaviour (from CSS; not visually tested at each width)
Breakpoints at 1500, 1180, 900 px (plus several 1100–1520 px adjustments for specific
panels) and a print stylesheet. Below 1180 px the sidebar auto-collapses; below 900 px
KPIs go to two columns, the user name and global search hide and drawers become full
width. The prototype is **desktop-first**; its tables are not designed for phones.

### 5.6 Branding and icons
Sidebar shows a white logo plate (alt text "Genic Solutions"), product name "AED
Management System — Asset & Service Platform", and "Powered by Genic Solutions" in the
footer. The v144 note says "HTM Medico logo on top"; the final logo was not verified
(§10). Icons are inline SVG line icons whose names match the Lucide set
(`heart-pulse`, `layout-dashboard`, `archive`, …).

---

## 6. Reusable components and patterns (candidates for `src/shared/components`)

| Candidate | Used by (prototype) |
| --- | --- |
| `AppShell` (sidebar with groups, counts, collapse; header with breadcrumb, search, user menu) | every page |
| `PageHeader` (title, description, actions) | every list page |
| `KpiStrip` / `KpiCard` (clickable filter cards) | AEDs, Cabinets, Map, Customers, Sites, Contracts, Leasing, Visits, Helpdesk, Programmes, Spare parts, Stock, Quotations, Invoices |
| `StatusTabs` (tabs with counts, URL-synced) | most lists |
| `FilterBar` + `FilterChips` + quick filters (URL-synced) | most lists |
| `DataTable` (server pagination/sort, density, column chooser, presets, selection, row menu, sticky header) | every list and many profile tabs |
| `BulkActionBar` | AED, Cabinet lists (currently hidden) |
| `StatusTag` (domain status → semantic colour + text) | everywhere |
| `RecordHeader` + `RecordTabs` (counts, URL tab) | AED, Cabinet, Customer, Site, Contract, Lease, Visit, Ticket, Programme, Item, Quotation, Invoice |
| `KeyValueGrid` ("Not recorded" for empty) | every record page |
| `ActivityTimeline` with category filters | AED, Cabinet, Customer, Site, Contract, Lease, Item, Quotation, Invoice |
| `DocumentsPanel` (category chips, dates, reminders, upload) | AED, Cabinet, Customer, Site, Contract, Lease, Item |
| `MassUploadDialog` (template, column rules, preview, import result) | Customers, Sites, AEDs, Cabinets, Contracts, DO, SIMs, trackers, consumables, stock codes, SAP IDs |
| `StepperForm` (full-page, per-step validation, review) | Contract (and candidate for Lease) |
| `AllocationWizard` | AED, Cabinet |
| `AddressFields` (postal code first, directory lookup, line 2, unit, zone) | Customer, Billing, Purchaser, Site, Technician |
| `PhoneField` (country code + number), `ContactPicker`, `DesignationSelect` | all contact forms |
| `StockCodePicker` (picture, price, type filter, search) | AED, Cabinet, components, quotations, invoices, leases, spares |
| `CompositionCheck` | AED, Cabinet, Settings |
| `SlaClock` / SLA badge | Helpdesk, Visits |
| `EmptyState`, `ErrorState`, `ForbiddenState` | all pages (not consistent in the prototype) |

Build a shared component only when the phase in progress needs it in two places.

---

## 7. Forms and field inventory

`*` = required in the prototype. Field lists are as rendered; exact validation rules
must be confirmed per phase.

| Form | Fields |
| --- | --- |
| **Add / Edit AED** | Identity: Internal ID (generated), Serial number*, ID code (SAP), Connection type, Brand*, Model*, Stock code (from master), Description · Dates, warranty and supplier: Manufacture date, Purchase date, Customer warranty expiry, Factory warranty expiry, Supplier, Condition, Stock location, Shelf life expiry · Order details: DO No., Customer PO No., SO Confirmation No., Salesman · Support team, Asset classification, Asset type, Asset status, Notes. Pads and battery are components, not AED fields (v88). Installed units: installation date, geo-location, location description, Site ID (upload). |
| **Add / Edit cabinet** | Internal ID, Serial number*, Cabinet stock code*, Cabinet type (from stock code), Description / model*, Manufacturer, Supplier, Manufacture date, Purchase date, Warranty expiry, Condition, Stock location, Cabinet locked (default Yes), Key, Lock remark* (conditional) |
| **Allocate AED / cabinet** | Customer*, Site*, then confirmation step |
| **Replace AED** | old unit, new unit (from stock), reason (Settings list), date |
| **Add / replace component** | composition line (locked stock code) or extra item; serial / lot / expiry filled from stock; reason; technician; related job |
| **Add customer** | Company name*, Previously known as, Company ID, SAP Company ID (warning if missing), UEN / registration no., Account owner*, Industry*, Sub-industry, Classification*, Group, Customer status*, Payment terms, Telephone, Email, Business address, Website · Billing address: Postal code, Country, Address line 1*, Address line 2, Unit no. · First site at the billing address (option) · Primary contact: Contact name*, Designation, Email, Mobile, roles (Billing, Purchasing) |
| **Billing organisation** | Company name, Billing company, SAP Company ID, Industry, Sub-industry, address (postal code, country, prefix, zone), Finance contact, Finance phone 1/2, Finance email, E-invoice, E-invoice portal, Designation, Working day/hour, Billing instruction; default flag |
| **Purchaser** | Contract/PO company, Company ID, Industry, Sub-industry, address, Purchasing contact, Phone, Mobile, Email, Clearance required, Operating hours, Designation, Working day/hour, Special instructions; default flag |
| **Add / Edit site** | Site Company (customer)*, Site ID, Site name*, Site status, Industry, Sub-industry, Postal code*, Country, Address line 1*, Address line 2, Unit no., Zone override, Override reason, Main PIC, Other PICs, Designation, Site phone (office), Site mobile, Site email, Clearance required, Working hours, PPE required, Working days, Special access or service instructions, Delivery instruction |
| **Contact** | Salutation, first name, last name, display name (v90), designation, department, email, mobile/office with country code, roles (primary, billing, emergency, service), associated site, active |
| **Add / Edit technician** | Technician Name*, Technician ID, Work Email*, Work Mobile*, Status · Residence: Postal code, address lines, Unit no. · Day/Night Shift Zones, Daily/Weekly Job Capacity · Geofencing: actions checked (Start Job, Stop Job), radius source, Start/Stop radius (m), Outside-boundary behaviour · Emergency contact: Name, Relationship, Phone · Qualifications and passes |
| **New zone** | Zone name*, Primary technician, Backup technician, districts and postal codes (tick whole districts, untick single codes) |
| **New contract (5 steps)** | 1 Customer and parties: Contract ID (generated or from SAP), Contract Status, Contract title*, Customer*, Company ID, PM Contract PO No., Sales Order No., Contract type, Contract Owner, Purchaser company + contact, Billing company + contact, Site contact, notice routing · 2 Dates, sites and AEDs: term, start date* (end date computed or custom*), billing start, sites, AED selection with current contract status · 3 Service terms: status and renewal (renewal type, notice days, automatic renewal draft), frequency and type of PM, scheduling basis, type of SLA, escalation time, emergency SLA, included visits, after-hours · 4 Commercial: annual PM charges*, billing frequency, currency, discount, tax, customer reference, payment terms, locked-in pricing/costing, VAS, corrective cover (included visits, charges, labour rate, quotation before repair), parts and consumables included, payment requirement, auto-cancel unpaid, reminder policy, automatic draft invoices · 5 Review and save |
| **Create lease** | Lease Contract ID*, Customer*, Sites for this lease*, Contracted quantity (AEDs)*, Payment terms, Lease term*, Start date*, End date* (computed), Charging basis*, Monthly rate per AED (S$), Billing frequency, Billing timing, Billing quantity basis, Coverage package, Linked PM contract, Maintenance entitlement, Consumables entitlement, Signed lease |
| **Create service visit** | Customer*, Site*, PIC for this job, AEDs for this visit (with contract status), Cabinet, Service type*, Priority, Planned date*, Technician, Instructions; delivery/installation types carry DO number and DO lines (stock code, serial, quantity, lot) |
| **Upload DO** | Customer*, Visit type*, Target date; file rows: DO number, site, line items |
| **Raise corrective work order** | Customer*, Site*, Affected asset*, Fault category*, Equipment readiness now*, Fault reported*, Priority, Target date* |
| **New helpdesk ticket** | Customer*, Site*, Contact*, Contact role, AED, Cabinet, Ticket source*, Issue category*, Priority*, Assigned queue*, Subject*, Description*, Attachments (applicable SLA previewed) |
| **New RMA / AED Activation case** | AED*, Case owner*, Linked Helpdesk ticket, Summary* |
| **SLA override** | Rule name*, Override type*, Applies to*, Priority, Acceptance Team 1 (min)*, Acceptance Team 2 (min), Resolution (min) |
| **Hold reason** | Hold reason*, Pauses* (which clocks) |
| **Add stock code** (Settings) | Stock code*, Type*, Description*, Brand, Selling price (SGD), Picture, Cabinet type (cabinet codes), tracking method; composition lines |
| **Add SIM card** | Asset category, Stock location, Stock code*, SIM supplier, Description, SIM serial / ICCID*, SIM mobile number, SIM expiry |
| **Bulk add SIMs** | SIM stock code*, Stock location*, SIM supplier, ICCIDs* (one per line or CSV) |
| **Add tracker** | Stock code*, Description, Warranty expiry, Received date*, Supplier*, Delivery order no., Serial numbers* (one per line or CSV) |
| **Add stock (consumables/accessories)** | Type, Stock code*, Description, Lot*, Shelf life / expiry*, Quantity*, Received date*, Supplier, Delivery order no. |
| **Receive stock** | Receipt reference*, Receipt date*, Supplier*, Purchase order reference, Delivery order, Received by*, Notes, item lines (serial per unit; lot and expiry for lot items) |
| **Adjust stock** | Reason* (physical count, correction, damage, loss, found stock, opening balance), Item*, Approved by*, Notes, before → after quantities |
| **Generate QR codes** | How many*, Batch note |
| **New quotation** | Quotation no. (generated), Quotation date*, Valid until*, Customer*, Site, Billing contact, Contract, Job / ticket reference, Prepared by, Currency, Payment terms, Quotation type, Contract coverage, Notes; lines: Type, Item, SKU / code, Description, Qty, UOM, Unit price, Disc %, Tax %, Line total |
| **New invoice (manual)** | as quotation with Invoice date*, Invoice type; saved as draft |
| **Upload SAP payment status** | CSV: Invoice No, Payment Status (Paid / Partially Paid / Unpaid), Amount Paid (to date), Payment Date, SAP Document No. |
| **Credit hold settings** | Days after due date before jobs are held*, whether RMA and AED Activation visits are held |
| **Contracts automation (Settings)** | create draft invoices automatically (default), create renewal draft automatically (default), renewal lead time (30/60/90/120 days), invoice lead time (on date / 7 / 14 / 30 days before) |
| **Mass uploads** | Customers, Sites, AEDs, Cabinets (order enforced), Contracts (one row per AED), SAP Company IDs, SIMs, trackers (serial + warranty expiry), consumables (stock and fitted on AEDs), stock codes (with price, cabinet type), pictures, compositions (one row per component), DO lines |

---

## 8. Identified workflow gaps

Gaps are things the prototype does not show or leaves unresolved. They are **not**
requirements; each needs a decision.

1. **Authentication, users, roles and permissions.** No login. Two hard-coded users;
   the only role effect is hiding Settings from non-administrators (client-side). No user
   administration, role matrix or record-level access rules.
2. **Server behaviour.** Nothing is persisted server-side; numbering (AED-xxxxxx,
   CAB-xxxxx, JOB-yy-nnnn, PM-yyyy-nnnn, AED-TKT-…), concurrency, audit integrity and
   multi-user behaviour are unspecified.
3. **Dashboard and Reports are switched off.** Whether they are in the first release,
   and which of the 19 reports matter, is undecided. The Technicians "Performance report"
   button currently leads to the AED Database.
4. **Payments and credit control.** v73 removed payment entry and credit control, yet
   credit holds (v76), "Edit credit terms", "Place manual hold" and a Payments table on
   the customer Commercial tab remain.
5. **Stock transactions visibility.** The stock engine is append-only, but the Stock
   Transactions view is hidden (v137). How users audit stock movements is open.
6. **Procurement.** Only stock receipt with a free-text PO reference. No supplier master
   (beyond dropdown lists), purchase orders or goods-receipt matching. The earlier
   architecture note listed a Procurement module.
7. **Stock locations.** "One stockroom" (v56) vs stock-location fields on AED, SIM and
   receipt forms, technician custody, and hidden warehouse views.
8. **Notifications.** Contract notice routing ("who receives what"), appointment
   messages with "intended trigger", reminders and alerts exist as data; no delivery
   channel (email/SMS/WhatsApp/push) or templates.
9. **Approvals.** Contract "Pending Approval", quotation approval, adjustment "Approved
   by", master-data change proposals routed to "PM Sales" or "Admin" — approvers, rules
   and queues are not defined.
10. **Technician field experience.** Field work (geofenced start/stop, checklists,
    signature, photos, offline capture) is inside the desktop UI; no mobile app or PWA
    scope is defined.
11. **Integrations.** AED API, Barra API, Digital Matter trackers, SAP and "Generate
    FSM DO" are simulated or file-based; endpoints, payloads, frequencies and error
    handling are unknown.
12. **Customer access.** No customer-facing portal or customer users.
13. **RMA and Activation cases** have no sample data; their lifecycle states were not observed.
14. **Bulk actions** on AED and cabinet lists exist in markup but are hidden.
15. **Global search, Dispatch board and Movement History** could not be confirmed as
    working views in the run.
16. **Audit.** Per-record activity tabs exist; there is no global audit log, retention
    rule or export.
17. **Files.** Documents and photos live in browser IndexedDB; storage, size limits,
    retention and access rules are undefined.
18. **Data migration.** Mass upload enforces an order but there is no migration plan
    from existing systems/spreadsheets.

---

## 9. Prototype limitations

1. **Single 4.7 MB file** (≈3.6 MB code once images are removed) with ~144 incremental
   patches. Later scripts wrap or replace earlier functions and inject CSS at runtime.
   Behaviour depends on script order, and dead code remains.
2. **Features hidden, not removed.** A patch ("CORE 72") hides any action whose dialog
   has no working form, all bulk actions and every "opens here" control via injected
   `display:none!important` CSS. `NAV_OFF` hides Dashboard and Reports and redirects
   their links. Stock Transactions, Payments and Credit Control are routed away.
3. **No backend.** No `fetch`/XHR at all. Data is seeded in the browser and saved under
   37 `aedms.*` browser-storage keys, with uploaded files in IndexedDB. "Saved in this browser"
   appears throughout the UI.
4. **No security model.** Roles are a header dropdown; authorisation is cosmetic.
5. **Simulated time and telemetry.** Fixed "today" (14/09/2026); 30 days of tracker
   heartbeats are generated; dashboard trend history is synthetic; SLA timers run in the
   browser; offline capture is simulated.
6. **Schematic map.** The Asset Map is a drawn schematic, not a geographic map.
7. **Accessibility debt.** Clickable table rows and `div`s, colour-led status, dense
   11–12 px text. Do not carry these patterns over.
8. **Desktop-only tables.** Fixed minimum widths up to 2,080 px.
9. **Naming inconsistencies.** The AED API is labelled "API / Premedic" on the AED page
   while the Add AED form says "connected for Primedic only" (Primedic is also the brand
   of the HeartSave myPAD stock codes). Screens count different populations without
   saying so (e.g. 55 AEDs on the register includes stock and retired units; 45 on the
   customer and map views are active units). Treat all sample numbers as illustrative.
10. **Embedded reference data.** A ~0.9 MB gzip/base64 Singapore street/postal directory
    and URA postal districts are embedded; their source, licence and update process are unknown.
11. **External workbook rules.** Several behaviours are encoded from client workbooks that
    are not in the repository (§10.1); their exact rules cannot be verified here.

---

## 10. Features requiring further business clarification

### 10.1 Source documents referenced by the prototype (not available here)
- HTM "Data Rationale" workbook (record fields, v77)
- HTM "Technician Workflow" workbook, sheet "Code" (incomplete-job reason codes, v82)
- Onsite SOP draft 1.1 — "not yet technically approved by HTM" (checklist templates, v69)
- "Technician Segment & Activation Schedule (FY2027)" (zones and technicians, v79)
- "HT Medical workbook: job type × equipment (minutes) and required documents" (v69)
- HTM sample sheet for customer/billing/purchaser/site fields (v98); HTM industry list (v99)
- Notes from the "15 Dec meeting" (v135)
- SAP item list / stock-code export format (v103)

### 10.2 Questions by area
**Scope and phasing**
1. Is the first release the full set of modules in §1, or a subset? Are Dashboard and Reports in scope, and which reports?
2. Which prototype version is authoritative if older versions (aed-database-68/101) differ?
3. Is the "HTM Medico" or "Genic Solutions" branding used in the product, and where?

**Users and access**
4. Which roles exist (the earlier architecture note proposed Super Administrator, Administrator, Manager, Technician, Inventory, Procurement, Finance, Customer User) and what can each do per module?
5. Do customers or technicians log in? Is a mobile app/PWA for technicians required, and must it work offline?
6. Single company only, or several companies (multi-tenancy)?

**Assets**
7. AED/cabinet ID formats and who generates them (system vs SAP "ID code").
8. Rules for "one contract in force per AED", replacement under contract, and retirement.
9. Is tracker and AED-API telemetry in scope for the first release? Which providers (spelling: Premedic or Primedic)?

**Customers and sites**
10. Customer classification, group, managed accounts — definitions and who maintains them.
11. Site conversion to customer: is this a one-off migration tool or an ongoing workflow?

**Contracts and leasing**
12. Contract status lifecycle and approval (who approves "Pending Approval").
13. Billing schedules, automatic draft invoices and renewal drafts: confirm rules and lead times.
14. Lease charging bases, billing quantity basis, and how lease billing reaches SAP.

**Service and helpdesk**
15. Visit status lifecycle (Unscheduled → … → Completed) and who can move each step.
16. SLA definitions: targets per priority/customer/contract, business hours vs 24×7, public holidays, pause rules.
17. Checklist templates: is SOP draft 1.1 approved; versioning rules.
18. Geofence radii and "outside boundary" behaviour; is location capture consented and stored?
19. RMA and AED Activation case lifecycles.
20. What creates "AI-created" tickets?

**Inventory and commercial**
21. One stockroom or several; are technician vans stock locations?
22. Procurement in scope? Supplier master?
23. Payments: SAP file only, or entry in this system? Is credit hold in scope given v73?
24. Tax (GST) rules, currency (SGD only?), rounding, numbering of quotations and invoices.
25. SAP integration: file exchange or API; formats, frequency, error handling, ownership.

**Data and compliance**
26. Data migration sources and volumes (AEDs, sites, visits, history).
27. Retention for service records, documents, photos, signatures and location data; PDPA obligations.
28. Time zone, date and number formats beyond DD/MM/YYYY; language(s).
29. Licence and update process for the postal directory data.

---

## Appendix A — Entity relationships observed

```
Customer ─┬─< Site ─┬─< Area / sub-site
          │         ├─< AED ──── (0..1) Cabinet      [cabinet holds at most one AED; history kept]
          │         ├─< Contact (PIC)                [several per site; one tagged per job]
          │         └── Zone (from postal code, override with reason)
          ├─< Billing organisation (1 default)       ┐ chosen per contract
          ├─< Purchaser (1 default)                  ┘
          ├─< Contract ─┬─< AED coverage line        [one contract in force per AED]
          │             ├─< Service schedule → Service Visit (job)
          │             ├─< Amendment / renewal
          │             └─< Invoice (draft / issued)
          ├─< Lease ─┬─< Leased AED (from stock), Extras, Handover/Return, Billing cycle
          │          └── (0..1) zero-cost maintenance Contract
          └─< Helpdesk Ticket ─< Service Visit; ─< RMA / AED Activation case

Stock code (master) ─┬─< Composition line (BOM) → component stock code
                     ├─< AED / Cabinet / SIM / Tracker / Consumable lot
                     └─< Stock transaction (append-only) → balances, job custody
AED ─< Component (from stock) · ─ Tracker (Barra Edge) ─ SIM · ─ QR code (optional)
Cabinet ─ QR code (shown once linked)
Zone ─< District ─< Postal code;  Zone ─ primary / backup Technician
Programme ─< Instruction Order / PO ─< Batch ─< Deployment unit ─ Site / AED / Cabinet / Installation job
Quotation ─> Invoice;  Quotation (approved) ─> Contract
```

## Appendix B — Browser storage keys in the prototype

`aedms.aedlists.v1`, `aedms.aedrepl.v1`, `aedms.assets.v1`, `aedms.bom.v1`,
`aedms.cabinet.v1`, `aedms.catalog.v1`, `aedms.commercial.v1`, `aedms.components.*`,
`aedms.contractauto.v1`, `aedms.contracts.v1`, `aedms.credithold.v1`, `aedms.custcfg.v1`,
`aedms.customers.v1`, `aedms.custspares.v2`, `aedms.events.v1`, `aedms.extfields.v1`,
`aedms.formstd.v1`, `aedms.helpdesk.clock`, `aedms.helpdesk.data.v1`, `aedms.helpdesk.sla`,
`aedms.inventory.v1`, `aedms.leases.v1`, `aedms.ops.v1`, `aedms.people.v1`,
`aedms.photos.v1`, `aedms.qrpool.v1`, `aedms.sccabtype.v1`, `aedms.scimg.v1`,
`aedms.session.user`, `aedms.sidebar`, `aedms.simlists.v1`, `aedms.sims.v1`,
`aedms.siteconv.v1`, `aedms.stockroom.v1`, `aedms.technicians.v1`, `aedms.trackers.v1`,
`aedms.zones.v1`. They show the data areas the prototype keeps; they are not a schema.
