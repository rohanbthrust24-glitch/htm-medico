# Spec: pdpa-data-inventory
Status: Draft (only the owner sets Approved) · Approved by/date:

Cross-cutting spec. It is the personal data map required by `docs/standards/security-pdpa.md` and MASTER-PLAN §8.6. It is a technical inventory, not legal advice. Sources: MASTER-PLAN §8.6, §8.7, §9.1, §10.2 to §10.6, `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md`. Anything not stated in those sources is marked **OPEN** and appears in section 13. Each module spec must update its rows here before its code starts.

## 1. Purpose and scope (in / out)
In: one row per personal data class per module with purpose, lawful basis or consent, storage and encryption, access, retention, erasure method and processors; the rules every module inherits.
Out: the processor agreement (`docs/legal/processor-agreement-DRAFT.md`), the customer notice (`docs/legal/ai-consent-notice-DRAFT.md`), the breach runbook (`docs/runbooks/breach-response.md`). Module field lists live in each module spec.

## 2. Business rules (inherited by every module)
Cited from the plan; nothing new is introduced.
1. Personal data lives in separable encrypted columns or tables (§0 P4a-02, §8.6). Phone, email, address, NRIC/FIN, TOTP secrets and partner/notification credentials use envelope field encryption (AES-256-GCM, KMS-wrapped data keys). Exact-match lookup uses an HMAC blind index with a key separate from the encryption key. No partial search on those fields (§8.6).
2. Passwords are hashed with Argon2id, never encrypted. Recovery codes are hashed. Refresh, reset and invite tokens are stored hashed, single-use, short-lived (§8.6).
3. Every read of a sensitive field, every export and every erasure is audited (append-only; who, what, when, why) (§8.6).
4. Logs, traces, metrics, URLs, cache keys, search index and span attributes carry ids only, never personal data (§8.6, §10.7).
5. Erasure on request anonymises the person irreversibly; invoices and ledgers keep amounts and references (§8.5 decision, line 396 to 397).
6. Backups can hold erased data. Backup retention is fixed and short; erasures are re-applied after any restore (§8.6).
7. Lower environments use synthetic data only; production data is never copied to Dev/UAT, test fixtures or AI review prompts (§8.6).
8. NRIC/FIN gate (§8.6, §8.7): legal basis and necessity per use recorded by the DPO in the module spec, DPIA, separate table, own KMS key, own permission, masked display with audited reveal, never in logs, URLs, default exports, emails, partner payloads, search or AI prompts, no NRIC card-copy uploads unless the spec proves need, retention and erasure path defined. Until the gate passes, no NRIC/FIN field is built.
9. Text sent to an external model (Anthropic, OpenAI embeddings at query time) is NRIC/FIN and card-number redacted first (§10.4 row 7, §10.5).
10. Consent and purpose are recorded per contact: what, when, notice version (§8.6).
11. Access and correction: tooling exports all data held on a person and corrects it within the PDPA response window; audited (§8.6).

## 3. Entities, fields, statuses and transitions
Not applicable (inventory). Retention and erasure states are defined per module spec.

## 4. Data model
Inventory spec; no tables. Tables introduced elsewhere must reference the row ids below. Required shared tables (owned by `platform-ops`, to be defined in their spec): `consent_record` (contact, purpose, channel, notice version, timestamp), `erasure_request`, `audit_log`, `retention_job_run`. Their design is not decided here.

## 5. API endpoints
Not applicable here. Required capabilities for other specs: person data export, correction, erasure request (permissioned, audited). Paths and permissions are defined in the module specs (OPEN: owning module for the subject-access tool).

## 6. Events
Not applicable. Events carry ids only; no personal data in payloads (§8.6 principle, §10 partner payload rules to be confirmed per event schema).

## 7. Permissions and row scoping
"Who can see" column below is the planned intent from the plan. Concrete permission keys are defined in each module spec. Default is deny; a sensitive field needs its own permission.

## 8. PDPA: personal data inventory

Legend: **Enc** = envelope field encryption + blind index where lookup needed. **Basis** = lawful basis or consent. The plan does not name a lawful basis for any row except where noted, so every Basis cell is OPEN for the DPO to decide (PDPA consent, deemed consent by contract or notification, or legitimate interests). Retention values are OPEN unless the plan states one.

### 8.1 Master table

