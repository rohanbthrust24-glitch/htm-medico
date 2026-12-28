# Spec: service-helpdesk
Status: Approved by the project owner, 23/12/2026 (answer given to the lead and recorded here on the lead's instruction; section 15)

Phase P6, task P6-01. Two modules: `service` (technicians, visits, checklists, signatures) and `helpdesk` (tickets, SLA, calendars, email intake). [PLAN §5]

Evidence tags:

| Tag | Source |
|---|---|
| **[REF n]** | `reference/aed-database-144.html`, line n (read-only; no sample data copied) |
| **[DIGEST §x]** | `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md` |
| **[PLAN]** | `docs/plan/MASTER-PLAN.md` |
| **[CSC x]** | approved spec `customers-sites-contacts.md` |
| **[IDN]** | approved spec `identity.md` |
| **[AED]**, **[INV]** | approved specs `aed-register.md`, `inventory.md` |
| **[STD]** | `CLAUDE.md`, `docs/standards/*`, `docs/specs/p3-*.md` |
| **[DEC-n]** | owner decision (section 13.1). `[CSC DEC-n]`, `[IDN DEC-n]`, `[AED DEC-n]` and `[INV DEC-n]` belong to those other specs |
| **[PROPOSED]** | architect's proposal that was not put to the owner as a question; the owner may still change it |
| **[LQ-n]** | point for the lead (section 13.2); the text shows the default. Not decided by the owner |

The reference is a browser prototype. It proves screens and intent, not server rules. Several of its functions could be read only in part; where a rule depends on such a function, this spec says "not found".

## 1. Purpose and scope

In scope:
- Technicians: list, profile, active or inactive, qualifications. [DIGEST §3.8; PLAN P6-01]
- Service visits with guarded status changes, assignment, reschedule, cancel, start and stop. [PLAN P6-02; DIGEST §3.12]
- Checklists from versioned templates, results per asset, faults, incomplete reasons. [DIGEST §3.13; REF 9930-9957]
- Technician and customer signature captured in the app. [PLAN P6-07, §8.10]
- Parts used on a visit, posted to stock and to the AED record together. [REF 8230-8239, 8383; INV T7]
- Helpdesk tickets with `source`, queues, escalation, assignment history, holds, resolve and close. [PLAN P6-04; DIGEST §3.14]
- SLA rules, working hours, holiday calendar, timers, append-only SLA events. [PLAN P6-03, §8.7]
- `intake_message` and email intake from a mailbox the client configures. [PLAN P6-05, P6-06, §8.10]
- Notifications through the shared notification service. [STD p3-notification]

Non-goals:

| Not here | Where | Evidence |
|---|---|---|
| Zones, postal codes, technician allocation by zone, after-hours roster | later zone module | [CSC DEC-2; DIGEST §3.9] |
| Contract coverage, PM schedule generation, Commercial tab, delivery-order generation | P7 | [PLAN P7; DIGEST §3.13] |
| Corrective work orders with coverage gate and quotation | P7, because the gate needs contracts and quotations | [DIGEST §3.12] |
| RMA and AED activation cases | later slice; no case page was ever observed | [DIGEST §3.15] |
| Service programmes and batches | later slice | [DIGEST §3.17] |
| WhatsApp, voice, web chat, agent API | P8.5 | [PLAN §10.2] |
| API and telemetry events as ticket source | P8, P9 | [PLAN] |
| Offline capture, native app | later; the prototype only simulates it | [DIGEST §3.13; PLAN §8.10 "web first"] |
| Dispatch board, slot suggestions, performance report | not working or not observed in the reference | [DIGEST §3.8, §3.12] |

## 2. Business rules

### 2.1 Technicians
- T1 A technician is `active` or `inactive`. [DIGEST §3.8 "Set Inactive"; REF 7191] There is no delete. [PLAN]
- T2 Name, work email and work mobile are required. [DIGEST §7]
- T3 Only an active technician can be newly assigned. The current technician stays visible on a visit after becoming inactive. [REF 7325]
- T4 A visit may name a required qualification. The assign dialog shows whether each technician has it, but does not block. [REF 7332] Making it block: LQ-1.
- T5 A technician who uses the system has a user account with role `technician`. The technician record points to it. [PROPOSED; IDN R14]
- T6 Setting a technician inactive does not unassign visits; the screen lists the open ones. [PROPOSED; no rule found]

### 2.2 Visits
- V1 Every visit has a number `JOB-yy-nnnn`. [DIGEST §8.2; the numbering service already has type `JOB`]
- V2 Customer, site, service type and planned date are required; the planned date cannot be in the past at creation. [DIGEST §7; REF 10427-10436]
- V3 Service types: `Preventive Maintenance`, `Inspection`, `Corrective Maintenance`, `Installation`, `Battery Replacement`, `Pad Replacement`, `Cabinet Service`. [REF 10421] From a ticket the list also has `Connectivity Service` and `Event-Driven Intervention`. [REF 6858] One list with all nine values. [PROPOSED]
- V4 Priority: `Normal` (default), `High`, `Urgent`. [REF 10433] From a ticket, Critical becomes Urgent and High stays High; others become Normal. [REF 6864]
- V5 The scope is a set of AEDs and cabinets at that site. [REF 10430, 10431; DIGEST §3.13] Every asset must belong to the visit's site when added. [PROPOSED]
- V6 New visits need an `Active` site. When a site becomes `Inactive`, its open visits are cancelled. [CSC S5, DEC-13] A visit that has started is not cancelled; the coordinator is told. [PROPOSED, follows V9]
- V7 A completed or cancelled visit cannot be reassigned or rescheduled. [REF 7323, 7357]
- V8 `Overdue` is not a status. It is shown when the planned date is before today (Singapore) and the visit is open. [DIGEST §3.12 lists it as a tab; derivation PROPOSED]
- V9 A visit that has started cannot be cancelled: stop the job first. [REF 10456]
- V10 Cancelling needs a reason: `Customer request`, `Duplicate booking`, `Site not accessible`, `Contract ended`, `Created in error`, `Other`; `Other` needs remarks (max 200). [REF 10458, 10459]
- V11 The assign dialog shows how many jobs a technician has that day and week. It warns, it does not block. [REF 7336, 7332]

### 2.3 Work on site
- W1 Results are recorded only while the visit is `On Site`, `In Progress` or `Awaiting Customer`. [REF 8370, 8403]
- W2 A checklist template has a name, a version, sections, items and allowed results. Default results: `Pass`, `Fail`, `N/A`. [REF 9930-9944]
- W3 A visit keeps the template version it started with. Publishing a new version never changes past visits. [DIGEST §3.13 "versioned templates"; freeze PROPOSED]
- W4 The template texts come from an SOP draft that HTM has not approved. [REF 9928; DIGEST §3.13] No checklist is used before a technical person has approved it in writing, per equipment type. [DEC-5] Publishing a version therefore needs the approver's name, the date and the approval document; without them it is refused. [stored form PROPOSED]
- W5 An asset can be finished only when every item has a result [DEC-5] and the equipment is identified. If not, use "Cannot complete" with a reason. [REF 10084-10086] The reference also asks for before and after photos or a recorded exemption. [REF 10085]
- W6 Asset outcome: `Not started`, `In progress`, `Completed — ready`, `Completed — fault outstanding`, `Incomplete`. The outcome follows from the open faults. [REF 9946, 10088]
- W7 Readiness is recorded separately: `Ready for use`, `Not ready — fault outstanding`, `Out of service`, `Not assessed`. An AED with an open readiness, pads, battery or diagnostic fault cannot be recorded as ready. [REF 9947, 10087-10089] This is a safety rule and is enforced by the server.
- W8 With open faults, the technician records whether the customer was told: on site, or not yet. [REF 10089]
- W9 Incomplete reasons have two levels: six categories (customer, site access, equipment, technical and parts, contract and approval, operational) with codes such as `C01`, `S01`, `E01`, `T01`, `A01`, `O01`. Some categories name the department that follows up. [REF 9952-9957] The list is lookup data. [PROPOSED]
- W10 Parts used are recorded on the visit. One transaction reduces stock, adds the usage line to the visit and updates the AED's components. Completing a visit never moves stock. [REF 8230-8239, 8383] Mistakes are corrected by reversal. [DIGEST §3.13]
- W11 In the first release parts are deducted from the main stockroom when used on the visit. Van stock comes later if HTM uses it. [DEC-10] The prototype's "Issued to jobs", custody and returns [DIGEST §3.13; INV 10.7] are not built until then.

### 2.4 Signature
- G1 The sign-off has the technician's name, inspection date (not in the future) and signature, all required. [REF 10161-10169]
- G2 The customer part is either `Signed` (name required, designation optional, signature) or `Exception` (reason and remarks required). [REF 10162-10165]
- G3 Exception reasons: `Customer PIC not available to sign`, `Customer declined to sign`, `Site contact left before completion`, `Other`. [REF 10159]
- G4 An unsigned report is labelled as unsigned and goes to staff for review. Nobody may fill in a signature for the customer. [REF 10166]
- G5 Company chop: `Not applicable`, `Applied on the report`, `Required — not available`. [REF 10162] It is asked for only when the customer wants it; the default is `Not applicable`. [DEC-4]
- G6 A signature is an image with signer name, time, device and user. It is hashed and tied to the report version. It is not a legally qualified e-signature. [PLAN §8.10]
- G7 Changing results after signing creates a new report version, which is unsigned. The signed version is kept. [PROPOSED, follows G6]
- G8 A visit can be completed without the customer's signature, with a reason (G3). The report is marked unsigned and office staff follow up. [DEC-4]

### 2.5 Tickets
- H1 Every ticket has a number `AED-TKT-nnnnnn`. [DIGEST §8.2; REF 3465] New sequence type. [PROPOSED]
- H2 Required for staff entry: customer, site, contact, source, category, priority, queue, subject, description. AED and cabinet are optional; "AED not identified" is a normal state. [DIGEST §7; REF 6940, 3543]
- H3 Priorities: `Critical`, `High`, `Medium`, `Normal`. [REF 3544]
- H4 Categories: `AED Fault`, `AED Not Ready`, `Battery`, `Pads`, `Cabinet Alarm`, `Cabinet Offline`, `Missing AED`, `Location Issue`, `Premedic/API Issue`, `Service Request`, `General Enquiry`, `Emergency`, `Other`. [REF 6898]
- H5 `source` is one of `web_chat`, `whatsapp`, `voice`, `email`, `api`, `staff`. [PLAN §10.2] P6 creates only `email` and `staff`. The reference uses a longer list that mixes channel and origin (Phone, Technician, Customer Portal and others). [REF 4224] LQ-2.
- H6 Queues: Team 1, then Team 2, then Supervisor. [DIGEST §3.14] When a team's acceptance time ends without acceptance, the ticket moves to the next queue by itself. The Supervisor queue has no time limit. [REF 3535, 6836] The members of each team are set in Settings by an administrator. [DEC-2] Settings warns when a team has fewer than two active members. [DEC-2; warning form PROPOSED]
- H7 Staff can escalate by hand with a reason, only before acceptance and only below Supervisor. [REF 6810, 3535, 6836]
- H8 Assigning names a person but does not accept. The acceptance clock runs until that person accepts. After acceptance, ownership stays with the acceptor. [REF 6809, 6830]
- H9 Every assignment, escalation and acceptance is kept as history. [PLAN P6-04]
- H10 A ticket is resolved only after acceptance, and closed only after it is resolved. [REF 6817, 6818]
- H11 Resolving needs a resolution type and root cause. [REF 6880] Types and causes are the lists in REF 6878.
- H12 Closing needs a reason: `Customer confirmed resolution`, `No response from customer after resolution`, `Resolved by service visit`, `Duplicate of another ticket`, `Other`. [REF 6882]
- H13 A new ticket for the same asset and category as an open one is a possible duplicate. Staff choose: add the report to the existing ticket, create and link, or create separately with a reason. [REF 6921, 6939-6947] The server warns; it does not decide.
- H14 Creating a visit from an `Accepted` ticket moves the ticket to `In Progress`. [REF 6871] Completing the visit does not resolve the ticket. [PROPOSED; no rule found]
- H15 No reopen action was found in the reference. LQ-3.

### 2.6 SLA
- S1 Two clocks: acceptance (Team 1 window, then Team 2 window) and resolution. Acceptance starts when the request was received. [PLAN §10.2 "SLA starts at receipt"] Resolution starts at acceptance. [REF 6817]
- S2 Exactly one rule applies. Order: customer or contract rule, then category or source override, then priority default. [REF 4204, 6749]
- S3 The applied targets are copied to the ticket at creation. Later rule edits do not change it. [REF 6749, 6778]
- S4 "Recalculate SLA" and a priority change re-apply the current rules, need a reason and are recorded. Neither is possible after resolution. [REF 6811, 6812, 6846, 6847]
- S5 Only a hold pauses a clock; a status change alone never does. [REF 6751] Hold reasons and the clocks they pause are settings. Starting values, all for the resolution clock: `Awaiting Customer`, `Awaiting Site Access`, `Awaiting Third Party`, `Awaiting Parts`, `Customer Requested Hold`; `Scheduled Visit` pauses nothing. [REF 4215]
- S6 A ticket has at most one open hold. [REF 6815]
- S7 Each rule uses a calendar: working hours per weekday plus holidays (Singapore public holidays and company closures). Clocks pause outside working time. [PLAN §8.7] A 24-hour calendar never pauses. The reference has no calendar at all, so its clocks run day and night; the calendar is from the plan.
- S8 Changing a calendar never changes SLA events already recorded. [PLAN §8.7] Effect on tickets still running: LQ-4.
- S9 SLA events (started, paused, resumed, breached, met, escalated, re-applied) are only added, never edited, and kept in MySQL. [PLAN P6-03, §9]
- S10 A breach is a fact and stays after acceptance, resolution or closing. [REF 6882 "SLA events already recorded are kept"]
- S11 **Response times, working hours and night cover are set in Settings and read from there.** [DEC-1] No such value is written in code, in a migration or in this spec. The figures in the prototype [REF 3452] are samples and are not loaded.
- S11a Which rule uses a 24-hour calendar and which uses office hours is chosen per rule in Settings. [DEC-1]
- S11b Night cover is a setting: on or off, the calendar that defines "outside hours", the priorities it applies to, and the team that is notified and receives the ticket. [DEC-1, DEC-2; fields PROPOSED]
- S11c Until an administrator has entered a target, tickets can be created and worked, but that clock does not run, nothing escalates by itself, and the ticket shows "No SLA set". Settings lists every priority without a target. Entering a target later affects new tickets only (S3, S4). [PROPOSED]
- S11d Every change to these settings is audited with old value, new value and person. [PLAN §8.6]

- S12 The reference also has contract SLA policies with acknowledge, assign, on-site and restore targets. [DIGEST §3.18] They depend on contracts (P7). In P6 a visit shows only its due status.

### 2.7 Email intake
All rules: [PLAN §8.10, §10.2] unless marked.
- E1 An administrator sets up a mailbox in Settings: provider, address, credentials, enabled, sender allow and deny lists, size and file-type limits. Credentials are stored encrypted and never shown again. "Test connection" is available.
- E2 A worker reads each mailbox through one `MailboxReader` port, with backoff and a circuit breaker per mailbox. The provider is chosen in Settings. [DEC-6] The choices are the adapters the plan names: Microsoft 365, Google Workspace and IMAP. The order of building them is LQ-10.
- E3 Each email becomes one `intake_message`. The Message-ID makes it unique, so reading it twice creates nothing new.
- E4 A reply joins its ticket through the email headers, or the ticket number in the subject.
- E5 A ticket number in the subject is not proof. The reply is attached only when the sender matches the ticket's contact or an earlier sender on it; otherwise it goes to review. [PROPOSED, security]
- E6 Attachments are scanned for malware before storage. An infected or refused file is not stored; the message shows that a file was removed.
- E7 A known sender (found by the contacts lookup) gives customer and contact. An unknown, unclear or denied-by-rule message goes to the human review queue; it does not become a ticket on its own. [DEC-6; PLAN §10.2 "ambiguous to human review"]
- E8 A resolved or closed ticket that receives a reply goes to the review queue. [PROPOSED; LQ-3]
- E9 Intake calls the helpdesk service interface, never its tables.
- E10 HTML is cleaned and shown as text; remote images and tracking are removed.
- E11 Replying to customers by email from the ticket is not described in the plan at this level. It is not built. [LQ-5]

## 3. States

### 3.1 Visit
Stored values and labels are the reference's: `unscheduled`, `scheduled`, `assigned`, `accepted`, `on_site`, `in_progress`, `awaiting_customer`, `completed`, `cancelled`. [REF 3343] `Travelling`, the tenth, is left out at first, with its tab. [DEC-3]

| From | To | Action | Guard | Evidence |
|---|---|---|---|---|
| new | unscheduled | create without technician | V2 | [REF 6870, 10441] |
| new | assigned | create with technician | T3 | [REF 6870, 10441] |
| unscheduled, scheduled | assigned | assign | T3 | [REF 7347] |
| assigned, accepted | scheduled when a time is set, otherwise unscheduled | remove technician | not started | [REF 7335, 7347] |
| accepted | assigned | give the visit to another technician, who must accept again | not started | [PROPOSED; the reference keeps the status, REF 7347] |
| unscheduled | scheduled, or assigned when a technician is set | reschedule: a start time is set | V7 | [REF 7364] |
| assigned | accepted | technician presses Accept | own visit | [DEC-3] |
| accepted | on_site | technician presses Start Job | the assigned technician | [DEC-3; REF 7373] |
| on_site | in_progress | set by the system at the first result | W1 | [DEC-3] |
| in_progress | awaiting_customer, and back | waiting for the customer | reason | [DEC-3] |
| on_site, in_progress, awaiting_customer | completed | technician presses Stop Job | sign-off, or unsigned with a reason [DEC-4]; assets finished or incomplete (W5) | [REF 7372, 7373] |
| any before start | cancelled | cancel | V9, V10 | [REF 10456] |
| any before start | cancelled | site became inactive | V6 | [CSC DEC-13] |

- `completed` and `cancelled` are final. A mistake is corrected by a follow-up visit. [PROPOSED]
- The reference has no Accept button [REF 7435] and lets a visit start without acceptance [REF 7372]. By DEC-3 the technician accepts first, then starts.
- Visit outcome at completion: `Completed`, `Partially Completed`, or incomplete with a reason. [REF 8385]

### 3.2 Ticket

| Status | Meaning | Evidence |
|---|---|---|
| `queued` | waiting for acceptance; shown as "Team 1 Queue", "Team 2 Queue" or "Supervisor Queue" from the queue field | [REF 3544; stored form PROPOSED] |
| `accepted` | a person took ownership | [REF 6823] |
| `in_progress` | a visit exists or work started | [REF 6871] |
| `awaiting_customer` | waiting for the customer | [REF 3544; no action found] |
| `resolved` | resolution recorded | [REF 6817] |
| `closed` | ended | [REF 6818] |
| `cancelled` | named in code only; no action found | [REF 6761, 6806] LQ-3 |

| From | To | Action |
|---|---|---|
| new | queued | create, in the chosen queue |
| queued | queued, next queue | time ended (H6) or manual escalation (H7) |
| queued | accepted | accept |
| accepted | in_progress | visit created (H14) |
| accepted, in_progress | awaiting_customer | placed on hold with reason `Awaiting Customer` [PROPOSED, joins status and hold] |
| awaiting_customer | previous status | hold released |
| accepted, in_progress, awaiting_customer | resolved | resolve; an open hold is released first [PROPOSED] |
| resolved | closed | close |

### 3.3 Intake message
`received`, `processed` (ticket created or reply attached), `needs_review`, `rejected`, `failed`. [PROPOSED; the plan names the review queue but not the values]

## 4. Fields
Classes: N not personal, B business, P personal, PX personal and encrypted. [CSC section 3] Limits without a reference line are [PROPOSED].

### 4.1 Technician
| Field | Type | Req | Class | Evidence |
|---|---|---|---|---|
| name | text 100 | yes | P | [DIGEST §7] |
| technicianId | text 30, unique when given | no | P | [DIGEST §7] |
| workEmail, workMobile | email; phone | yes | PX | [DIGEST §7] |
| status | T1 | system | N | |
| userId | user account | no | P | T5 |
| dailyCapacity, weeklyCapacity | whole number | no | N | [DIGEST §7] |
| qualifications | name text 100, expiry date | no | P | [REF 3853; DIGEST §7] |

Left out: residence address and emergency contact, which stay in HR [DEC-8]; geofencing settings, because no location is recorded [DEC-7]; day and night zones (zone module).

### 4.2 Visit
| Field | Type | Req | Class | Evidence |
|---|---|---|---|---|
| jobNo | system | system | N | V1 |
| customerId, siteId | id | yes | B | V2 |
| contactId | id | no | B | [DIGEST §7 "PIC"] |
| serviceType, priority | V3, V4 | yes | N | |
| plannedOn | date | yes | N | V2 |
| windowStart, windowEnd | time, end after start | no | N | [REF 7358] |
| technicianId | id | no | P | |
| requiredQualification | text 100 | no | N | [REF 7332] |
| instructions | text 200 | no | B | [REF 10436]; checked for NRIC-shaped values |
| startedAt, completedAt | UTC time | system | N | [REF 7373] |
| outcome, stopReasonCode, notes | list; W9; text 600 | at completion | B | [REF 8385, 8386] |
| cancelReason, cancelRemarks | V10 | on cancel | B | |
| sourceType, sourceId | `ticket` or `staff` | system | N | [PROPOSED] |

### 4.3 Asset result, checklist, fault, usage
- Asset result: visit, asset kind and id, outcome (W6), readiness (W7), customer told (W8), remarks text 200, incomplete code (W9), finished by and at. [REF 10088-10090]
- Checklist result: template version, item key, result, observed value text 100, by, at. [REF 9930, 8403]
- Fault: item, section, status `Open`, `Awaiting quote`, `Awaiting approval`, `Awaiting parts`, `Resolved`, `Escalated`. [REF 9948] Entitlement ("Covered", "Chargeable") needs contracts and waits for P7. [REF 9949]
- Usage: stock item, lot, quantity, asset, component, stock transaction id, reversed by. [REF 8230-8239]
- Photo: file id, asset, `before` or `after` or other. [REF 10085]

### 4.4 Signature
visitId, reportVersion, kind `technician` or `customer`, signerName (text 80, PX), designation (text 80, P), mode, exception reason and remarks (text 200), chop, inspectedOn, signedAt, device, userId, fileId, sha256. [REF 10161-10173; PLAN §8.10]

### 4.5 Ticket
| Field | Type | Req | Class | Evidence |
|---|---|---|---|---|
| ticketNo, status, queue | system | system | N | H1, 3.2 |
| customerId, siteId | id | staff entry: yes; intake: until confirmed, no | B | H2 |
| contactId; contactName, contactRole | id; text | one of them | PX | [DIGEST §7] a caller who is not a contact is kept as text |
| aedId, cabinetId | id | no | N | |
| source, category, priority | lists | yes | N | H3 to H5 |
| subject | text 150 | yes | P | H2 |
| description | text 5000 | yes | PX | H2 |
| ownerUserId, assignedUserId | id | no | P | H8 |
| receivedAt | UTC time | system | N | S1 |
| appliedSla | rule name, targets, calendar id | system | N | S3 |
| resolutionType, rootCause, resolutionNotes | lists; text 1000 | on resolve | PX | H11 |
| closeReason, closeNotes | list; text 500 | on close | PX | H12 |
| linkedTicketId, duplicateReason | id; text 200 | no | B | H13 |

Notes and customer messages: ticket, kind (`note` internal, `message` from customer, `report` duplicate report), text, author, time. [REF 6850, 6945] Attachments up to 50 MB each. [REF 6887]

### 4.6 SLA settings, calendar, teams and night cover
All of these are Settings data entered by an administrator. [DEC-1, DEC-2] Minutes are whole numbers, at least 1 [PROPOSED].
- Rule: name, type (`customer`, `category`, `source`, `priority`), value, optional priority, Team 1 minutes, Team 2 minutes, resolution minutes (each may be empty, S11c), calendar, active. [REF 6714; DIGEST §7]
- Team: `team_1`, `team_2`, `supervisor`, and its members (staff users).
- Night cover: S11b.
- Hold reason: text, pauses acceptance, pauses resolution. Built-in reasons cannot be removed. [REF 6747]
- Calendar: name, 24-hour yes/no, weekday, opening and closing time (Asia/Singapore). Holiday: date, name, public holiday or company closure. [PLAN §8.7]

### 4.7 Mailbox account and intake message
- Mailbox: provider, address, encrypted credentials, enabled, limits, allow and deny lists, last read, last error code. [PLAN §8.10]
- Intake message: channel, external id, conversation id, sender claims (encrypted), received time, raw content reference in S3, status, ticket id, review reason. [PLAN §10.2]

## 5. Data model and queries
Conventions: `BINARY(16)` UUIDv7 ids, `DATETIME(3)` UTC, `DATE`, no ENUM, no foreign keys to other modules. [STD] All names are [PROPOSED]. The lead reserves the migration number range.

### 5.1 Tables, module `service`
| Table | Keys and indexes |
|---|---|
| `technicians` | `uq_tech_code(code_key)`, `uq_tech_user(user_id)`, `ix_tech_status(status, name, id)` |
| `technician_secrets` | PK `technician_id`; encrypted email and mobile, blind index `ix_techs_email(email_bidx)` |
| `technician_qualifications` | `ix_techq_tech(technician_id, expires_on)`, `ix_techq_exp(expires_on, id)` |
| `service_visits` | `uq_visit_no(job_no)`, `ix_visit_status_due(status, planned_on, id)`, `ix_visit_tech(technician_id, planned_on, id)`, `ix_visit_site(site_id, planned_on, id)`, `ix_visit_customer(customer_id, planned_on, id)`, `ix_visit_source(source_type, source_id)` |
| `service_visit_assets` | `uq_va(visit_id, asset_kind, asset_id)`, `ix_va_asset(asset_kind, asset_id, visit_id)`; result columns of 4.3 |
| `service_visit_events` | append-only status and assignment history: `ix_ve_visit(visit_id, id)`, `ix_ve_tech(technician_id, occurred_at, id)` |
| `checklist_templates`, `checklist_template_versions` | `uq_tpl(code)`, `uq_tplv(template_id, version)`; approver, approval date and document (W4); published versions are never updated |
| `service_checklist_results` | `uq_chk(visit_asset_id, item_key)` |
| `service_faults` | `ix_fault_visit(visit_id)`, `ix_fault_open(status, created_at, id)` |
| `service_part_usages` | `ix_use_visit(visit_id)`, `uq_use_source(source_key)` |
| `service_report_versions` | `uq_rep(visit_id, version)` |
| `service_signatures` | `uq_sig(visit_id, report_version, kind)`; insert only |

### 5.2 Tables, module `helpdesk`
| Table | Keys and indexes |
|---|---|
| `tickets` | `uq_tkt_no(ticket_no)`, `ix_tkt_status(status, received_at, id)`, `ix_tkt_queue(status, queue, received_at, id)`, `ix_tkt_owner(owner_user_id, status, id)`, `ix_tkt_customer(customer_id, received_at, id)`, `ix_tkt_aed(aed_id, category, status)` |
| `ticket_secrets` | PK `ticket_id`; encrypted contact name, description, resolution and close notes |
| `ticket_entries` | notes and messages, text encrypted: `ix_te(ticket_id, id)` |
| `ticket_assignments` | append-only: `ix_ta(ticket_id, id)` |
| `ticket_visits` | `uq_tv(ticket_id, visit_id)`, `ix_tv_visit(visit_id)` |
| `ticket_holds` | `uq_hold_open(open_ticket)` generated column, `ix_hold(ticket_id, id)` |
| `helpdesk_team_members` | `uq_team(team, user_id)` |
| `sla_rules`, `sla_hold_reasons`, `sla_calendars`, `sla_calendar_hours`, `sla_holidays`, `sla_night_cover` | small Settings tables, no seeded targets, hours or members [DEC-1]; `uq_rule(type, value, priority)`, `uq_hol(calendar_id, holiday_on)`; others by id |
| `sla_timers` | one row per running clock: `uq_timer(ticket_id, clock)`, `ix_timer_due(state, due_at, id)` |
| `sla_events` | append-only, monthly partitions, PK `(id, occurred_at)`, `ix_slae_ticket(ticket_id, occurred_at)` [PLAN §9] |
| `intake_messages` | `uq_intake(channel, account_id, external_id)`, `ix_intake_status(status, received_at, id)`, `ix_intake_conv(conversation_id)` |
| `mailbox_accounts` | `uq_mbx(address_bidx)` |

### 5.3 Queries
`EXPLAIN` output is attached in P6-02 and P6-04. None has been run yet. All lists are keyset, at most 100 rows. "Overdue" and "due" use the Singapore date.

| # | Query | Expected index |
|---|---|---|
| Q1 | Visits by status, oldest planned date first | `ix_visit_status_due` |
| Q2 | Overdue, due today, due in 7 days (open statuses) | `ix_visit_status_due`, one range per status |
| Q3 | My visits (technician) | `ix_visit_tech` |
| Q4 | A technician's jobs for a day and week (V11) | `ix_visit_tech` |
| Q5 | Visits of a site, a customer, an asset, a ticket | `ix_visit_site`, `ix_visit_customer`, `ix_va_asset`, `ix_visit_source` |
| Q6 | Visit page: assets, results, faults, usage, history | the per-visit indexes |
| Q7 | Active technicians by name; qualifications about to end | `ix_tech_status`, `ix_techq_exp` |
| Q8 | Tickets by status; by queue; mine | `ix_tkt_status`, `ix_tkt_queue`, `ix_tkt_owner` |
| Q9 | Tickets of a customer, newest first | `ix_tkt_customer` backward |
| Q10 | Possible duplicates: same AED, category, open | `ix_tkt_aed` |
| Q11 | Due timers: `state='running' AND due_at <= ?` with `LIMIT` and `SKIP LOCKED` | `ix_timer_due` |
| Q12 | SLA history of a ticket | `ix_slae_ticket`; `occurred_at >= received_at` prunes partitions |
| Q13 | Review queue | `ix_intake_status` |
| Q14 | Message already read; reply to a conversation | `uq_intake`, `ix_intake_conv` |
| Q15 | KPI counts | covering ranges on `ix_visit_status_due`, `ix_tkt_queue`; cached for 30 s [PROPOSED] |

Search index: job number, ticket number, ticket subject, site id, customer id, status. Message bodies, descriptions and contact data are never indexed. [PLAN §10.7]

## 6. API endpoints
[PROPOSED contract] Conventions as the approved customers spec: problem+json with dotted lowercase codes, `ETag` and `If-Match`, `Idempotency-Key` on every POST that changes data. Staff audience only.

| Endpoint | Permission | Notes and main errors |
|---|---|---|
| `GET /v1/technicians`, `/{id}` | `technician.read` | contact details only with `technician.read_contact` |
| `POST /v1/technicians`, `PATCH /{id}`, `POST /{id}/activate`, `/deactivate` | `technician.manage` | 409 `technician.duplicate` |
| `GET /v1/service-visits`, `/summary`, `/{id}`, `/{id}/history` | `service_visit.read` | row scope applies |
| `POST /v1/service-visits`, `PATCH /{id}` | `service_visit.create`, `.update` | 422 `site.not_active`; PATCH cannot change status or technician |
| `POST /v1/service-visits/{id}/assign`, `/reschedule`, `/cancel` | `service_visit.assign`, `.update`, `.cancel` | 409 `service_visit.invalid_transition`, `service_visit.already_started` |
| `POST /v1/service-visits/{id}/accept`, `/start`, `/hold`, `/resume` | `service_visit.work` | the assigned technician; start needs `accepted` [DEC-3]; hold needs a reason |
| `PUT /v1/service-visits/{id}/assets/{visitAssetId}/checklist` | `service_visit.work` | 409 `service_visit.not_in_progress` |
| `POST .../assets/{visitAssetId}/finish`, `/incomplete`, `/faults` | `service_visit.work` | 422 `service_visit.results_missing`, `service_visit.not_ready` (W7) |
| `POST /v1/service-visits/{id}/part-usages`, `/part-usages/{usageId}/reverse` | `service_visit.work` | 409 `stock.insufficient`; reverse needs a reason |
| `POST /v1/service-visits/{id}/signatures` | `service_visit.work` | image up to 1 MB, PNG only |
| `POST /v1/service-visits/{id}/complete` | `service_visit.complete` | W5, G1, G2 checked |
| `GET /v1/service-visits/{id}/report` | `service_visit.read` | PDF from the report version |
| `POST`, `GET /v1/service-visits/{id}/files` | `service_visit.work`, `.read` | short-lived signed link |
| `GET`, `POST /v1/checklist-templates`, `POST /{id}/publish` | `service_visit.read`, `settings.manage` | publish: 422 `checklist.approval_missing` (W4) |
| `GET /v1/tickets`, `/summary`, `/{id}`, `/{id}/activity` | `ticket.read` | |
| `POST /v1/tickets`, `POST /v1/tickets/duplicate-check`, `PATCH /{id}` | `ticket.create`, `.create`, `.update` | 409 `ticket.possible_duplicate` until the choice of H13 is sent |
| `POST /v1/tickets/{id}/accept`, `/escalate` | `ticket.accept` | 409 `ticket.already_accepted` |
| `POST /v1/tickets/{id}/assign` | `ticket.assign` | |
| `POST /v1/tickets/{id}/hold`, `/resume`, `/priority`, `/entries`, `/link-asset` | `ticket.update` | 409 `ticket.already_on_hold` |
| `POST /v1/tickets/{id}/recalculate-sla` | `ticket.recalculate_sla` | reason |
| `POST /v1/tickets/{id}/visits` | `ticket.update` and `service_visit.create` | creates or links a visit |
| `POST /v1/tickets/{id}/resolve`, `/close` | `ticket.update`, `ticket.close` | 409 `ticket.invalid_transition` |
| `GET /v1/intake-messages`, `POST /{id}/create-ticket`, `/attach`, `/reject` | `intake.review` | the review queue |
| `GET`, `POST`, `PATCH /v1/sla-rules`, `/sla-hold-reasons`, `/sla-calendars` | `ticket.read`, `sla.manage` | holidays inside the calendar |
| `GET`, `PUT /v1/helpdesk-teams/{team}/members`, `/v1/sla-night-cover` | `ticket.read`, `sla.manage` | [DEC-1, DEC-2] |
| `GET`, `PUT /v1/service-retention-settings` | `settings.manage` (step-up) | periods of section 9; shortening one shows how many records become due [PROPOSED] |
| `GET`, `POST`, `PATCH /v1/mailboxes`, `POST /{id}/test`, `/enable`, `/disable` | `mailbox.manage` (step-up) | credentials are write-only |

A missing step-up is 401 `auth.step_up_required`. A record out of scope is 404.

## 7. Permissions and row scoping
`service_visit.read`, `.create`, `.update`, `.assign`, `.complete` and `ticket.read`, `.create`, `.update`, `.assign`, `.close` are in the identity catalogue. [IDN §6.2] The others are [PROPOSED] additions. The matrix is [PROPOSED]; the manager column follows IDN DEC-30 (reads and approvals only).

| Permission | administrator | office_staff | technician | auditor | manager | customer |
|---|---|---|---|---|---|---|
| `service_visit.read` | yes | yes | assigned | yes | yes | no |
| `service_visit.create`, `.update`, `.assign`, `.cancel` | yes | yes | no | no | no | no |
| `service_visit.work`, `.complete` | yes | no | assigned | no | no | no |
| `technician.read` | yes | yes | own | yes | yes | no |
| `technician.read_contact` | yes | yes | own | no | yes | no |
| `technician.manage` | yes | no | no | no | no | no |
| `ticket.read` | yes | yes | no [DEC-9] | yes | yes | no |
| `ticket.create`, `.update`, `.accept`, `.assign`, `.close` | yes | yes | no [DEC-9] | no | no | no |
| `ticket.recalculate_sla`, `sla.manage`, `mailbox.manage` | yes | no | no | no | no | no |
| `intake.review` | yes | yes | no | no | no | no |

- Technician scope `assigned` means: visits where the technician record of the logged-in user is the current technician. Completed visits stay readable for 90 days. [PROPOSED; LQ-6] From such a visit the technician reads the site's address and access notes and the assets in scope, through the visit endpoint. This answers CSC DEC-23 and AED DEC-10 for P6 without opening the customer list.
- After a reassignment the earlier technician loses access at once.
- Technicians hold no `stock.*` permission [INV section 7]. Recording a part on their own visit is allowed by `service_visit.work`; the service module then calls inventory.
- Team membership (H6), set in Settings [DEC-2], decides who may accept from which queue. [PROPOSED]
- Technicians work on visits only. On a visit made from a ticket they see the ticket's subject and the instructions, nothing else of the ticket. [DEC-9] Because technicians have no ticket access, they are not offered as ticket assignees or team members; the reference offers them [REF 6829].
- The customer role has no access: no portal exists. [CSC DEC-16]

## 8. Events
Outbox, same transaction as the change. Ids and codes only. [PLAN §3] Names [PROPOSED]; lane A owns the schemas.

| Produced | When | Consumer |
|---|---|---|
| `service_visit.created.v1`, `.assigned.v1`, `.rescheduled.v1`, `.cancelled.v1` | the change | notification, search |
| `service_visit.started.v1`, `.completed.v1` | Start, Stop | helpdesk (ticket activity), assets (last service date), P7 |
| `ticket.created.v1`, `.accepted.v1`, `.assigned.v1`, `.escalated.v1`, `.resolved.v1`, `.closed.v1` | the change | notification, search |
| `sla.breached.v1` | a clock passes its deadline | notification, reports |
| `intake.message_received.v1` on topic `htm-medico.<env>.intake.message_received` | email stored | intake worker [PLAN §10.2] |

| Consumed | Effect |
|---|---|
| `site.status_changed.v1` | V6 [CSC DEC-13] |
| `contact.anonymised.v1` | contact name on tickets and signer name are removed; section 9 |
| `aed.replaced.v1`, `aed.retired.v1` | open visits show a warning on that asset; nothing is changed by itself [PROPOSED] |

Dependencies: helpdesk calls service, service calls assets, inventory and customers. Nothing calls back; the way back is an event. [PLAN §5] The AED list's "Last service" is a copy the assets module stores from `service_visit.completed.v1`. "Next PM" needs a schedule and waits for P7.

### 8.1 Notifications
Sent through `notification.send` with ids only; the address is found at sending time. [STD p3-notification] The reference shows only that the Supervisor is notified on escalation [REF 3473]. The rest is [PROPOSED]:

| Trigger | To |
|---|---|
| Visit assigned, moved or cancelled | the technician (previous one too) |
| Ticket reaches Supervisor queue; SLA breached | supervisors |
| Ticket arrives outside hours and night cover applies (S11b) | the team set in night cover [DEC-2] |
| Ticket assigned to a person | that person |
| Mailbox stops working | administrators |

Messages to customers (acknowledgement, appointment reminder) are planned in the reference [DIGEST §3.13 "Appointment & Comms"] but no text or trigger is approved. Not built: LQ-5.

## 9. PDPA
Rows D06 to D10 of `pdpa-data-inventory.md` apply. Their open cells for lawful basis are for the DPO.

| Data | Protection |
|---|---|
| Technician email and mobile | encrypted, separate table, own permission |
| Technician home address and emergency contact | not collected; they stay in HR [DEC-8] |
| Technician location | not collected in the first release. If wanted later: only at the button press, warn but do not block, and after a written notice to employees [DEC-7] |
| Signature images and signer names | private S3 with KMS; name encrypted; short-lived link; never in lists, search or events |
| Photos | image GPS data removed on upload; staff told to avoid people |
| Ticket text, email content, attachments | encrypted; never in logs, events, search or AI prompts |
| Email sender | encrypted with blind index |
| Free text | NRIC/FIN-shaped values are refused in staff entry [CSC X2]. In incoming email they cannot be refused; they are masked on screen [PROPOSED] |

- Retention periods are settings. The owner's starting point: [DEC-8]

| Data | Starting period | Counted from [PROPOSED] |
|---|---|---|
| Service records and signatures | 7 years | completion of the visit |
| Ticket text and emails | 2 years | closing of the ticket |
| Rejected emails | 30 days | rejection |
| Visit photos | as service records [PROPOSED; not named in the owner's answer] | completion of the visit |
| Technician personal fields | none set: LQ-11 | |

- Nothing is deleted until the owner enables each policy by name; until then policies only report what is due. [DEC-8; STD p3-retention] A changed period applies from the next run.
- SLA events have no personal data and are kept (S9).
- Files in S3 are deleted by a consumer of an outbox event, not inside the retention transaction. [STD p3-retention]
- Erasure of a contact: name and message text are anonymised; ticket number, times and SLA events stay. For a signature, deleting the image breaks the proof of the report. That conflict is still open for the DPO: LQ-12.
- Reading a signature, ticket attachment or technician contact is audited. [PROPOSED]

## 10. Concurrency and performance

| Risk | Protection |
|---|---|
| Two people change one visit's status | `UPDATE service_visits SET status=?, version=version+1 WHERE id=? AND status=? AND version=?`; zero rows is 409 with the current status. One wins. [PLAN P6-08] |
| Start Job races with Cancel or Reassign | the same guarded row; start also checks `technician_id` |
| Two people accept one ticket | update only where status is `queued`; the loser gets 409 `ticket.already_accepted` |
| Acceptance races with the escalation timer | both lock the ticket row, then the timer row. Lateness is decided by comparing times, not by who ran first |
| Timer fires twice or late | the event carries the timer's version; an older version does nothing. A late run records the true deadline as the breach time |
| Worker is down at the deadline | the next run picks up all due timers (Q11); a missed-tick alarm exists [PLAN line 907] |
| Hold and resolve at the same time | `uq_hold_open` plus the ticket row lock |
| Rule edited while a ticket is created | the ticket stores the targets it read (S3) |
| Site becomes inactive while a visit is created | the customers interface checks the site under a shared lock in the same transaction [CSC section 9] |
| Same email read by two workers | one lease per mailbox plus `uq_intake` |
| Two replies create two tickets | lock on the conversation id before creating |
| Parts usage retried | `Idempotency-Key`, and `sourceKey` in the stock ledger [INV] |
| Usage fails in one module | one database transaction for stock, visit and AED, so all or nothing [REF 8230-8239] |
| Signature added while results change | the signature names the report version; a newer version is refused with 409 |

- Lock order: number row, site, ticket, timer, visit, AEDs by id, stock balances by id, history rows, audit last.
- SLA time is computed by one pure function (start, minutes, calendar) used by both the API and the worker. Times are stored in UTC and computed in Asia/Singapore. [PLAN line 689]
- Timers: the scheduler emits a due-check event, and the worker claims due rows. Because a target may be as short as 1 minute (4.6), the check runs every 15 seconds. [PROPOSED; LQ-7]
- Targets p95: lists 200 ms, detail 150 ms, writes 250 ms; a breach is recorded within 30 seconds of the deadline with 5,000 running timers. [PROPOSED; PLAN R1-01 needs lists under 300 ms]

## 11. Screens
The reference is the source of truth. [CLAUDE.md] Every screen has loading, empty, error and forbidden states, and is compared with the reference by screenshot. Technician screens must also work on a phone. [PLAN §8.10]

| Screen | Reference | Content |
|---|---|---|
| Service Visits list | `viewVisitList`, REF 1351, 3407; DIGEST §3.12 | KPIs, status tabs, columns and row menu in the reference order. All Planned Visits and Corrective Work Orders wait for P7 |
| Visit page | `viewVisitProfile`, REF 3413-3445; DIGEST §3.13 | P6 tabs: Overview, Technician Work, Assets / Scope, Checklist, Service Report, Parts & Materials, Photos & Attachments, Timeline. Appointment & Comms, SLA & Process and Commercial wait |
| Create service visit | REF 10427-10436 | customer, site, AED, cabinet, service type, priority, planned date, technician, instructions |
| Assign or reassign | REF 7323-7337 | visit summary, technician list with qualification and job counts; zone columns wait |
| Reschedule | REF 7357 | visit date, start time, end time |
| Cancel visit | REF 10455-10460 | reason, remarks |
| Finish asset, Cannot complete | REF 10083-10093 | W5 to W9 |
| Sign-off | REF 10160-10173 | G1 to G5 |
| Technicians list, profile, form | `viewTechList`, `viewTechProfile`, REF 1485, 1493, 7197, 7216, 7249; DIGEST §3.8 | without zones and geofencing |
| Helpdesk Tickets list | `viewHelpdeskList`, REF 1363, 3543-3551; DIGEST §3.14 | KPIs, tabs, filters, quick filters, columns. "AI-created" and "System alerts" filters wait for P8.5 and P9 |
| Ticket page | `viewHelpdeskProfile`, REF 1372, 3592; DIGEST §3.14 | all eight tabs |
| New ticket | REF 6901-6947 | fields of H2, attachments, duplicate choice |
| Hold, Priority, Recalculate, Escalate, Assign, Resolve, Close | REF 6830-6882 | one dialog each |
| SLA settings | REF 6744-6751; DIGEST §3.18 | priority defaults, overrides, hold reasons; plus Support teams and Night cover, which DEC-1 and DEC-2 put in Settings and the reference does not have |

Screen additions, all five approved by the owner on 23/12/2026: [DEC-11]

| Id | Addition | Why |
|---|---|---|
| SI-1 | New "Working hours and holidays" card in SLA settings | the plan needs calendars; the reference has no screen for them |
| SI-2 | New "Email review" tab in Helpdesk | the plan needs a review queue; the reference has none |
| SI-3 | New "Mailbox" card in Settings | the plan needs mailbox settings |
| SI-4 | A simple phone view "My jobs" for technicians | the reference shows field work only in the desktop layout [DIGEST §8 item 10] |
| SI-5 | A paused clock shows "Outside working hours" | otherwise staff think the clock is broken |

## 12. Tests and acceptance

Acceptance, seen in a running system:
1. Two people change the same visit at the same moment: one succeeds, the other sees the new status. [PLAN P6-08]
2. A breach event is recorded on time with thousands of timers running. [PLAN exit gate]
3. With test settings of a 15-minute target and hours Monday to Friday 09:00 to 18:00 (test values, not decided ones), a ticket opened on Friday 17:55 is due on Monday 09:10, and a public holiday on that Monday moves it to Tuesday 09:10. [PLAN "Singapore holidays respected"]
4. A visit is done on a phone: start, checklist, parts, signature, complete. Stock and AED record match.
5. An AED with an open pads fault cannot be recorded as ready.
6. An email becomes one ticket; the same email read again creates nothing; an unknown sender goes to review.
7. An unsigned report is clearly marked.
8. An administrator changes a target, the working hours, a team, night cover and the mailbox provider in Settings, and new tickets follow them without a new release. [DEC-1, DEC-2, DEC-6]
9. On an empty system no target, hours or team member exists, and a ticket shows "No SLA set". (S11, S11c)
10. A checklist version without a recorded technical approval cannot be published or used. [DEC-5]

Tests:
- Unit: every allowed and refused transition in 3.1 and 3.2; SLA time across lunch gaps, midnight, weekends, holidays, holds and 24-hour calendars; rule order S2; duplicate match.
- Integration on real MySQL: parts usage rolls back completely when stock is short; `EXPLAIN` for Q1 to Q15; append-only tables refuse UPDATE and DELETE; site inactive cancels open visits.
- Concurrency, 50 parallel calls, exactly one success: start against cancel, accept ticket, open hold, same email, same timer event.
- Email: broken headers, forged ticket number, oversized file, infected file, mail loop (auto-replies are not turned into tickets [PROPOSED]).
- Playwright: ticket to visit to signature to close; screenshots; accessibility.

Negative authorisation tests, all required:

| Caller | Tries | Expected |
|---|---|---|
| no session | any endpoint | 401 |
| customer user | any endpoint | 403 |
| technician | another technician's visit: read, start, checklist, signature, photo | 404 |
| technician, just reassigned away | complete the visit | 404 |
| technician | create, assign, reschedule or cancel a visit | 403 |
| technician | technician list, another technician's phone number | 403 |
| technician | tickets | 403 [DEC-9] |
| office_staff | record checklist results or sign | 403 |
| office_staff | change technician records, SLA rules, calendars, teams, night cover, retention periods; any mailbox setting | 403 |
| auditor, manager | any change; auditor also technician contact details | 403 |
| staff outside the team | accept from that queue | 403 |
| administrator without recent step-up | mailbox settings | 401 `auth.step_up_required` |
| any | read mailbox credentials through any response | field is never present |
| any staff | PATCH with status, technician, queue or SLA fields | 400, unchanged |
| any | logs, events and search scanned for ticket text, sender, signer and phone | none found |

## 13. Decisions and remaining points

### 13.1 Decisions
All decided by the project owner on 23/12/2026. DEC-1 to DEC-10 answer the former questions OQ-1 to OQ-10. DEC-1, DEC-2 and DEC-6 carry the owner's change to the recommendation: the values are Settings, not decisions of this spec.

| Id | Decision |
|---|---|
| DEC-1 | Response times, working hours and night cover are configured in Settings and used from there. No value is fixed in code or treated as decided |
| DEC-2 | Support teams (Team 1, Team 2, Supervisor) are set in Settings by the administrator; at least two people per team is advised. Night cover can notify the supervisors directly |
| DEC-3 | Technicians press Accept, Start and Stop. The system sets In Progress at the first result. Awaiting Customer needs a reason. Travelling is left out at first |
| DEC-4 | A visit can be completed without the customer's signature, with a reason; the report is marked unsigned and office staff follow up. A company chop only when the customer asks |
| DEC-5 | **Safety.** No checklist is used before written approval by a technical person, per equipment type. Every item needs a result before an asset is finished |
| DEC-6 | The mailbox provider is set in Settings. Emails from unknown senders wait in a review list |
| DEC-7 | **Privacy.** No technician location is recorded in the first release |
| DEC-8 | **Privacy.** Starting periods, configurable: service records and signatures 7 years; ticket text and emails 2 years after closing; rejected emails 30 days. Nothing is deleted until the periods are confirmed. Home address and emergency contact stay in HR |
| DEC-9 | Technicians work on visits only, not on tickets. They see the ticket's subject and instructions on the visit |
| DEC-10 | Parts are deducted from the main stockroom when used on the visit. Van stock comes later if HTM uses it |
| DEC-11 | The five screen additions SI-1 to SI-5 in section 11 |

### 13.2 Points for the lead (not put to the owner, who may override)
| Id | Question | Recommended default |
|---|---|---|
| LQ-1 | Should a missing or expired qualification block assignment? | No, warn only, as in the reference |
| LQ-2 | The plan and the reference list different ticket sources | Use the plan's six values; a phone call entered by staff is `staff` |
| LQ-3 | Reopen or cancel a ticket? | No reopen: a new linked ticket. Cancel only for tickets created in error, administrator, with a reason |
| LQ-4 | A holiday is added while tickets are running | Deadlines not yet reached are recalculated and recorded; past events stay |
| LQ-5 | Email replies and reminders to customers | Not in P6; needs approved texts |
| LQ-6 | How long can a technician read finished visits? | 90 days |
| LQ-7 | The plan says timers are "scheduled jobs, not polling" (line 566) | A due-check every 15 seconds on one index fits the existing scheduler; the lead confirms this reading |
| LQ-8 | Does a visit result change the AED's operational status? | No; staff see a suggestion. Automatic change needs a rule |
| LQ-9 | Where do SLA calendars live if visits need them later? | In `helpdesk` now; moved only when a second module needs them |
| LQ-10 | In which order are the mailbox adapters built? | The one HTM uses today first; the lead asks HTM for that fact before P6-06 starts |
| LQ-11 | How long are the personal fields of an inactive technician kept? No period was given | The policy stays report-only until the DPO gives one |
| LQ-12 | A person asks for erasure, but their signature proves a report | The DPO decides; until then the signature is kept for its period and the request is recorded |

## 14. Rollout
- Order: technicians and visits (P6-02), SLA engine and calendars (P6-03), tickets (P6-04), intake and email (P6-05, P6-06), signature (P6-07), race tests (P6-08).
- Needs first: AED register (P4b) and, for parts used, inventory (P5).
- Sequence type for `AED-TKT` is added; `JOB` exists. New permissions go into the identity catalogue with the contract change (lane A).
- Holidays: an administrator enters the public holidays each year; the system warns when next year is empty. [PROPOSED]
- Before go-live an administrator enters: response times, working hours, holidays, teams, night cover and the mailbox. A technical person approves each checklist in writing. [DEC-1, DEC-2, DEC-5, DEC-6]
- PDPA rows D06 to D10 are updated with DEC-7 and DEC-8 in the implementing PR.
- Not verified while writing: the reference was read as source, partly shortened by the reading tool, and not run in a browser. No SQL was executed.

## 15. Approval
Approved by: project owner, 23/12/2026, with the recommendations and the five screen additions, and one change: response times, working hours, night cover, support teams and the mailbox provider are set in Settings. The owner answered the lead directly; the architect recorded the approval on the lead's instruction.
Not part of what was asked, and so not decided by the owner: the points in 13.2 and every value still marked [PROPOSED].
Status: Approved.
