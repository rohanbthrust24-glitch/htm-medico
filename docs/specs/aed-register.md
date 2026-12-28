# Spec: aed-register
Status: Approved by the project owner, 23/12/2026 (answer given to the lead and recorded here on the lead's instruction; section 16)

Module `aed` (P4b, task P4b-01). It covers AEDs, cabinets, their placement at customer sites, device identity and history.

Evidence tags:

| Tag | Meaning |
|---|---|
| **[REF n]** | `reference/aed-database-144.html`, line n (read-only; no sample data copied) |
| **[DIGEST §x]** | `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md` |
| **[P3-ER]** | `docs/requirements/PHASE-3-ENTITY-RELATIONSHIPS.md` (rules of the earlier mock API) |
| **[PLAN]** | `docs/plan/MASTER-PLAN.md` |
| **[CSC x]** | approved spec `customers-sites-contacts.md`, rule or decision x |
| **[IDN]** | approved spec `identity.md` |
| **[PROFILE §x]** | `docs/client/htm-medico-company-profile.md` (public website) |
| **[STD]** | `docs/standards/*`, `CLAUDE.md`, `docs/specs/p3-*.md` |
| **[DEC-n]** | decision in section 14.1. `[CSC DEC-n]` and `[IDN DEC-n]` are decisions of those other specs |
| **[PROPOSED]** | architect's proposal that was not put to the owner as a question; the owner may still change it |
| **[OQ-n]** | point for the lead (section 14.2); the text shows the default. Not decided by the owner |

The reference is a browser prototype with no server, so it proves screens and intended behaviour, not server rules [DIGEST §0]. It is patched in layers. Where an early layer and a later one differ, this spec uses the later one and says so.

## 1. Purpose and scope

In scope:
- AED register: create, edit, list, profile, retire. [PLAN P4b-02; DIGEST §3.1, §3.2]
- Cabinet register: the same. [PLAN P4b-02; DIGEST §3.3]
- Allocation of an AED or cabinet to a customer site, and its history. [PLAN P4b-02; REF 1535, 2402]
- Link between a cabinet and the AED inside it, and its history. [DIGEST §3.3; REF 11582-11589]
- Replace AED: old and new unit linked. [DIGEST §3.1; REF 12845-12859]
- Installed components (pads, battery, accessories), their expiry and replacement history. [DIGEST §3.2; REF 6509, 6596]
- Device identity: tracker ids and AED API registration id, stored as identifiers only. [PLAN P4b-02 "device identity"; PLAN line 675 "device record and ids in the AED register"]
- Tracker and SIM card units: one record per device, in stock or fitted, with link history. [PLAN §5 "`assets` (AEDs, cabinets, QR, trackers)"; REF 8004, 8139, 8163] SIM records are owned by this module. [DEC-11]
- QR codes: generate, print, link, unlink, void. [DIGEST §3.4; REF 12946-12980]
- Photos and documents of an AED or cabinet. [DIGEST §3.2; REF 13003, 2233]
- CSV mass upload and export. [DIGEST §3.1, §3.3; REF 11639, 11646]

Non-goals:

| Not here | Where | Evidence |
|---|---|---|
| Stock code master, warehouses, stock ledger, quantities of parts and consumables, suppliers | P5, P5.5 | [PLAN P5; DIGEST §3.19] |
| Service visits, inspections, PM dates, technicians, SLA | P6 | [PLAN P6] |
| Contracts, PM coverage, leasing, handover and return | P7 | [DIGEST §3.10, §3.11] |
| Sync with the AED API partner | P8 | [PLAN P8] |
| Heartbeat, movement, live Asset Map | P9 | [PLAN P9-02 to P9-07] |
| Units owned by individuals (home use) | later spec | [PROFILE §7, owner decision 22/12/2026: companies only] |

## 2. Business rules

### 2.1 AED
- A1 Every AED has a human number `AED-nnnnnn` from the numbering service, never changed or reused. [P3-ER; STD migration 0301 seeds type `AED`, width 6]
- A2 Serial number, brand and model are required. [DIGEST §7; REF 10388]
- A3 The serial number is unique among AEDs, ignoring case. [REF 11636 upload check] Whether two brands can share a serial is OQ-14.
- A4 An AED is in exactly one lifecycle state: `available`, `active` or `retired`. [REF 1511, 1535 for the first two; REF 12853 and tab "Retired / replaced" for the third] The prototype stores a retired unit as `state=active` with status `Decommissioned` [REF p120Retired]; the separate value `retired` is [PROPOSED].
- A5 A new AED enters as `available`. [REF 1511] The mass upload may create it already installed when customer, site and installation date are given. [REF 11624]
- A6 Customer, site and installation date are set together or empty together. [P3-ER: 422 on the missing field]
- A7 The site must exist, belong to the chosen customer and be `Active`. [P3-ER: 422 on `siteId`]
- A8 An AED stays where it is when its customer or site later becomes inactive. Nothing cascades. [P3-ER]
- A9 The installation date cannot be in the future. [REF 11436]
- A10 A retired AED cannot be allocated, moved, replaced or retired again (409 `AED_RETIRED`). [P3-ER; REF 12845] No components can be added to it. [REF 6587]
- A11 There is no delete endpoint; records are retired. [PLAN "no hard deletes"] The mock API let an in-stock AED be deleted [P3-ER]; a wrong entry is corrected by edit or retired. [PROPOSED, OQ-15]
- A12 Safety checks before a unit is installed, by Allocate or as the new unit in Replace AED: [DEC-1] A battery marked low by staff blocks the installation like an expired one. [DEC-25]
  - refused when availability is `Under Repair`, `Inspection Required` or `Reserved`;
  - refused when a fitted battery or pads are expired on the installation date;
  - when a battery or pads expiry date is unknown, or no such part is recorded, the user is warned and must give a reason, which is kept in the history;
  - only an administrator may release a `Reserved` unit.
  The prototype blocks only `Under Repair`. [REF 1845]
- A13 The mass upload records units that are already on site. It does not install them, so A12 does not refuse a row; the report lists units with an unknown or expired date. [PROPOSED]
- A14 A unit may move to another site of the same customer. It goes to another customer only by returning to stock first. A unit may return to stock without a replacement and is then `Inspection Required`. A reason is always required. [DEC-3]
- A15 Only an administrator may retire a unit that is not being replaced. A reason is required and it is final. [DEC-4] Retiring the old unit inside Replace AED (R6) needs only `aed.replace`.
- A16 An AED that moves or returns to stock leaves its cabinet, and that link is closed. A cabinet that still holds an AED cannot move, return or retire until the AED is taken out. [PROPOSED, follows DEC-9]

### 2.2 Cabinet
- B1 Every cabinet has a number `CAB-nnnnn`. [REF 2303 "Cabinet ID"; five-digit form used across the reference] It needs a new sequence type `CAB`, width 5. [PROPOSED]
- B2 Serial number, cabinet stock code, description/model and cabinet type are required. [DIGEST §7; REF 11525, 11526]
- B3 The serial number is unique among cabinets, ignoring case. [REF 11641]
- B4 Lifecycle, allocation, move, return and retirement follow A4 to A11 and A14 to A16. The availability checks of A12 apply too. [REF 2402; DIGEST §3.3] Exact placement is required when a cabinet is allocated. [REF 2409]
- B5 `Cabinet locked` defaults to Yes. When Yes, a lock remark is required (how the cabinet is opened, max 300). [DIGEST §7; REF 11539, 11546]
- B6 A cabinet has no contract of its own. It is covered through the AED inside it. [REF 11574]
- B7 Trackers are linked to AEDs, never to cabinets. [REF 6456]

### 2.3 Cabinet and AED link
- L1 A cabinet holds at most one AED, and an AED is in at most one cabinet. [REF 11588: linking an AED that sits elsewhere empties the other cabinet]
- L2 Only AEDs of the same customer can be linked. [REF 11582]
- L3 Linking an AED that is in another cabinet empties that cabinet in the same transaction, after a warning. [REF 11588]
- L4 A cabinet may stay on site empty. [REF 11582 "leave the cabinet empty"]
- L5 A change needs an effective date (not in the future) and a reason. [REF 11584-11589] Reasons: `AED replaced`, `AED moved to this cabinet`, `Cabinet replaced`, `Correction of the record`, `AED removed`, `Other`. [REF 11577]
- L6 A cabinet can hold only an AED recorded at the same site. An AED at another site is moved first (A14). [DEC-9] The prototype only warns. [REF 11588]

### 2.4 Replace AED
- R1 Only an `active` AED can be replaced, once. [REF 12845]
- R2 The new unit must be `available` [REF 12855] and pass the safety checks of A12. [DEC-1]
- R3 The new unit takes over customer, site, location and cabinet, and gets its own QR code. The old unit's code is voided when that unit is retired and stays with it when it goes back to stock (DEC-26). Both records stay and show each other. [REF 12849] The prototype also moves contract cover; that belongs to P7 (section 11).
- R4 Required: reason, replacement date (not in the future), new unit, and what happens to the old unit. Remarks are optional, max 200. [REF 12850-12855]
- R5 Reasons are a list that an administrator edits. Starting values: `Damaged`, `Faulty / spoiled`, `Warranty exchange`, `Renewal / upgrade`, `Lost / stolen`, `Other`. [REF 12816, 12868]
- R6 The old unit either becomes `retired`, or returns to `available` marked inspection required. [REF 12853, 12859]
- R7 A leased unit is replaced through the lease, which adds pending collection and handover. [REF 9085] Until P7 the register does not know which units are leased (section 11).
- R8 A tracker or SIM is not carried to the new unit automatically; staff move it as a separate step. The dialog says so. [REF 12846-12862] When the old unit returns to stock, they stay on it. When it is retired, S10 applies: the dialog asks what happens to each one before it can be saved. [DEC-6]

### 2.5 Components: pads and battery
- P1 Pads and battery are components of the AED, not AED fields. [DIGEST §7, v88]
- P2 Types: `Battery`, `Adult pads`, `Paediatric pads`, `Rescue kit`, `Carrying case`, `Signage`, `Mounting bracket`, `Other accessory`. [REF 6509]
- P3 Expiry applies to pads, rescue kit and other accessory [REF 6509, 6574] and to the battery [DEC-2]; not to carrying case, signage or bracket.
- P4 Staff may type a battery expiry date. It is marked "entered by staff". [DEC-2] The prototype shows a battery date only from a source record. [REF 6574]
- P5 Expiry display: no date is `Unknown`; past is `Expired`; 0 to 90 days is `Expiring ≤90 Days`; later is `Good`. [REF 1662] Days are counted in Asia/Singapore. [PLAN line 689]
- P6 `Unknown` is never shown or counted as good. [REF 1662 keeps it separate]
- P7 A replacement keeps the removed part in the history. It is never overwritten. [REF 6617]
- P8 Replacement reasons: `Expiry approaching`, `Expired`, `Used in rescue / event`, `Low battery indicator`, `Damaged or faulty`, `Manufacturer recall`, `Preventive replacement`, `Other`. [REF 6594]
- P9 On some HeartSine models the reference lists the same part number for battery and adult pads, a combined cartridge. [REF 6511] One cartridge replacement updates both the battery and the pads record, in one transaction. [DEC-2] Which models use one is a yes/no mark on the model in the lookup list, kept by an administrator. [PROPOSED]

### 2.6 Device identity
- D1 A tracker link holds the tracker id, a serial of exactly 7 digits, the provider, link date, reason and notes. [REF 6457, 4395]
- D2 A tracker is linked to at most one AED at a time. [REF 6459]
- D3 An AED has at most one current tracker. Changing it closes the old link with an end date, keeps it in history and requires a reason. [REF 6456-6460]
- D4 AED API registration states: `Registered`, `Not Registered`, `Sync Warning`, `API Error`. [REF 1741] In P4b only the external id is recorded. The state stays `Not Registered` until P8 delivers sync. [PROPOSED]
- D5 A tracker id or serial identifies a device. It is never accepted as a credential. [PROPOSED; STD security]

### 2.6a Tracker and SIM units: who owns them and when they leave stock
This section is the agreed rule for this spec and `inventory.md`.

- S1 The asset module owns the unit records of AEDs, cabinets, trackers and SIM cards, with their availability, links and history. [DEC-11] Inventory owns only the stock code and the warehouse list. It holds no quantity and no ledger row for a serial unit. [PLAN §5; REF 8139; `inventory.md` T6]
- S2 The dependency goes one way: assets reads inventory (stock code, warehouse). Inventory never calls assets and consumes none of its events. [PLAN §5, no cycles]
- S3 A unit leaves available stock at the moment it is linked or allocated. No parts-usage entry is made. [REF 8174-8175, 1905] The state change and the link are written in one transaction. The Allocate wizard has no SIM, tracker or stock step [REF 1891-1909], so trackers and SIMs are linked afterwards from the profile.
- S4 Pads, batteries and other quantity parts are different. They leave stock only when issued on a service visit (P6). The Replace component dialog records the change on the AED and does not deduct stock. [REF 11420, 11563, 8383]
- S5 A SIM is `available`, `linked` or `retired` (label "Retired / Not Reusable"). [REF 8037] "AED SIM" and "Tracker SIM" are not types: they say where the SIM is linked. [REF 12529-12547]
- S6 A SIM has one parent at a time, an AED or a tracker, and a parent has at most one SIM. A second SIM is refused with the hint to use Replace. [REF 8004-8006, 8043-8044] A retired AED accepts no SIM. [REF 8071]
- S7 Unlinking or replacing a SIM needs a choice: reusable (back to `available`) or not reusable (`retired`). [REF 8039, 8074] Replace closes the old link and opens the new one in one step. [REF 8075] Reassign moves a SIM to another parent. [REF 8077]
- S8 Changing a tracker that holds a SIM needs an explicit choice: leave the SIM in the removed tracker, move it to the new tracker, unlink as reusable, or unlink as not reusable. [REF 8098-8100]
- S9 A tracker unit is `available`, `linked` or `retired` (label "Removed from service"). [REF 8163-8167, 11936-11938; the stored values are PROPOSED] When a tracker is taken off an AED, staff must say whether it is reusable (back to `available`) or not reusable (`retired`, record kept). [DEC-5]
- S10 An AED cannot be retired while a tracker or SIM is on it, unless staff say, in the same step, what happens to each one: reusable or not reusable. [DEC-6] A unit meant for another AED is moved first. The prototype leaves both on the retired unit. [REF 12846-12862]
- S10a A tracker that is retired cannot keep a SIM: of the four choices in S8, "leave the SIM in the removed tracker" is offered only when the tracker is reusable. [PROPOSED, follows DEC-6]
- S11 Trackers are registered in batches: one stock code, many serials. [REF 11830-11842] SIMs are registered singly, in bulk or by upload, never through Receive stock. [REF 8143, 8268-8303] In the reference, adding trackers also posts a stock receipt; here registering the unit is the receipt. [DEC-11; `inventory.md` DEC-6]
- S12 The reference lets staff type a tracker id that is not in stock. [REF 11845] OQ-18.

### 2.7 QR codes
- Q1 Codes are `QR-nnnnnn`, generated in batches of 1 to 500 with an optional batch note (max 60). [REF 12980]
- Q2 A code is `available`, `linked` or `void`. [DIGEST §3.4 tabs]
- Q3 A code is linked to one AED or one cabinet. A code linked elsewhere must be unlinked there first. [REF 12972]
- Q4 Unlinking needs a reason and a choice: available again, or void. [REF 12974] This also corrects a code that was linked by mistake. [DEC-29]
- Q5 Voiding needs a reason (max 120) and is final. [REF 12972, 12975] Retiring an AED voids its code for good, also when it is the old unit of a replacement. [DEC-12, DEC-26] Retiring a cabinet voids its code too. [lead's reading of DEC-12]
- Q6 The QR image holds only the code, never a customer, site or link with a token. [PROPOSED; PLAN §8.6]

### 2.8 General
- G1 Allocation, link, replacement, component, tracker and QR changes are append-only history. A period is closed with an end date, never overwritten. [REF 1867, 1868, 2388]
- G2 Every change is audited with actor, time and reason. [PLAN §8.6]
- G3 Free text is checked for NRIC/FIN-shaped values and rejected. [CSC X2, DEC-21]
- G4 A site with AEDs, retired ones included, cannot be deleted. [P3-ER] CSC archives instead of deleting. Whether a site or customer with active units may be archived is OQ-12.

## 3. States

### 3.1 Lifecycle (AED and cabinet)

| From | To | Trigger | Evidence |
|---|---|---|---|
| (new) | available | create | [REF 1511] |
| (new) | active | mass upload with customer, site, date | [REF 11624] |
| available | active | allocate, or chosen as the new unit in Replace AED | [REF 1535, 12855] |
| active | retired | Replace AED, old unit "Retired" | [REF 12853] |
| active | available | Replace AED, old unit "Back to stock"; result `Inspection Required` | [REF 12853, 12859] |
| active | active (other site, same customer) | Transfer, with a reason | [DEC-3; REF 1867] |
| active | available (no replacement) | Mark available, with a reason; result `Inspection Required` | [DEC-3; REF 2389] |
| available or active | retired (no replacement) | Decommission, administrator, with a reason | [DEC-4, DEC-6; REF 1870, 1871] |

`retired` is terminal. [P3-ER `AED_RETIRED`]

### 3.2 Availability (state `available` only)
Values: `Available`, `Reserved`, `Inspection Required`, `Under Repair`. [REF 1748] Only `Available` units can be installed (A12), and only an administrator releases `Reserved`. [DEC-1] Who makes the other changes was not found in the reference and not asked: OQ-20.
`Reserved` here is a flag on one unit. Inventory reservations cover quantity parts only and never reserve an AED, cabinet, tracker or SIM. The reference shows a returned unit as "Not Available" [REF 12859], a value missing from its own list; this spec uses `Inspection Required`.

### 3.3 Operational status (state `active` only)
- AED: `Operational`, `Service Due`, `Under Maintenance`, `Fault Reported`, `Temporarily Removed`, `Decommissioned`. [REF 1739]
- Cabinet: `Operational`, `Attention Required`, `Fault`, `Under Maintenance`, `Temporarily Removed`, `Decommissioned`, `Unknown`. [REF 6642] It is the recorded physical condition, never derived from service dates or telemetry. [REF 6641]
- A newly installed unit starts as `Operational`. [REF 11638, 11644]
- `Decommissioned` is not stored: it is how state `retired` is displayed. [PROPOSED, follows A4]
- `Service Due` depends on service dates, which P6 owns. It is accepted by the filter but never set in P4b. [PROPOSED]
- No evidence shows which moves between the other values are allowed. Default: OQ-8.

### 3.4 Device health (derived, never stored)
Values: `Operational`, `Attention Required`, `Critical`, `Unknown`. [REF 1740] An active unit with no AED API link, no self-test and no inspection is `Unknown`. [REF 6545] Self-tests and inspections do not exist before P6 and P9, so P4b shows `Unknown` unless a reported fault makes it `Critical`. [REF 1709] It must never show `Operational` without a reading. [PROPOSED, safety]

## 4. Fields

Classes: N not personal, B business, P personal, PX personal and encrypted [CSC section 3]. "Req" is required on create. A limit without a reference line is [PROPOSED]. All rows also carry `id`, `created_at`, `created_by`, `updated_at`, `version` [STD].

### 4.1 AED

| Field | Type, limit | Req | Class | Evidence |
|---|---|---|---|---|
| aedNo | text 16, system | system | N | A1 |
| serialNo | text 40 | yes | N | [REF 11348] |
| brand | text 60, from the list | yes | N | [DIGEST §7; REF 12113] |
| model | text 60, depends on brand | yes | N | [REF 10379, 11639] |
| stockCode | text 40 | no | N | [REF 11352] |
| description | text 200 | no | N | [DIGEST §7] |
| sapIdCode | text 30 | no | N | [REF 11432] |
| connectionType | `Non-connected`, `Cellular`, `WiFi` | no | N | [REF 11430] |
| manufactureDate, purchaseDate | date | no | N | [DIGEST §7] |
| customerWarrantyExpiry, factoryWarrantyExpiry | date | no | B | [DIGEST §7] |
| shelfLifeExpiry | date | no | N | [REF 13301] |
| supplier | text 100 | no | B | [DIGEST §7] |
| condition | `New`, `Refurbished`, `Used — Good`; default `New` | no | N | [REF 11360] |
| storageLocation | text 100, state available only | no | N | [DIGEST §7]; typed until P5, then a warehouse id from inventory. A returned unit goes to the Main Stockroom [REF 12859]; `Inspection Required` keeps it from being used, not a quarantine location |
| availability | section 3.2 | system | N | [REF 1748] |
| doNo, customerPoNo | text 40 | no | B | [REF 11364] |
| soNo | text 40 | no | B | [DIGEST §7] |
| salesman | text 100 | no | P | [DIGEST §7] a person's name: OQ-11 |
| supportTeam | text 60 | no | N | [DIGEST §7] |
| assetType | `Customer`, `Factory`, `Scrapped`, `New`, `Leasing` | no | N | [REF 11368]; overlap: OQ-9 |
| assetStatus | `Active`, `Withdrawn`, `Faulty`, `Replaced`, `Recalled` | no | N | [REF 11369]; overlap: OQ-9 |
| notes | text 1000 | no | PX | [DIGEST §7]; free text may hold personal data [CSC X2] |
| customerId, siteId | id | with A6 | B | [P3-ER] |
| placement | text 120 | no | B | [REF 11362] |
| installedOn | date | with A6 | N | [P3-ER] |
| latitude, longitude | DECIMAL(9,6) | no | B | [REF 11433] "where the AED is installed"; visible with `aed.read` [DEC-7] |
| operationalStatus | section 3.3 | system | N | [REF 1739] |

`PM report references 1-4` [DIGEST §3.2] belongs to P6 and is left out.

### 4.2 Cabinet

| Field | Type, limit | Req | Class | Evidence |
|---|---|---|---|---|
| cabinetNo | text 16, system | system | N | B1 |
| serialNo | text 40 | yes | N | [DIGEST §7] |
| stockCode | text 40 | yes | N | [REF 11525] |
| cabinetType | text 60, from the list | yes | N | [REF 11526, 12113] |
| model | text 60 | yes; upload fills it from the stock code | N | [REF 10401, 11646] |
| manufacturer, supplier | text 100 | no | B | [DIGEST §7] |
| manufactureDate, purchaseDate, warrantyExpiry | date | no | N | [DIGEST §7] |
| condition, storageLocation, availability | as AED | no | N | [DIGEST §7] |
| locked | yes/no, default yes | yes | N | B5 |
| key | text 60 | no | PX | [DIGEST §7] security-sensitive [DEC-8] |
| lockRemark | text 300 | when locked | PX | [REF 11539] may name the key holder [DEC-8] |
| customerId, siteId, installedOn | as AED | with A6 | B | B4 |
| installationAddress | text 200, defaults to the site address | no | B | [REF 2409] |
| placement | text 120 | when allocated | B | [REF 2409] |
| operationalStatus | section 3.3 | system | N | [REF 6642] |

The first screen layer also shows connectivity, alarm and door [REF 2302]; the later layer drops those columns [REF 6647], so they are left out.

### 4.3 Component

| Field | Type, limit | Req | Evidence |
|---|---|---|---|
| type | list P2 | yes | [REF 6509] |
| partNo, description | text 40, 200 | no | [REF 6587, 6602]; 40 is the stock code length in `inventory.md` |
| serialNo, lotNo | text 40 | no | [REF 6604, 6605]; same lot length as `inventory.md` |
| expiresOn | date, only for types in P3 | no | [REF 6574]; battery included [DEC-2] |
| expirySource | `staff` now; other sources arrive with later modules | with expiresOn | "entered by staff" [DEC-2]; stored form [PROPOSED] |
| installedOn | date, not in the future | yes | [REF 6587, 11566] |
| removedOn, removalReason | date, list P8 | on replace | [REF 6607, 6594] |
| technician, jobNo | reference, text 20 | no | [REF 6609, 6610]; free reference until P6 |

All fields are class N except technician (a staff user id, P). A "battery low" mark set by staff ends when the battery is replaced [DEC-25], or when an administrator removes a mark that was set by mistake, with a reason [DEC-28].

### 4.4 Device link, QR code, photo and document

| Entity | Fields | Evidence |
|---|---|---|
| Tracker unit | provider, deviceId text 60 (required), serialNo 7 digits (required), stockCode text 40, receivedOn (not in the future), supplier, doNo, warrantyExpiry, storageLocation, state (S9) | [REF 6457, 11830-11842] |
| Tracker link | tracker, AED, linkedOn, unlinkedOn, reason, notes | [REF 6457-6460] |
| SIM card | iccid (required, digits, checked format), mobileNo, stockCode text 40, supplier, simExpiry, storageLocation (main or secondary stockroom, while not linked), state (S5) | [REF 8048, 12549-12553] |
| SIM link | SIM, parent (AED or tracker), linkedOn (not in the future), unlinkedOn, reusable yes/no, reason | [REF 8039-8044, 11803] |
| AED API link | externalId text 60, state (D4) | [REF 1741; DIGEST §3.2 API tab] |
| QR code | code, batch, batchNote text 60, state, linked unit, void reason text 120 | [REF 12975, 12980] |
| Photo | up to 12 per record; JPG or PNG [lead's reading of DEC-19]; up to 10 MB [DEC-27]; stays off until photo metadata such as GPS is removed | [REF 13003, 13004] |
| Document | category, start, end and reminder dates; up to 10 MB [DEC-27] | [DIGEST §3.2; REF 2233] |

## 5. Data model

Conventions: `BINARY(16)` UUIDv7 ids, `DATETIME(3)` UTC, `DATE` for calendar dates, no ENUM, no hard delete [STD]. No foreign keys to other modules' tables; customer and site are checked through the `customers` Go interface [PLAN principle 3]. Tables are not partitioned: business data is small [PLAN line 569]. All names below are [PROPOSED].

| Table | Purpose | Unique keys | Other indexes |
|---|---|---|---|
| `aeds` | section 4.1 plus `serial_key`, `battery_expires_on`, `pads_expires_on` (copies for lists), `replaced_by_id` | `uq_aeds_no(aed_no)`, `uq_aeds_serial(serial_key)` | `ix_aeds_state_no(state, aed_no, id)`, `ix_aeds_state_inst(state, installed_on, id)`, `ix_aeds_site(site_id, state, aed_no, id)`, `ix_aeds_customer(customer_id, state, aed_no, id)`, `ix_aeds_pads(state, pads_expires_on, id)` |
| `cabinets` | section 4.2 | `uq_cabinets_no(cabinet_no)`, `uq_cabinets_serial(serial_key)` | `ix_cabinets_state_no(state, cabinet_no, id)`, `ix_cabinets_site(site_id, state, cabinet_no, id)`, `ix_cabinets_customer(customer_id, state, cabinet_no, id)` |
| `asset_secrets` | encrypted notes, key and lock remark; `key_ver` | PK `(asset_kind, asset_id)` | none |
| `asset_placements` | placement history: unit, customer, site, placement, from, to, reason | `uq_place_current(asset_kind, current_marker)` | `ix_place_asset(asset_kind, asset_id, from_on, id)`, `ix_place_site(site_id, from_on, id)` |
| `aed_cabinet_links` | which AED was in which cabinet, from, to, reason | `uq_link_aed(current_aed)`, `uq_link_cabinet(current_cabinet)` | `ix_link_aed(aed_id, from_on, id)`, `ix_link_cabinet(cabinet_id, from_on, id)` |
| `aed_components` | section 4.3 | none | `ix_comp_aed(aed_id, removed_on, type, id)`, `ix_comp_lot(lot_no, id)` |
| `aed_replacements` | old and new unit, reason, date, outcome, remarks | `uq_repl_old(old_active_marker)` | `ix_repl_new(new_aed_id)` |
| `aed_device_links` | tracker (by `tracker_id`) and AED API ids, from, to | `uq_dev_current(provider, current_device)`, `uq_dev_aed(link_kind, current_aed)` | `ix_dev_aed(aed_id, from_on, id)`, `ix_dev_tracker(tracker_id, from_on, id)` |
| `trackers` | tracker units, section 4.4 | `uq_trk_device(provider, device_id)`, `uq_trk_serial(provider, serial_no)` | `ix_trk_state(state, serial_no, id)` |
| `sim_cards` | SIM units, section 4.4 | `uq_sim_iccid(iccid)` | `ix_sim_state(state, iccid, id)`, `ix_sim_expiry(state, sim_expiry, id)` |
| `sim_links` | which SIM was in which AED or tracker, from, to | `uq_siml_sim(current_sim)`, `uq_siml_parent(parent_kind, current_parent)` | `ix_siml_sim(sim_id, from_on, id)`, `ix_siml_parent(parent_kind, parent_id, from_on, id)` |
| `qr_codes` | section 4.4 | `uq_qr_code(code)`, `uq_qr_asset(asset_kind, current_asset)` | `ix_qr_state(state, code, id)`, `ix_qr_batch(batch_id, code, id)` |
| `asset_files` | photo and document metadata; the file is in S3 | none | `ix_files_asset(asset_kind, asset_id, kind, id)` |
| `asset_lookups` | brands, models, cabinet types, reasons | `uq_lookup(list, parent, value)` | none |
| `asset_imports`, `asset_import_errors` | same shape as `customer_imports` [CSC section 4] | as there | as there |

- "Current" columns are generated: they hold the id while the end date is NULL, otherwise NULL. MySQL ignores NULLs in unique keys, so the database itself refuses a second current row. This is the approved `primary_marker` pattern. [CSC section 4]
- `old_active_marker` allows a unit that returned to stock to be replaced again later, while blocking two replacements of the same installation period.
- One code per unit (`uq_qr_asset`) is [PROPOSED]; the reference shows one code slot per unit [REF 12972].
- `aeds` has five secondary indexes, the limit in the database standard. Other filters use a prefix plus residual filtering until measured.
- `ix_comp_lot` lets staff find every unit holding a recalled lot. [PROPOSED; recall reason exists in REF 6594]

### 5.1 Queries

Each list ships `EXPLAIN FORMAT=TREE` evidence in its PR. No sort step, no full scan [STD].

| Id | Query | Expected index |
|---|---|---|
| Q1 | AED list by state, sorted by number | `ix_aeds_state_no` |
| Q2 | Active AEDs sorted by installation date | `ix_aeds_state_inst` |
| Q3 | AEDs of a site, or of a customer | `ix_aeds_site`, `ix_aeds_customer` |
| Q4 | Active AEDs with pads expiring in a window | `ix_aeds_pads` range |
| Q5 | AED by number or by serial | `uq_aeds_no`, `uq_aeds_serial` |
| Q6 | KPI counts by state and expiry | covering `ix_aeds_pads` |
| Q7 | Cabinet list by state; by site; by customer | the three `ix_cabinets_*` |
| Q8 | Current cabinet of up to 100 AEDs, and the reverse | `uq_link_aed`, `uq_link_cabinet` |
| Q9 | Placement history of a unit; of a site | `ix_place_asset`, `ix_place_site` |
| Q10 | Cabinet history of an AED; AED history of a cabinet | `ix_link_aed`, `ix_link_cabinet` |
| Q11 | Current and past components of an AED | `ix_comp_aed` |
| Q12 | Units holding a lot | `ix_comp_lot` |
| Q13 | Unit for a device id (used by P9 ingest) | `uq_dev_current` |
| Q14 | QR code lookup; codes by state; codes of a batch | `uq_qr_code`, `ix_qr_state`, `ix_qr_batch` |
| Q15 | Available units for the Replace dialog, same model first | `ix_aeds_state_no`, model order applied to a capped page |
| Q16 | All AEDs, any state, sorted by number | `uq_aeds_no` |
| Q17 | Trackers by state; count per state | `ix_trk_state` |
| Q18 | SIMs by state; SIMs expiring in a window; count per state | `ix_sim_state`, `ix_sim_expiry` |
| Q19 | Current SIM of up to 100 AEDs or trackers; "AED SIMs" and "Tracker SIMs" tabs | `uq_siml_parent` |
| Q20 | Link history of a SIM, of a tracker | `ix_siml_sim`, `ix_dev_tracker` |

- The "All" tab uses Q16. Customer and site names come from the `customers` interface for the ids on the page, in one batch.
- Free-text search uses Meilisearch [PLAN §10.7]. Allowed keys: number, serial, brand, model, stock code, site id, customer id, state. Never notes, key, lock remark, salesman, coordinates or placement. [PROPOSED]

## 6. API endpoints

Contract-first in `contracts/openapi/api.yaml`. Conventions follow the approved customers spec [CSC section 5]: problem+json with stable codes, `ETag`/`If-Match` on PATCH, keyset lists with a maximum of 100, `Idempotency-Key` on every POST that changes data. Staff audience only. Paths are [PROPOSED].

| Method and path | Permission | Notes |
|---|---|---|
| `GET /v1/aeds` | `aed.read` | filters: state, customerId, siteId, brand, model, operationalStatus, availability, condition, padsExpiry, installedFrom/To, hasCabinet; sort: aedNo, installedOn, padsExpiresOn |
| `GET /v1/aeds/summary` | `aed.read` | KPI and tab counts |
| `POST /v1/aeds` | `aed.create` | 409 `DUPLICATE_SERIAL` |
| `GET`, `PATCH /v1/aeds/{id}` | `aed.read`, `aed.update` | PATCH cannot change state, customer, site or cabinet |
| `POST /v1/aeds/{id}/allocate` | `aed.assign` | customer, site, installation date, optional cabinet; `unknownExpiryReason` when A12 needs it; 409 `AED_NOT_AVAILABLE`, `PARTS_EXPIRED`; 422 `UNKNOWN_EXPIRY_REASON_REQUIRED`, `SITE_NOT_ACTIVE`, `SITE_CUSTOMER_MISMATCH` |
| `POST /v1/aeds/{id}/replace` | `aed.replace` | R4 fields, plus the choice per tracker and SIM when the old unit is retired; 409 `ALREADY_REPLACED`, `AED_NOT_AVAILABLE`, `PARTS_EXPIRED`; 422 `UNKNOWN_EXPIRY_REASON_REQUIRED`, `DEVICE_DISPOSITION_REQUIRED` |
| `POST /v1/aeds/{id}/transfer`, `/return-to-stock` | `aed.assign` | reason; 422 `SITE_CUSTOMER_MISMATCH` for another customer's site [DEC-3] |
| `POST /v1/aeds/{id}/retire` | `aed.retire` | reason; choice per tracker and SIM, otherwise 422 `DEVICE_DISPOSITION_REQUIRED` [DEC-4, DEC-6] |
| `POST /v1/aeds/{id}/availability`, `POST /v1/cabinets/{id}/availability` | `aed.update`, `cabinet.update`; leaving `Reserved` needs `aed.release` | reason; OQ-20 |
| `POST /v1/aeds/{id}/components/{componentId}/battery-low/remove` | `aed.release` | removes a mark that was set by mistake; reason [DEC-28]; 409 when the battery is not marked |
| `POST /v1/aeds/{id}/status` | `aed.update` | reason required; OQ-8 |
| `GET /v1/aeds/{id}/placements`, `/cabinet-history`, `/components`, `/activity` | `aed.read` | keyset |
| `POST /v1/aeds/{id}/components` | `aed.update` | add |
| `POST /v1/aeds/{id}/components/{componentId}/replace` | `aed.update` | closes the old part and creates the new one; a combined cartridge closes and creates both battery and pads [DEC-2]; 409 `COMPONENT_ALREADY_REMOVED` |
| `POST /v1/aeds/{id}/tracker`, `POST /v1/aeds/{id}/tracker/unlink` | `aed.device_link` | 409 `DEVICE_ALREADY_LINKED`, 422 `INVALID_TRACKER_SERIAL`, `DEVICE_DISPOSITION_REQUIRED` when the removed tracker has no reusable yes/no (S9), `SIM_DISPOSITION_REQUIRED` when the tracker holds a SIM (S8) |
| `PUT /v1/aeds/{id}/api-registration` | `aed.device_link` | external id only (D4) |
| `GET /v1/trackers`, `/summary`, `/{id}`; `GET /v1/sim-cards`, `/summary`, `/{id}` | `device_unit.read` | filters: state, stockCode, where linked; the summary feeds the counts on the Inventory page |
| `POST /v1/trackers`, `PATCH /v1/trackers/{id}`; `POST /v1/sim-cards`, `PATCH /v1/sim-cards/{id}` | `device_unit.manage` | one or many units per call (max 200 [PROPOSED]); 409 `DUPLICATE_DEVICE`, `DUPLICATE_ICCID`; 422 `INVALID_ICCID` |
| `POST /v1/sim-cards/{id}/link`, `/unlink`, `/replace`, `/reassign` | `aed.device_link` | S5 to S7; 409 `SIM_ALREADY_LINKED`, `SIM_RETIRED`, `PARENT_HAS_SIM`; 422 `SIM_DISPOSITION_REQUIRED` |
| `GET`, `POST /v1/cabinets`; `GET`, `PATCH /v1/cabinets/{id}`; `GET /v1/cabinets/summary` | `cabinet.read`, `cabinet.create`, `cabinet.update` | as for AEDs |
| `POST /v1/cabinets/{id}/allocate` | `cabinet.assign` | placement required (B4) |
| `POST /v1/cabinets/{id}/transfer`, `/return-to-stock`, `/retire` | `cabinet.assign`, `cabinet.assign`, `cabinet.retire` | reason; 409 `CABINET_NOT_EMPTY` (A16) [DEC-3, DEC-4] |
| `POST /v1/cabinets/{id}/link-aed` | `cabinet.assign` | `aedId` or null, effective date, reason; the response names the cabinet that was emptied; 422 `AED_AT_OTHER_SITE` [DEC-9] |
| `GET /v1/cabinets/{id}/access` | `cabinet.read_access` | key and lock remark; audited; `no-store` |
| `GET /v1/qr-codes`, `GET /v1/qr-codes/{code}` | `qr.read` | the lookup returns the linked unit only if the caller may read it |
| `POST /v1/qr-codes/batches`, `GET /v1/qr-codes/batches/{id}/print` | `qr.manage` | 1 to 500 codes; PDF |
| `POST /v1/qr-codes/{code}/link`, `/unlink`, `/void` | `qr.manage` | 409 `QR_ALREADY_LINKED`, `QR_VOID` |
| `POST`, `GET /v1/{aeds or cabinets}/{id}/files`; `DELETE .../files/{fileId}` | `.update`, `.read`, `.update` | short-lived signed URL; delete removes the object and keeps an audit entry |
| `POST /v1/asset-imports`, `POST /v1/asset-imports/{id}/commit`, `GET .../errors` | `aed.import` (step-up) | section 9 |
| `POST /v1/aeds/export`, `POST /v1/cabinets/export` | `aed.export` (step-up) | section 9 |
| `GET`, `PUT /v1/asset-lookups/{list}` | `aed.read`, `settings.manage` | administrator edits lists [REF 12868] |

Common errors: 400, 401, 403, 404 (also for records out of scope), 409 `VERSION_CONFLICT`, `AED_RETIRED`, 413, 422, 429. A missing step-up is 401 `auth.step_up_required`, as in the approved contract.

Codes in capitals are short names for this document. The contract writes them in the approved lowercase dotted style, for example `aed.duplicate_serial`, `aed.retired`, `version_conflict`. [CSC section 5]

## 7. Permissions and roles

`aed.read`, `aed.create`, `aed.update`, `aed.retire` and `aed.export` are listed in the identity placeholder table [IDN §6.2]. The others are [PROPOSED] additions.

| Permission | administrator | office_staff | manager | auditor | technician | customer |
|---|---|---|---|---|---|---|
| `aed.read`, `cabinet.read`, `qr.read` | yes | yes | yes | yes | no until P6 [DEC-10] | no |
| `aed.create`, `aed.update`, `cabinet.create`, `cabinet.update` | yes | yes | no | no | no | no |
| `aed.assign`, `aed.replace`, `cabinet.assign`, `aed.device_link`, `device_unit.manage`, `qr.manage` | yes | yes | no | no | no | no |
| `device_unit.read` | yes | yes | yes | yes | no until P6 [DEC-10] | no |
| `cabinet.read_access` [DEC-8] | yes | yes | no | no | from P6, assigned visits only | no |
| `aed.retire`, `cabinet.retire` [DEC-4], `aed.release` [DEC-1, DEC-28] | yes | no | no | no | no | no |
| `aed.import`, `aed.export` (sensitive) | yes | no | no | no | no | no |

- Manager and auditor get read permissions only. [IDN §6.3: all domain `*.read`]
- Import and export are administrator only, matching the approved customers spec. [CSC DEC-20, DEC-24]
- Technician scope is `assigned` [IDN §6.3]. Nothing is assigned to a technician until P6, so the scope would match no unit today. Access is refused until then, not widened to `all`. [DEC-10]
- The customer role has no access. [CSC DEC-16; no portal spec exists]

## 8. Events

Envelope and outbox per ADR 0013. Payloads carry ids, states, dates and reason codes only; never notes, names, key details or coordinates. All names are [PROPOSED].

| Event | When | Likely consumers |
|---|---|---|
| `aed.created.v1`, `aed.updated.v1`, `cabinet.created.v1`, `cabinet.updated.v1` | record created or edited | search indexer |
| `aed.allocated.v1`, `cabinet.allocated.v1` | unit placed at a site | P6, P7 |
| `aed.moved.v1`, `aed.returned.v1`, `aed.retired.v1` | transfer, return to stock, retire (DEC-3, DEC-4), or Replace AED outcome | P6, P7, P9 |
| `aed.replaced.v1` | Replace AED; old id, new id, reason, outcome | P6, P7, P9 |
| `aed.component_replaced.v1` | pads, battery or other part changed | P6 |
| `aed.cabinet_changed.v1` | link changed | P6 |
| `aed.device_linked.v1`, `aed.device_unlinked.v1` | tracker or API id changed | P9 |
| `sim.linked.v1`, `sim.unlinked.v1` | SIM link changed; ids and disposition only, no ICCID or number | none yet [PROPOSED] |

Inventory consumes none of these events (S2). Stock changes caused by a component are posted by P6 through the inventory interface.

Consumed: customer and site change events, only to refresh the search index. They change no AED data (A8).

## 9. PDPA, import and export

Row D16 of the PDPA inventory already covers this module and has open cells for basis, retention and photo deletion. The DPO closes them; this section is a technical design, not legal advice.

| Data | Class | Protection |
|---|---|---|
| Notes, key, lock remark | PX | field-encrypted in `asset_secrets`; not in lists, search, events or exports. Key and lock remark: administrator and office staff, assigned technicians from P6, each view recorded [DEC-8] |
| Salesman | P | not in search, events or exports; OQ-11 |
| Photos and documents | P (may show people) | private S3 with KMS; signed URLs; image metadata, including phone GPS, removed on upload [PROPOSED]. Visible with `aed.read` (cabinets: `cabinet.read`); kept while the record exists; the upload dialog tells staff to avoid people; a photo is deleted on request [DEC-7] |
| Installation coordinates | B | describes where a unit hangs, not a person; visible with `aed.read` [DEC-7]; not in events or search |
| Placement and history | B | plain; checked for NRIC-shaped values (G3) |
| Tracker id and serial | B | plain, needed for lookup; never logged with a location |
| SIM ICCID and mobile number | B | identify a device, not a person; masked in logs, not in events or the search index [PROPOSED] |
| Live location and movement | P9 | not stored here [PLAN P9] |

- Retention: AED, cabinet and history records are kept as the asset ledger. [PROPOSED, in line with CSC DEC-29] Import files expire in 24 hours. [CSC section 8.4]
- NRIC/FIN: no field exists here. [PLAN §8.6]

**Import** follows the approved customers import: dry run first, create-only, administrator, CSV up to 5 MB, error report without personal values. [CSC DEC-20, section 5]
- Upload order: customers, sites, AEDs, then cabinets. [REF 11609, 11646]
- Row limit 2,000 [REF 11610]; the customers import allows 5,000. Default: 5,000 for both. [PROPOSED]
- AED columns: Serial Number, Brand, Model (required), then the optional columns of section 4.1 and Customer, Site, Placement, Installation Date. [REF 11624, 11639]
- Cabinet columns: Serial Number, Stock Code, Cabinet Type (required), then the optional columns of section 4.2, the same placement columns and AED Serial Number. That AED must already be installed at the same customer [REF 11646] and the same site [DEC-9].
- SIM upload: linked AED serial or tracker id, never both; a retired AED is refused; one SIM per parent. [REF 11803, 12549-12553]
- Component upload ("Upload — on AEDs", a button on the Inventory page): records parts already fitted, keyed by AED serial, stock code and lot, with the fields of 4.3. It never changes stock. [REF 11996, 12005]
- A blank customer means the unit goes to stock. A filled customer requires site and installation date. [REF 11624]

**Export** covers the current filtered view as CSV. [DIGEST §3.1] It leaves out every P and PX field and coordinates, neutralises spreadsheet formulas, and is audited with filters and row count. [CSC DEC-24] The menu also shows Excel [REF 1197], see IMP-5.

## 10. Concurrency and performance

| Risk | Protection |
|---|---|
| Two users allocate the same AED | `UPDATE aeds SET state='active' ... WHERE id=? AND state='available'`; the loser gets 409. `uq_place_current` is the second barrier |
| One new unit chosen in two Replace dialogs | the same guarded update on the new unit |
| The same unit replaced twice | guarded update on the old unit plus `uq_repl_old` |
| Move races with a cabinet change | both lock the AED row, then cabinet rows in id order |
| Two AEDs put in one cabinet | `uq_link_cabinet`; the loser gets 409 |
| Two people replace the same pads | the old component is closed with `WHERE removed_on IS NULL`; zero rows is 409, so no second set is recorded |
| Part expires or is replaced while the unit is being installed | A12 is checked inside the allocation transaction, after the AED row is locked |
| Pads replaced while the AED is retired | component writes lock the AED row and check the state |
| Site deactivated during allocation | the `customers` interface checks the site in the same transaction with a shared lock [CSC section 9, risk 3] |
| Tracker linked to two AEDs | `uq_dev_current`, plus guarded update `state='available'` on the tracker |
| One SIM linked twice, or two SIMs in one parent | `uq_siml_sim`, `uq_siml_parent`, plus guarded update on the SIM state |
| Tracker changed while its SIM is being moved | both lock the tracker row first, then the SIM row |
| QR code linked twice | guarded update on `state='available'` plus unique keys |
| Double click or retry | `Idempotency-Key` [STD p3-shared-mechanics] |
| Edit conflict | `version` check, 409 `VERSION_CONFLICT` |

- Lock order everywhere: site, AEDs by id, cabinets by id, trackers by id, SIMs by id, then history rows. Deadlock 1213 is retried by the shared helper.
- Status, history, audit and outbox rows are written in one transaction.
- Targets [PROPOSED, in line with CSC]: lists 200 ms, detail 100 ms, writes 250 ms at p95. The plan requires lists under 300 ms. [PLAN R1-01]

## 11. Boundaries with later modules

| Module | The register owns | The other module owns | Until it exists |
|---|---|---|---|
| Inventory (P5) | every serial unit (AED, cabinet, tracker, SIM), its state, and the components fitted | stock codes, warehouses, quantities and lots of parts, receipts of parts | stock code, storage location and part details are typed; no stock is deducted, and the screen says so |
| Procurement (P5.5) | `RegisterUnits`, called when a goods receipt contains serial units | orders and goods receipts | units are added by hand or upload |
| Service visits (P6) | operational status, component history | visits, inspections, PM dates, technicians | service columns show "Not recorded" |
| Contracts and leasing (P7) | the replacement event | coverage, "one contract in force per AED" [DIGEST §3.10], lease terms, handover, return | no contract data; Replace AED warns that contract or lease cover must be updated by hand |
| Partner (P8) | external id | registration sync and mismatches | state `Not Registered` |
| Telemetry (P9) | device-to-AED link, Q13 lookup, registered coordinates | messages, `device_state`, alerts, live map | no online or movement state is shown |

- Other modules use the Go interface only: `GetAED`, `AEDsBySite`, `AEDByDevice`, `RecordComponentReplacement`, `SetOperationalStatus`, `RegisterUnits`. [PROPOSED]
- From P5 the register calls inventory's `ItemsByID` and `MarkItemUsed` when a unit uses a stock code, so inventory can lock the code's type without calling back.
- The plan calls this module `assets` (PLAN §5); this spec's file and event names use `aed`. The Go package name follows the plan.
- P6 records pad and battery changes through `RecordComponentReplacement`, so there is one history.

## 12. Screens

Owner rule: the reference is the source of truth for the complete UI and UX, including navigation, screen structure, flows and interactions [CLAUDE.md "UI/UX source of truth"]. Visual values come from tokens and shared components (`docs/standards/ui-design.md`). Each screen is compared with the reference by screenshot.

A column, tab, filter or action whose module does not exist yet keeps its place in the final design. How it looks until then is OQ-13. The default: tabs and actions are hidden, and columns show "Not recorded".

### 12.1 AED Database (list page; `ref-list-aed-database.png`)
- Menu: Asset Management, AED Database, with a count. Breadcrumb: Asset Management, AED Database.
- Actions in order: QR codes, Refresh, Export (menu), Mass upload, Add AED (primary).
- KPI cards in order: Total AEDs, Active, Available, Service due ≤30d, Service overdue, Battery low / replace, Pads expiring, AED API issues. They filter the list when clicked. [DIGEST §3.1]
- Tabs with counts: All AEDs, Active AEDs (default), Available AEDs, Retired / replaced.
- Table tools: Comfortable/Compact, presets Standard, Service, Compliance and Inventory, column chooser, page size 25/50/100. [REF 1208, 1228]
- Search box "Search AED, serial, customer, site, cabinet...".
- Filters in order: Customer, Site (narrowed by customer), Brand, Model, Operational status, Device health, AED API, Battery, Pads, Service status, PM contract, Cabinet ID, Installation date, Technician, Location status. Applied filters show as chips.
- Columns, Active and All: AED, Serial number, QR code, Customer / Site, Cabinet ID, Device health, Battery, Pads, AED API, PM contract, Last service, Next PM. Optional: Installed, Operational status. [REF 6554]
- Columns, Available: AED ID, Brand / model, Serial, QR code, Battery, Pads, Warranty, Storage location, AED API, Condition, Availability, Allocate.
- Row menu: View AED, Edit AED, Create service job, Create inspection, Replace component, View location. [DIGEST §3.1]
- Default sort is Next PM, ascending. That date belongs to P6: until then the default is AED number (OQ-13).

### 12.2 Add and Edit AED (dialog)
- Subtitle: "Enters inventory as Available. Allocate to a customer later." [REF 1511]
- Section order: identity; dates, warranty and supplier; order details; Asset classification. [DIGEST §7; REF 11367] Internal ID is disabled with the hint "System-generated on save". [REF 11347]
- An installed unit also shows installation date, geo-location and location description. [DIGEST §7]

### 12.3 Allocate AED (wizard)
- Steps in the source: 1 Customer & site, 2 Cabinet & installation, 3 Contract & service, 4 Technician & notes, 5 Review. [REF 1891] The digest describes customer and site, then confirmation. [DIGEST §7] The flow must be run in the reference before the frontend starts.
- Step 1: Customer, Site (disabled until a customer is chosen). Step 2: "Install in cabinet" (an unassigned cabinet at that site) or no cabinet, and installation date. [REF 1901, 1902] Steps 3 and 4 depend on P7 and P6 (OQ-13).
- On finish: the Active tab opens with a confirmation message. [REF 1909]

### 12.4 AED profile (`ref-detail-aed-profile.png`)
- Header: picture, back link, brand and model, internal ID, serial, installed date, status badges, link to component history.
- Actions in order: Create service job, Inspection, Replace component, Replace AED, Edit AED, more menu. The digest also lists Link a QR code, Add photos and Link tracker. [DIGEST §3.2]
- Stat cards: Device health, Battery condition, Pads, Next PM, AED API, Cabinet ID.
- Tabs in order: Overview, Location, Tracking, Components, Service & Inspections, Contracts, Cabinet History, API / Premedic, Documents, Activity. [REF 2058]
- Overview: Connected services (AED API, Location Tracking Device) on the left, AED information on the right.

| Tab | P4b content | Later |
|---|---|---|
| Overview | all fields of section 4.1, photos | PM references (P6) |
| Location | registered placement, coordinates, change history, open in Google Maps | tracker source (P9) |
| Tracking | current link and link history | timeline and playback (P9) |
| Components | pads and battery cards with expiry, component list, replacement history | composition check against the stock code (P5) |
| Cabinet History | current cabinet and history | |
| API / Premedic | external id | sync and mismatches (P8) |
| Documents, Activity | complete | more activity sources |
| Service & Inspections, Contracts | | P6, P7 |

### 12.5 Dialogs on the AED
- **Replace AED**: Reason, Replacement date, Replacement AED (from stock, same model first; units refused by A12 are not offered), The old AED (Retired or Back to stock), Remarks. "Retired" adds one question per tracker and SIM on the old unit. [DEC-6] Opens with the note that the replacement takes over the old unit's place. [REF 12849-12854]
- **Replace component**: choose the component, then new part number, serial, lot, expiry, date, reason, technician, job. [REF 6596-6610]
- **Add component**: type first; the expiry field follows the type. [REF 6574, 6587]
- **Link tracker / Change tracker**: AED and provider (disabled), tracker id, 7-digit serial with live format check, link date, reason (required on change), notes. [REF 6457] Removing a tracker asks "Reusable" or "Not reusable". [DEC-5]
- **Transfer, Mark available, Decommission** (profile, more menu): new site of the same customer (Transfer only), date, reason. [DEC-3, DEC-4] Decommission is shown to administrators only and asks about each tracker and SIM. [DEC-6]
- **Link a QR code**: scan or type the code. [REF 12971]

### 12.6 Cabinet Database, profile and dialogs
- Actions: QR codes, Refresh, Export, Mass upload, Add Cabinet. [DIGEST §3.3]
- KPIs: Total cabinets, Active, Available, Service overdue, Inspection due ≤30d, Inspection overdue, No PM contract, Fault / attention.
- Tabs: Active Cabinets, Available Cabinets.
- Filters: Customer, Site, Cabinet model, Cabinet type, Cabinet status, Current AED, With AED / Empty, PM contract, Service status, Inspection status, Installation date, Technician.
- Columns, Active: Cabinet, Cabinet type, QR, Customer, Site / location, Current AED, Cabinet status, PM contract, Last service, Last inspection, Next service, Installed. [REF 6647]
- Columns, Available: Cabinet ID, Model, Serial, QR, Cabinet type, Condition, Storage location, Warranty, Availability, Allocate. [DIGEST §3.3]
- Row menu: View cabinet, Edit cabinet, View QR, Allocate cabinet. [DIGEST §3.3]
- Profile tabs: Overview, Location, Current AED, AED History, Service & Inspections, Contracts, Components, Documents, Activity. [REF 2520]
- Overview starts with "Stock code, lock and service". [REF 11599] The header has Link AED, or Change AED when one is linked. [REF 11597]
- Contracts tab shows the note that a cabinet is covered through its AED. [REF 11574]
- **Change AED**: New AED (same site only; an AED at another site is moved first [DEC-9]), Effective date, Reason, Notes (max 200), with warnings before saving. [REF 11582-11588]
- **Allocate cabinet** steps: Customer & site, Address & placement, AED & contract, Technician & GPS, Review. [REF 2400]

### 12.7 QR Codes (under Cabinet Database)
Tabs All, Available, Linked, Void. Columns: QR code, Status, Linked to, Batch, Generated, Linked. Actions: Generate QR codes (How many, Batch note), Download print sheet, Link, Reprint, Unlink, Void. [DIGEST §3.4]

### 12.7a SIM Cards and Trackers tabs (on the Inventory page)
The tabs sit on the page described in `inventory.md` 10.1; their content and data belong here.
- **SIM Cards**: tabs All SIMs, Available, AED SIMs, Tracker SIMs, Retired / Not Reusable. [REF 12529-12547] Actions: Add SIM card, bulk add, upload, Link, Replace, Reassign, Unlink. [REF 8074-8077, 8268-8303]
- **Trackers**: one row per device, linked and in stock together. [REF 8163-8167] Action: Add tracker (one stock code, warranty expiry, received date, supplier, delivery order number, many serials). [REF 11830-11842]
- **Link tracker** offers trackers in stock first. [REF 11845] When the old tracker holds a SIM, the dialog shows the four choices of S8.
- The tables and API are built in P4b. The two tabs appear with P5, when the Inventory page exists. Until then trackers and SIMs are handled from the AED profile. [OQ-19]

### 12.8 Asset Map
Delivered with P9-07; P4b only supplies the data. The reference screen has an AEDs / Cabinets / Both toggle, six KPIs, nine filters, a location tolerance in metres and a side list. [DIGEST §3.5; REF 1407, 4318] The menu entry appears with P9.

### 12.9 Proposed improvements
The approval of 23/12/2026 covered the ten questions, not this list. IMP-3, IMP-5 and IMP-6 are not built without the owner's approval.

| Id | Reference behaviour | Proposal | State |
|---|---|---|---|
| IMP-1 | Transfer, Mark available and Decommission were placeholders and are hidden in the running row menu | add real dialogs to the profile's more menu | needed by DEC-3 and DEC-4 |
| IMP-2 | Rows open by clicking anywhere, colour carries much of the status | keep the look; add keyboard access and a text label on every status [DIGEST §9 item 7, accessibility debt] | accessibility fix, no approval needed [CLAUDE.md] |
| IMP-3 | No way to list units by component lot | a "Lot number" filter, for recalls | waits for the owner |
| IMP-4 | Key and lock remark shown openly on the cabinet page | a "Show" button that records who looked | needed by DEC-8 |
| IMP-5 | Export menu offers CSV and Excel | CSV only at first | waits for the owner |
| IMP-6 | Every column sorts, including customer and site | sort only where an index exists (section 6 list) | waits for the owner |

## 13. Acceptance criteria and tests

Acceptance, seen in a running system:
1. An AED is added, allocated to an active site with a cabinet, and appears in the Active tab with its history.
2. Replace AED moves the place to the new unit, and each record shows the other.
3. A pads replacement updates the expiry on the list and keeps the removed part in history.
4. A unit without an expiry date shows `Unknown`, never `Good`.
5. A cabinet and an AED can each be found by QR code and by serial.
6. A retired AED refuses every change in A10.
7. A dry-run upload reports each bad row and writes nothing.
8. Every screen passes the screenshot comparison with the reference.
9. A unit with expired pads or battery, with a battery marked low by staff [DEC-25], or marked Reserved, Inspection Required or Under Repair, cannot be installed; one with an unknown date needs a reason. [DEC-1]
10. An AED with a tracker or SIM on it cannot be retired until each one has an answer. [DEC-6]

Tests:
- Unit: lifecycle transitions; expiry boundaries at -1, 0, 90 and 91 days on a Singapore date near midnight UTC; tracker serial format; same-customer and same-site rules; every A12 case, in Allocate and in Replace AED; combined cartridge updates both parts.
- Integration on real MySQL: every rule in section 2; audit and outbox rows in the same transaction; encryption round trip; `EXPLAIN` for Q1 to Q20; SIM and tracker rules S3 to S9; linking or allocating a unit writes no stock ledger row.
- Concurrency, 50 parallel calls each, exactly one success: allocate the same AED; the same new unit in two replacements; two AEDs into one cabinet; replace the same pads; link one tracker to two AEDs; link one SIM to two parents; link one QR code twice.
- Contract: every operation has a permission and its declared errors.
- Playwright: add, allocate, replace pads, replace AED, link a QR code.

Negative authorisation tests:

| Caller | Attempt | Expected |
|---|---|---|
| no session | any endpoint | 401 |
| customer user | any endpoint, own company's units included | 403 |
| auditor, manager | create, edit, allocate, replace, link tracker, link SIM, add tracker or SIM units, QR changes | 403 |
| auditor, manager | cabinet key and lock remark | 403 |
| office_staff | retire an AED or cabinet, release a reserved unit, remove a battery-low mark [DEC-28], import, export, edit lists | 403 |
| technician | any endpoint before P6 | 403 [DEC-10] |
| administrator without recent step-up | import, export | 401 `auth.step_up_required` |
| any staff | PATCH with state, customer, site or cabinet | 400, unchanged |
| any staff | signed file URL after expiry | refused by S3 |
| any | logs, events, search documents and exports scanned for notes, key and lock remark | none found |

## 14. Decisions and remaining points

### 14.1 Decisions
All decided by the project owner on 23/12/2026, each as recommended.

| Id | Decision | Was |
|---|---|---|
| DEC-1 | **Safety.** A unit marked Under Repair, Inspection Required or Reserved, or with expired pads or battery, is not installed. An unknown date gives a warning and needs a reason. Only an administrator releases a reserved unit | OQ-1 |
| DEC-2 | **Safety.** Staff may type a battery expiry date, marked "entered by staff". One HeartSine cartridge replacement updates both battery and pads | OQ-2 |
| DEC-3 | An installed AED or cabinet may move to another site of the same customer. To another customer only by returning to stock first. Return to stock without a replacement is allowed; the unit is then Inspection Required. A reason is always required | OQ-3 |
| DEC-4 | Only an administrator retires a unit that is not being replaced; reason required; final | OQ-4 |
| DEC-5 | A tracker taken off an AED is either reusable (back to available stock) or not reusable (removed from service, record kept); staff must choose | OQ-16 |
| DEC-6 | An AED is not retired until staff say what happens to each tracker and SIM on it | OQ-17 |
| DEC-7 | **Privacy.** Staff with `aed.read` see exact coordinates and site photos. Photos are kept while the record exists; staff are told to avoid people; a photo is deleted on request | OQ-5 |
| DEC-8 | **Security.** The key and lock remark are read by administrators and office staff, and by assigned technicians from P6; stored encrypted, each view recorded | OQ-6 |
| DEC-9 | A cabinet does not hold an AED recorded at another site; the AED is moved first | OQ-7 |
| DEC-10 | Technicians have no access to the register until P6 | OQ-10 |
| DEC-11 | SIM records are owned by the AED module, like AEDs, cabinets and trackers: one record per unit, never a quantity in the stock ledger | `inventory.md` DEC-6 |
| DEC-12 | An AED retired without a replacement frees its cabinet, which stays at the site as empty. Its QR code is void for good; the history is kept | owner, 23/12/2026 |
| DEC-13 | A transfer without a new exact position clears the old one; the unit shows "position not recorded" until staff enter it. The old position stays in the history | owner, 23/12/2026 |
| DEC-14 | An AED returned to stock keeps its tracker and SIM. Staff may remove them by hand and then say whether each is reusable (DEC-5) | owner, 23/12/2026 |
| DEC-15 | With adult and child pads fitted, the earliest expiry date counts as the pad expiry of the AED; its page shows both dates | owner, 23/12/2026 |
| DEC-16 | Anyone who may edit cabinets may change a cabinet's status, with a reason; every change is kept in the history | owner, 23/12/2026 |
| DEC-17 | AED and cabinet exports work like the customer export: an emailed short-lived link that still needs sign-in; every download is recorded | owner, 23/12/2026 |
| DEC-18 | On Replace AED the new unit gets its own QR code; a code is never moved to another unit (a wrong link is corrected as in DEC-29) | owner, 23/12/2026 |
| DEC-19 | Documents on AEDs and cabinets may be PDF, JPEG, PNG, Word or Excel files. Every file is virus-scanned first; Office files are downloads only, and files with macros are refused [lead: docx and xlsx only] | owner, 23/12/2026 |
| DEC-20 | Removing a SIM from a tracker needs a reason, linking does not; both are kept in the history with person and time | owner, 23/12/2026 |
| DEC-21 | Anyone who may edit AEDs may change or clear the AED API id, with a reason; the old value stays in the history | owner, 23/12/2026 |
| DEC-22 | Adding a cabinet may include its map position and placing an AED in it at once. Both are optional, as in the reference; the install checks (DEC-1, DEC-9) apply | owner, 23/12/2026 |
| DEC-23 | A damaged or lost QR sticker is reprinted with the same code; every reprint is recorded | owner, 23/12/2026 |
| DEC-24 | The card "Battery low / replace" counts batteries that are expired, expire within 90 days, or are marked low by staff; live levels are added with telemetry (P9) | owner, 23/12/2026 |
| DEC-25 | An AED whose battery staff have marked as low cannot be installed; the battery is replaced first. Extends DEC-1 | owner, 23/12/2026 |
| DEC-26 | On Replace AED the old unit's QR code is voided when the unit is retired, and kept when it returns to stock | owner, 23/12/2026 |
| DEC-27 | One file attached to an AED or cabinet may be at most 10 MB, photos and documents alike; replaces the 15 MB and 50 MB limits | owner, 23/12/2026 |
| DEC-28 | An administrator may remove a "battery low" mark that was set by mistake, with a written reason; reason, person and time are kept in the history. Otherwise the mark ends only when the battery is replaced. Extends DEC-25 | owner, 23/12/2026 |
| DEC-29 | A QR code that was linked by mistake may be unlinked and linked to the right unit by anyone who may manage QR codes. Q4 stays as written: a reason, and the choice available again or void. DEC-18 covers Replace AED | owner, 23/12/2026 [lead: the reason comes from Q4] |

### 14.2 Points for the lead (not put to the owner, who may override)

| Id | Question | Recommended default |
|---|---|---|
| OQ-8 | Which operational status changes are allowed by hand? | Any to any except `Service Due` and `Decommissioned`, with a reason |
| OQ-9 | Asset type and Asset status overlap with state and condition (`Scrapped`, `Replaced`, `Active`) | Keep both as information only; they drive no rule |
| OQ-11 | Is Salesman free text or a staff user? | A staff user; uploads that match no user leave it blank and report it |
| OQ-12 | May a site or customer with active units be archived? | Yes with a warning; units stay (A8). This touches the approved customers spec, so lane A confirms |
| OQ-13 | How do columns, tabs, wizard steps and the default sort look before their module exists? | Hide tabs, actions and wizard steps; columns show "Not recorded"; sort by AED number |
| OQ-14 | Can two brands share a serial number? | No, one unique list as in the prototype |
| OQ-15 | May a wrongly created unit be deleted? | No; correct it or retire it |
| OQ-18 | May staff link a tracker that is not registered in stock, by typing its id? | Yes, as in the prototype; the unit record is created at the same moment, so no tracker exists without one |
| OQ-19 | When are SIM records built? | Records and API in P4b, because S8 and S10 need them; the two tabs with the Inventory page in P5. This follows the lead's note in PROGRESS.md (plan gap, item 8) |
| OQ-20 | Who changes availability between Available, Inspection Required and Under Repair, and who marks a unit Reserved? | Administrator and office staff, with a reason; releasing Reserved stays administrator only (DEC-1) |

## 15. Rollout

- Migrations are additive, one change per file, in the number range that `WORK-LANES.md` reserves for the lane. They add sequence types `CAB` and `QR` and the lookup starting values from sections 2 and 4.
- New permissions are added to the identity catalogue by lane A, together with the contract change.
- PDPA inventory row D16 is updated with DEC-7 and DEC-8 in the implementing PR.
- Not verified while writing: the reference was read as source, not run in a browser, and no SQL was executed. Indexes are expectations until P4b-02 attaches `EXPLAIN` output.

## 16. Approval
Approved by: project owner, 23/12/2026, with the recommendation on all ten questions (now DEC-1 to DEC-10). The owner answered the lead directly; the architect recorded the approval on the lead's instruction.
Not part of the ten questions, and so not decided by the owner: the points in 14.2, IMP-3, IMP-5 and IMP-6 in 12.9, and every value still marked [PROPOSED].
Status: Approved.