| ID | Module | Data (fields) | Purpose | Basis / consent | Storage and encryption | Who can see | Retention | Erasure method | Processors |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D01 | Customers (P4a) | Customer contact: name, phone, email, designation, department, role; site contact, PIC and site representative; customer and site phone, mobile and email; free-text site access and delivery notes. Company and site names and business addresses are business data, not personal (all customers are companies, DEC-18) | Contract delivery, service scheduling, billing, notifications | OPEN (DPO to record; spec customers-sites-contacts approved by the owner 22/12/2026) | Separable `contact_pii` table in MySQL; names, phone, email, designation, department Enc (AES-256-GCM, blind index for exact phone and email lookup only); masked previews stored; names not searchable and not in Meilisearch (DEC-26); EBS and backups KMS encrypted | Role-limited (administrator, office_staff, manager, auditor read masked; reveal by administrator and office_staff only, step-up, reason, audited, 30 per hour); no customer-role access (DEC-16); no export of personal columns | Contact: anonymised 12 months after deactivation (DEC-28, owner decision). Customer and site company records kept indefinitely as business ledger (DEC-29, proposed, DPO to confirm) | Anonymise contact irreversibly; invoices and ledgers keep amounts and references | AWS (host), Cloudflare (edge), email/SMS providers configured by the client (see D14) |
| D02 | Customers | Customer organisation data (legal name, SAP company id, billing organisations, purchaser) | Contracting and billing | Mostly non-personal (organisation); sole-proprietor case OPEN | MySQL; no field encryption stated | Customer-scoped staff roles | OPEN | Not applicable unless an individual; then as D01 | AWS |
| D03 | Customers | Consent and notice record per contact (purpose, timestamp, notice version, channel) | Prove consent and honour withdrawal | Legal obligation to evidence (OPEN) | MySQL append-only | DPO, admin | OPEN (should outlive the data it justifies; DPO decides) | Not erased while needed as evidence; OPEN | AWS |
| D04 | Customers | NRIC/FIN of customer or contact | Identity verification for contracts and leases; billing and credit control; regulator or partner requirement (§8.7) | OPEN: DPO decision per use, not yet made; gate in §8.6 applies | Separate table, own KMS key, Enc plus blind index (exact match); masked display (for example `S****123A`) | Own permission; audited reveal only | OPEN | Anonymise; path required by gate (h) | AWS only; never sent to any other processor, partner or AI |
| D05 | Users (P2) | Staff login identifier, email, display name, role, MFA TOTP secret, recovery codes, session and refresh tokens, login IP/device and user agent (kept 12 months for security investigation, then anonymised; [DECIDED by owner 22/12/2026]), lockout counters | Authentication, authorisation, audit attribution | Employment/contract necessity (OPEN) | Email and login Enc + blind index; password Argon2id; TOTP secret Enc; recovery codes and tokens hashed | The user; admins with user-admin permission (audited) | Session and login-audit IP and user agent: 12 months, then the IP and user-agent fields are anonymised and the audit entry stays [DECIDED by owner 22/12/2026; the purpose, security investigation, must be stated in the privacy notice]. Other user data: OPEN; audit actor ids must survive (append-only) | Deactivate then anonymise display fields [PROPOSED: anonymise 12 months after deactivation unless a legal hold, owner confirms]; audit keeps the actor id | AWS; breached-password range service (only a 5-character SHA-1 prefix, no identifier; see D25 and 8.2) |
| D06 | Technicians (P6) | Technician name, contact phone/email, employee reference, assignment history, availability, skills (OPEN list) | Dispatch, visits, SLA | Employment (OPEN) | MySQL; contact fields Enc; work history append-only | Dispatchers, supervisors; technician sees own assigned work (§ row scoping) | OPEN | Anonymise personal fields; assignment history keeps technician id | AWS |
| D07 | Technicians / visits | Technician location during visits (GPS on inspections, travelling status), device and user on signature capture | Proof of visit, inspection evidence (existing system captures GPS and signature on inspections) | OPEN; employee monitoring notice OPEN | MySQL; inspection GPS Enc OPEN | Supervisors, service managers (OPEN) | OPEN | OPEN | AWS |
| D08 | Service reports | Customer signature image, signer name, timestamp, device, user; site photos; inspection photos | Evidence of service and acceptance (§8.10) | OPEN | Image in S3 (SSE-KMS) hashed and tied to the document version; metadata in MySQL | Staff with service report permission | OPEN | Anonymise signer name; image deletion vs. document integrity conflict is OPEN | AWS |
| D09 | Helpdesk (P6) | Ticket content: subject, description, notes, attachments, reporter name and contact, links to AED and site; `source`, `created_by_ai` | Handle faults and service requests | OPEN | MySQL; free text may contain personal data so treated as personal; attachments S3 encrypted and malware scanned; free text and attachments Enc OPEN | Helpdesk roles, row-scoped by ownership/queue | OPEN | Anonymise reporter fields; free-text scrub procedure OPEN | AWS; Anthropic when an AI agent handles it (redacted) |
| D10 | Intake: email | Support email: sender address, subject, body, attachments | Create or update tickets from email (§8.10) | OPEN | Content encrypted in S3; sender Enc; malware scan before storage | Helpdesk roles | OPEN | Anonymise per retention job | AWS; mailbox/email provider configured in Settings (OPEN which) |
| D11 | AI web chat | Chat transcripts, visitor-supplied name/phone/email, one-time-code verification state, consent version shown, session id, IP (Turnstile and abuse limits; keeping IP is OPEN) | Answer questions, create tickets, change allowed details, book visits (§10.3, §10.4) | Notice and consent shown before first message (§10.3) | Transcript content encrypted at rest, never in logs; PII redacted of NRIC/FIN before model call | Helpdesk roles linked to the ticket; DPO; AI audit review samples (monthly sample review, §10.4 row 10) | OPEN: retention rule required then anonymise (§10.2) | Anonymise after period; person erasure request applies | Anthropic (model), OpenAI (query embeddings, redacted), Cloudflare (Turnstile, edge), AWS |
| D12 | AI WhatsApp | Sender WhatsApp number, display name, message text and media, opt-in record, delivery status, templates sent | Same as D11 over WhatsApp | Opt-in records (§10.3); consent notice OPEN wording | As D11; number Enc + blind index | As D11 | OPEN | As D11 | Meta (Cloud API, direct), Anthropic, OpenAI, AWS |
| D13 | AI voice | Caller number, call audio recording, transcript, spoken one-time code (not stored: OPEN), voice, consent-to-record indicator, call-to-ticket link | Voice intake and ticketing (§10.3) | Call recording only with consent; notice at call start (§10.2, §10.4 row 8) | Recordings in S3 SSE-KMS; transcripts encrypted; number Enc | Restricted: DPO and named reviewers (OPEN); not general helpdesk | OPEN: retention rule required (§10.2). Voice biometrics are not planned; keep out of scope | Delete audio and anonymise transcript after period | Vonage (numbers, audio), speech-to-text/to-speech provider OPEN (to be chosen), Anthropic, AWS |
| D14 | Notifications | Recipient email/phone, message body, delivery logs (§8.5 delivery logs partitioned); channel credentials | Send transactional notices | OPEN (transactional only; Do Not Call rules apply if marketing ever added, §8.6) | Recipient Enc; provider credentials Enc in Settings; delivery logs hold ids not addresses (OPEN) | Admin; credentials write-only | OPEN | Anonymise recipient fields in logs | Email/SMS providers the client configures (OPEN which), AWS |
| D15 | Telemetry (P9) | Device id, tracker serial, SIM ICCID and mobile number, location (lat/long), movement and heartbeat events, link to AED and site | Locate and monitor AEDs, movement and location exceptions | OPEN: location of an AED is not directly personal unless linked to a person; DPO to assess | Raw in ClickHouse (encrypted disks, TLS); latest state in Redis (no PII in keys); archive in S3 | Telemetry and asset roles | **90 days raw online, then anonymise** (§8.6, §9.1, P9-06); archive retention OPEN | TTL then anonymise; S3 archive lifecycle OPEN | AWS, tracker vendors (Barra Edge, Digital Matter) OPEN data flow, SIM supplier |
| D16 | Assets (P4b) | AED and cabinet records with site photos, installation GPS, tracker location, location change history | Asset register, compliance | As D15; photos may incidentally capture people (OPEN guidance) | MySQL; photos S3 | Asset roles | OPEN | Photo deletion on request OPEN | AWS |
| D17 | Contracts, billing (P5, P7) | Contract parties, signatories, bill-to contacts, invoices, payments, bank data (if any; OPEN), approvals history | Contracts, invoicing, credit control | Contract necessity (OPEN) | MySQL ledgers append-only, monthly partitions; bank data never indexed; bank data Enc OPEN | Finance roles, approvers | Forever for ledgers was stated, flagged as conflicting with minimisation; DPO decision OPEN | Anonymise personal fields; amounts and references retained | AWS; SAP export OPEN (deferred to last, §10.6) |
| D18 | Partner API (P8) | Data passed to partners per §10: customer, site, AED, ticket fields as scoped per partner (field list OPEN, awaiting partner documentation); partner client credentials | Partner integration | OPEN per partner | Credentials Enc; payload log without PII | Admin; partner scoped by scopes and IP allow-list | OPEN | OPEN | Each partner (OPEN, none named) |
| D19 | Audit | Actor id, action, target ids, before/after values (may contain personal data), request id, reason | Accountability, tamper evidence | Legitimate need (OPEN) | MySQL append-only, tamper-evident, monthly partitions; before/after for sensitive fields stored masked or as ids (OPEN) | Admin, DPO, auditors | Forever stated for audit ledgers (§9); DPO to confirm | Anonymise actor display data only; records not deleted | AWS |
| D20 | AI governance | Every message, retrieval, tool call, proposal, confirmation with actor `ai:<agent>`, agent-config version, model id (content encrypted) | Safety audit, undo of AI writes | OPEN | Encrypted content; PII-free operational logs | DPO, reviewers; staff see undo for AI writes | OPEN (follows the retention rules, §10.4 row 10) | As D11 | Anthropic (processing only), AWS |
| D21 | Knowledge base | Manuals, FAQs, scripts (no personal data by rule); embeddings; customer queries embedded at query time | Grounded AI answers | n/a if no personal data; queries: OPEN | Qdrant, private subnet, TLS, API key; customer data never stored in vectors | Admin ingest only | Versioned; OPEN | Re-embed and drop old collection | OpenAI (embeddings; redacted query text), AWS |
| D22 | Search index | Allow-listed names, site address, postal code, serials, ticket subject | Global search | Same as source data | Meilisearch derived index, KMS-encrypted volume, private; no NRIC/FIN, bank data, message bodies, emails or phones | Server-side filtered by caller permissions | Rebuildable; follows source | Rebuild after erasure; erasure must purge index entries | AWS |
| D23 | Dev tooling | Staged code sent to Anthropic for AI review | Code review | Rule: no real personal data in code, fixtures or commits (§8.6) | Enforced by scanners | Developers | Provider terms OPEN | Not applicable | Anthropic |
| D24 | Edge and infrastructure | IP addresses and request metadata in Cloudflare, ALB and application access logs | Security, abuse prevention, operations | OPEN | TLS terminated at Cloudflare (sees traffic in the clear), re-encrypted to ALB; logs carry ids and no PII | Ops | OPEN | Log expiry | Cloudflare, AWS |
| D25 | Users (P2), customer users | Customer-user login email, display name, link to exactly one customer company (`customer_id`), role (`customer`), MFA TOTP secret, recovery codes, sessions, login IP/device and user agent (kept 12 months, then anonymised, as D05), lockout counters. [DECIDED by owner 22/12/2026: customer users are in scope, staff invite only] | Customer portal authentication and row-scoped access to the customer's own data | OPEN: DPO to decide (likely contract or consent via invitation and notice); customer notice wording OPEN | As D05: email and login Enc + blind index; password Argon2id; TOTP secret Enc; recovery codes and tokens hashed | The user; staff administrators with user-admin permission (audited); never other customers' users | OPEN; audit actor ids must survive | Deactivate then anonymise display fields; audit keeps the actor id; erasure on customer request OPEN | AWS; breached-password range service (below) |
| D26 | Users (P2), password screening | First 5 hex characters of the SHA-1 of a candidate password, sent to a k-anonymity range API when a password is set or changed (staff and customer users). No email, user id, IP or full hash is sent. [DECIDED by owner 22/12/2026] | Reject known-breached passwords (plan §8.6) | Security necessity, DPO to confirm; the prefix is not personal data on its own but is a password-derived value, so treated as sensitive | Not stored; request and response never logged; outbound HTTPS only, SSRF-safe client, padding header on | Nobody | None stored | Not applicable | Breached-password range service (overseas, see 8.2) |

### 8.2 Processor locations summary
| Processor | Role | Data received | Location | Status |
| --- | --- | --- | --- | --- |
| AWS ap-southeast-1 | Hosting | All | Singapore | DPA OPEN |
| Cloudflare | Edge, TLS termination, Turnstile | All web traffic | Overseas, locations OPEN | DPA and transfer assessment required (§8.6 risk) |
| Anthropic | AI model, AI code review | Redacted chat/WhatsApp/voice text; staged code | OPEN | DPA required before P8.5 |
| OpenAI | Embeddings | Redacted customer queries, knowledge text | OPEN | DPA, zero-retention terms required |
| Meta | WhatsApp Cloud API | Messages, numbers | OPEN | Terms review before P8.5 |
| Vonage | Voice numbers and audio | Calls, audio, caller number | OPEN | DPA required |
| Speech provider | STT/TTS | Call audio | OPEN, not chosen | Selected in P8.5 trial |
| Email/SMS providers | Notifications | Recipient and message | OPEN | Client-configured |
| Tracker vendors | Telemetry source | Device data | OPEN | Partner documentation pending |
| Breached-password range service (Have I Been Pwned style k-anonymity API; vendor not yet named) | Password screening on set and change | 5-character SHA-1 prefix only, no personal identifier | Overseas, location OPEN | [DECIDED by owner 22/12/2026] Terms and transfer assessment required. TODO for owner: add to the sub-processor list in `docs/legal/processor-agreement-DRAFT.md` (not edited by the architect), so that this table and the agreement stay equal (acceptance 3) |

## 9. Concurrency and performance budget
Not applicable. Retention and purge jobs run in workers with batches and no table-level locks on hot tables (budget set in the P3-05 framework spec; OPEN).

## 10. UI screens and states
Required elsewhere: masked field with audited reveal, subject-access export, erasure request screen, consent record view. Each includes loading, empty, error and forbidden states in the module spec.

## 11. Tests
- Test that no log line, trace attribute, URL, cache key or search document contains a value from any Enc field (redaction middleware tests, §8.6).
- Negative authorisation: a role without the field permission cannot read or reveal; reveal always writes an audit row.
- Erasure: anonymise leaves ledgers intact, removes the search entry, and survives restore replay.
- Purge job tests per retention class once values are decided.
- Scanner test: NRIC/FIN pattern redaction before any external model call.
- Fixtures contain only fictional values.

## 12. Acceptance criteria
1. Every table with personal data appears in section 8 with no remaining implicit cells (OPEN items resolved or consciously accepted by the owner).
2. Each module spec references its row ids and is consistent with them.
3. The processor list in 8.2 equals the processor list in the processor agreement.
4. DPO (project owner) has set Approved.

## 13. Open questions for the owner
1. Lawful basis or consent route for each row (D01 to D24); the plan records only consent capture, not the basis.
2. Retention periods: contacts, tickets, chat transcripts, WhatsApp, call audio, transcripts, email, technician records, audit, telemetry archive after 90 days, backups. The plan flags "forever" for ledgers as conflicting with minimisation (§9.1).
3. NRIC/FIN: DPO decision per use and screen; whether bank data is stored at all.
4. Whether names and addresses are field-encrypted despite being in the search index allow-list (§10.7).
5. Technician location: is GPS captured continuously or only at inspections; employee notice wording.
6. Whether IP address, device identifiers and user agent are stored for staff sessions, chat visitors and Turnstile.
7. Whether the spoken one-time code is stored in recordings and transcripts, and how recordings are reviewed and by whom.
8. Whether service report signature images may be deleted without breaking document integrity.
9. Which email/SMS providers will be used by HTM Medico, and which email mailbox host.
10. Which tracker vendors send data and the personal data they carry (partner documentation pending).
11. Which module owns the subject-access, correction and erasure tooling.
12. Locations of Anthropic, OpenAI, Meta, Vonage, Cloudflare and speech provider processing, and the transfer safeguards accepted.
13. Backup retention period (needed to justify erasure-in-backups).
14. Deputy DPO name (open input, §0.5).
15. Customer users (D25): lawful basis, customer notice wording and retention, now that customer sign-in is in scope (owner decision 22/12/2026).
16. Breached-password service (D26): which vendor, transfer assessment, and the sub-processor entry in `docs/legal/processor-agreement-DRAFT.md` (owner TODO; the architect does not edit the legal draft).
