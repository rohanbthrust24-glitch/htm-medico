# Data Processing (Processor) Agreement: DRAFT

> **DRAFT. NOT LEGAL ADVICE.** This text was prepared by the project team from the technical design in `docs/plan/MASTER-PLAN.md` (§8.6, §8.7, §10.3 to §10.5) and `docs/specs/pdpa-data-inventory.md`. It has not been reviewed by a lawyer.
> **Accepted risk (plan §0.5):** the owner chose to sign without legal review and accepted that PDPA exposure from drafting errors rests with the owner. A review by a Singapore lawyer is **still recommended**, ideally before M1 go-live and before P8.5 (AI intake).
> Every clause marked **[OWNER INPUT]** needs a decision or a value from the owner. Nothing in square brackets is final. No statute section numbers are cited on purpose; the reviewer should add them.

Status: Draft · Version: 0.1 · Date: [DATE]

## 1. Parties
| Role | Party | Details |
| --- | --- | --- |
| Data controller ("Controller") | [CONTROLLER LEGAL NAME] (HTM Medico) | UEN [UEN]; address [ADDRESS]; DPO [DPO NAME, EMAIL, PHONE] |
| Data processor / data intermediary ("Processor") | [BUILDER LEGAL NAME OR TRADING NAME] | UEN [UEN, if any]; address [ADDRESS]; contact [NAME, EMAIL] |

**[OWNER INPUT]** Confirm legal names, whether the Processor is a company or an individual, and who signs for each side.

## 2. Definitions
"PDPA" means Singapore's Personal Data Protection Act as amended and its regulations. "Personal Data", "Processing", "Data Intermediary" and "Organisation" carry their PDPA meaning. "Platform" means the HTM Medico software platform built and operated by the Processor for the Controller. "Sub-processor" means any third party that processes Personal Data for the Processor in delivering the Platform (clause 6). "Inventory" means `docs/specs/pdpa-data-inventory.md`, data classes D01 to D24, as updated under clause 4.4. "Breach" means a data breach as defined in the PDPA.

## 3. Roles and scope
3.1 The Controller decides the purposes and means of processing. The Processor processes Personal Data only on the Controller's documented instructions, which are this agreement, the module specs approved by the Controller, and written instructions given through [CONTROLLER CONTACT].
3.2 The Controller is responsible for having a valid basis (consent, deemed consent, or an exception) to collect, use and disclose the Personal Data, and for giving individuals the required notices. The Processor supplies the technical means to record consent and notice versions (Inventory D03).
3.3 The Processor will not process Personal Data for its own purposes, sell it, or combine it with other data.
3.4 **[OWNER INPUT]** Confirm that the Processor is a Data Intermediary for all processing under this agreement, and whether the Processor also acts as an Organisation for any data (for example its own staff or billing).

## 4. Personal Data, purposes and duration
4.1 **Categories of individuals:** customer contacts and site contacts; technicians and staff users; chat, WhatsApp and caller members of the public; partner contacts; ticket reporters.
4.2 **Categories of Personal Data and purposes.** Summary; the Inventory is authoritative.

| Inventory ID | Data | Purpose |
| --- | --- | --- |
| D01, D02, D03 | Customer and site contacts; organisation data; consent and notice records | Contract delivery, service scheduling, billing, notifications, proof of consent |
| D04 | NRIC/FIN | Identity verification for contracts and leases; billing and credit control; regulator or partner requirement. **Not processed until the DPO gate in plan §8.6 passes** |
| D05, D06, D07 | Staff users and technicians; technician location at inspections; signatures | Authentication, dispatch, proof of visit |
| D08, D09, D10 | Service report signatures and photos; tickets; support email | Evidence of service, handling faults and requests |
| D11, D12, D13 | AI web chat, WhatsApp and voice content, numbers, call recordings, transcripts | Answer questions, create tickets, change allowed details, book visits |
| D14 | Notification recipients and delivery logs | Transactional notices |
| D15, D16 | Telemetry (device, SIM, location); asset photos and locations | Locate and monitor AEDs |
| D17, D18 | Contracts, invoices, payments; partner API payloads | Contracts, billing, partner integration |
| D19, D20 | Audit records; AI governance records | Accountability, safety audit, undo of AI writes |
| D21, D22 | Knowledge base queries; search index | Grounded AI answers; global search |
| D23 | Staged code for AI review (rule: no real personal data) | Code review |
| D24 | IP addresses and request metadata | Security, abuse prevention, operations |

4.3 **Special handling:** NRIC/FIN is processed only after the Controller's DPO records the legal basis and necessity per use, a DPIA exists, and the field controls in plan §8.6 are in place. Bank data, if ever stored, follows the same care. **[OWNER INPUT]** Confirm whether bank data is stored at all (Inventory open question 3).
4.4 The Inventory is updated by each module spec before its code starts. The Processor gives the Controller the updated Inventory; the Controller's DPO approves it. Processing of a new data class starts only after that approval.
4.5 **Duration:** from [START DATE] until termination and completion of the exit steps in clause 15. **[OWNER INPUT]**

## 5. Processor obligations
The Processor will: (a) process only on instructions (clause 3.1) and tell the Controller promptly if an instruction appears to breach the PDPA; (b) make sure everyone with access is bound by written confidentiality; (c) apply the security measures in clause 7; (d) use Sub-processors only under clause 6; (e) assist the Controller with access, correction, withdrawal-of-consent and erasure requests (clause 9); (f) assist with DPIAs and consultations with the PDPC; (g) keep records of processing and make them available under clause 14; (h) tell the Controller promptly of any request or complaint from an individual or a regulator that relates to the Personal Data, and not respond itself except as instructed.

## 6. Sub-processors
6.1 The Controller gives general authorisation for the Sub-processors below. The processor list must equal the list in Inventory §8.2.

| Sub-processor | Service | Personal data involved | Location of processing | Status |
| --- | --- | --- | --- | --- |
| Amazon Web Services (region ap-southeast-1, Singapore) | Hosting, storage, queues, keys | All | Singapore | [OWNER INPUT] confirm AWS customer agreement and data processing terms accepted |
| Cloudflare | Edge, TLS termination, DNS, Turnstile bot protection | All web traffic in the clear at the edge | [LOCATIONS, OPEN] | [OWNER INPUT] data processing terms and transfer assessment |
| Anthropic | AI model for chat, WhatsApp, voice agents; AI code review | Redacted message text and transcripts (D11 to D13, D20); staged code (D23) | [LOCATION, OPEN] | [OWNER INPUT] DPA, zero-retention and no-training terms, before P8.5 |
| OpenAI | Embeddings of knowledge text and redacted customer queries | Redacted query text (D21) | [LOCATION, OPEN] | [OWNER INPUT] DPA, zero-retention and no-training terms, before P8.5 |
| Meta Platforms (WhatsApp Cloud API) | WhatsApp messaging, direct integration | Sender number, message text and media (D12) | [LOCATION, OPEN] | [OWNER INPUT] business terms and data terms review, before P8.5 |
| Vonage | Voice numbers, call audio | Caller number, audio (D13) | [LOCATION, OPEN] | [OWNER INPUT] DPA, before P8.5 |
| Speech-to-text / text-to-speech provider: **TBD** | Voice transcription and synthesis | Call audio (D13) | [OPEN] | Chosen in the P8.5 trial; **cannot receive data until named here and its terms are accepted** |
| Email and SMS providers configured by the Controller | Notifications, support mailbox | Recipient and message (D10, D14) | [OPEN] | [OWNER INPUT] which providers; these are chosen by the Controller, so confirm who contracts with them |
| Tracker vendors (for example Barra Edge, Digital Matter), SIM supplier | Telemetry source | Device data (D15) | [OPEN] | [OWNER INPUT] roles unclear (they may be controllers or partners, not sub-processors); decide after partner documentation |

6.2 The Processor will have a written agreement with each Sub-processor with data protection terms no less protective than this agreement, will minimise the data sent to each, and stays responsible to the Controller for each Sub-processor's performance.
6.3 The Processor will give the Controller at least **[OWNER INPUT: for example 30]** days' written notice before adding or replacing a Sub-processor. The Controller may object on reasonable data protection grounds within **[OWNER INPUT]** days; if the parties cannot resolve it, the Controller may stop that part of the service or terminate under clause 15.
6.4 The model interface and the `Embedder` interface keep providers replaceable (plan §10.3, §10.5), so an objection can be met by switching provider.

## 7. Security measures (protection obligation)
The Processor implements and maintains reasonable security arrangements, at least the following (technical design in plan §8.6; `docs/standards/security-pdpa.md`). This is a design commitment; the Processor will tell the Controller of any material departure.

7.1 **Hosting:** AWS ap-southeast-1 (Singapore), for all primary storage.
7.2 **Encryption in transit:** TLS 1.2 minimum (1.3 preferred) on every hop, including internal connections to the database, cache, queue and analytics stores; HSTS; credentials only in POST bodies or `Authorization` headers, never in URLs, logs, traces or error messages.
7.3 **Encryption at rest:** EBS volumes, snapshots, S3 buckets and backups encrypted with AWS KMS customer-managed keys, one key per environment and data class, yearly rotation, key administration separated from key use.
7.4 **Field encryption:** phone, email, address, NRIC/FIN, TOTP secrets and notification and partner credentials use envelope encryption (AES-256-GCM, KMS-wrapped data keys). Exact-match search uses a keyed blind index (HMAC) with a separate key. NRIC/FIN sits in its own table with its own KMS key and permission.
7.5 **Authentication:** Argon2id password hashing, MFA (TOTP) for all users, hashed recovery codes and tokens, short-lived revocable sessions, lockout and rate limiting.
7.6 **Access control and audit:** least privilege; no shared accounts; MFA on cloud console and bastion; no direct production database access for developers except approved, recorded break-glass; every read of sensitive fields, export and erasure is written to an append-only audit log; authorisation enforced on the server.
7.7 **Logging:** logs, traces, metrics, URLs, cache keys and search index carry ids only, never personal data; redaction middleware with tests.
7.8 **Environments:** Dev and UAT use synthetic data only; production data is never copied to them, to test fixtures, or to AI review prompts.
7.9 **Secure development and testing:** threat model per module, dependency, container, static analysis and secret scanning in CI, and an independent penetration test before go-live and yearly; the AI agents are in scope of the quarterly penetration test (plan §10.4).
7.10 **Personnel:** access limited to named people with a need; confidentiality undertakings. **[OWNER INPUT]** list of named staff or roles with production access, including the single operator risk noted in plan §10.6 and deputy operator (name pending, plan §0.5).
7.11 **Backups and resilience:** encrypted backups with fixed retention; erasures are re-applied after any restore. **[OWNER INPUT]** backup retention period (Inventory open question 13).

## 8. Retention and deletion
8.1 Personal Data is kept only as long as the Controller's purpose needs it. Retention per data class follows the Inventory; the Processor builds purge and anonymisation jobs and reports their runs.
8.2 Known values from the plan: raw telemetry kept 90 days online, then anonymised. Erasure on request anonymises the person irreversibly; invoices and ledgers keep amounts and references.
8.3 **Retention periods still open (Inventory §8.1 column "Retention" and open question 2). [OWNER INPUT] for each:**
- Customer and site contacts (D01), consent records (D03), NRIC/FIN (D04)
- Staff and technician records (D05, D06, D07), service report images (D08)
- Tickets (D09), support email (D10)
- AI chat transcripts (D11), WhatsApp (D12), call audio and transcripts (D13), AI governance records (D20)
- Notification logs (D14), telemetry archive after 90 days (D15), asset photos (D16)
- Ledgers and bank data (D17; plan says "forever", flagged as conflicting with data minimisation), audit (D19), partner payloads (D18), edge logs (D24)
- Backups

8.4 Erased data may persist in backups until the backup expires (clause 7.11); it is not used meanwhile.

## 9. Individuals' rights
The Processor provides tooling to export all data held on a person, correct it, withdraw consent and erase (anonymise), each audited, and supports the Controller in answering within the PDPA response periods. The Controller decides each request. **[OWNER INPUT]** Which module owns this tooling (Inventory open question 11) and the internal response target.

## 10. Breach notification
10.1 The Processor notifies the Controller (the DPO and [CONTROLLER SECURITY CONTACT]) **without undue delay** after it has credible grounds to believe a Breach affecting the Controller's Personal Data has occurred, by phone and email, and does not wait to finish its own investigation.
10.2 The notice includes, as known: what happened and when; data classes (Inventory IDs) and approximate number of individuals; affected systems and Sub-processors; containment steps taken; contact person; and updates as facts emerge.
10.3 The Processor preserves evidence, cooperates with the Controller's assessment, and follows `docs/runbooks/breach-response.md`.
10.4 **Assessment and PDPC notification.** The Controller (as the Organisation) assesses whether the Breach is notifiable. If it assesses the Breach as notifiable, the PDPC must be notified **within 3 calendar days of that assessment**, and affected individuals must be notified when required. The Processor supplies the information needed to meet that deadline. Notification to the PDPC and individuals is made by the Controller unless the Controller instructs otherwise in writing. **[OWNER INPUT]** confirm that the Controller makes the filings and name who has authority to decide notifiability.
10.5 The Processor does not notify the PDPC, individuals or the public on its own, except where the law requires it; it tells the Controller first where lawful.
10.6 Each party bears its own costs unless a breach results from the other's breach of this agreement; see clause 16.

## 11. Overseas transfer safeguards (transfer limitation obligation)
11.1 Primary storage stays in Singapore (AWS ap-southeast-1). Personal Data is transferred outside Singapore only to the Sub-processors listed in clause 6 and only for the purposes stated there.
11.2 Before any transfer, the Processor ensures the recipient is bound by legally enforceable obligations (contract terms, binding corporate rules, or another mechanism the PDPA accepts) that give the data a standard of protection comparable to the PDPA. **[OWNER INPUT]** the mechanism relied on for each overseas Sub-processor, to be confirmed with legal advice.
11.3 A transfer assessment is recorded per overseas Sub-processor: data sent, location, retention at the recipient, whether the provider trains on data, and the contract mechanism. Cloudflare is flagged because it sees web traffic in the clear at its edge (plan §8.6 risk).
11.4 Data minimisation for transfers: AI text is redacted of NRIC/FIN and card-like numbers first; no NRIC/FIN, bank data or credentials go to any AI, speech or messaging provider; search and logs carry ids only.
11.5 The Processor will not move primary storage out of Singapore without the Controller's written consent.

## 12. AI terms
12.1 **No training:** the Processor will use only AI providers and plans whose terms state that customer content is not used to train models, and will keep that setting enabled. **[OWNER INPUT]** confirm each provider's written terms before P8.5; list the zero-retention or limited-retention options chosen.
12.2 **Redaction before model calls:** NRIC/FIN and card-like numbers are redacted before text is sent to Anthropic, OpenAI or the speech provider, and before storage in logs. Text sent externally is limited to what the task needs. Knowledge-base content contains no personal data by rule.
12.3 **Identity and scope:** account data is read or changed only after one-time-code verification of the contact; the AI acts through a narrow tool gateway that re-validates every call server-side and cannot reach other customers' data, delete data, change money, contract or billing data, or read NRIC/FIN or bank data (plan §10.3, §10.4).
12.4 **Confirmation and audit:** every AI write is a proposal confirmed by the customer, recorded in the append-only audit with actor `ai:<agent>`, agent-config version and model id, and can be undone by staff.
12.5 **Human handoff:** staff can take over any live conversation; the AI stops when a human joins; escalation on frustration, complaint or legal language, low confidence, repeated misunderstanding; an AED emergency gets a fixed script telling the person to call 995 immediately. The AI gives no medical advice. Handoff and a kill switch per agent, tool and channel exist in Settings.
12.6 **Disclosure and consent:** customers are told they are talking to an AI, that calls are recorded, and that data is processed overseas, using the notice in `docs/legal/ai-consent-notice-DRAFT.md`, before the first message or at call start; consent and notice version are recorded.
12.7 **Voice:** recording only with consent; no voice biometrics; provider-side storage and training are off. **[OWNER INPUT]** whether the spoken one-time code appears in recordings and transcripts (Inventory open question 7).
12.8 **Testing:** a red-team and evaluation suite in English, Mandarin, Malay and Tamil must pass critical cases before any agent-config or model change is published.
12.9 **Incidents:** AI misbehaviour (data leakage, wrong-customer access, unsafe write) is handled as a potential Breach under clause 10, plus kill switch and revocation.

## 13. Data subject-facing documents
The Controller owns the privacy notice and the consent notice. The Processor drafts the AI notice for the Controller's approval. Translations (Mandarin, Malay, Tamil) are required before the AI channels go live in those languages. **[OWNER INPUT]** who approves and who pays for translation review by native speakers.

## 14. Audit and inspection
14.1 The Processor keeps records of processing, sub-processor terms, security test summaries, access reviews and purge job runs, and gives the Controller on request a copy or summary within **[OWNER INPUT: for example 10]** business days.
14.2 The Controller (or an auditor bound by confidentiality) may audit compliance on **[OWNER INPUT: for example 20]** business days' notice, no more than **[OWNER INPUT: for example once a year]** unless there is a Breach or a regulator requires it, during business hours, without access to other customers' data or to security-critical secrets.
14.3 The Processor will give the PDPC any information it lawfully requires and tell the Controller first where lawful.
14.4 Audit logs (Inventory D19) are available to the Controller's DPO and auditors.

## 15. Term, exit, return and deletion
15.1 This agreement runs with the main services agreement **[OWNER INPUT: name and date of the main agreement, or "none"]**.
15.2 On termination or on the Controller's written request, within **[OWNER INPUT: for example 30]** days the Processor: (a) exports all Controller Personal Data in an agreed open format (database dumps and files, with schema documentation) over a secure channel; (b) after the Controller confirms receipt, deletes or irreversibly anonymises all remaining Personal Data in production, search, vector, cache and queue stores, and instructs Sub-processors to do likewise; (c) lets backups expire under clause 8.4 and does not restore them for any purpose; (d) rotates or destroys encryption keys that protected the Controller's data after deletion is confirmed; (e) gives a written deletion certificate listing systems and dates.
15.3 The Processor may keep data it must keep by law, for the period and purpose the law requires, and tells the Controller what and why.
15.4 Source code, infrastructure definitions and documents: **[OWNER INPUT]** ownership, escrow or hand-over of the repository, cloud accounts and keys so the Controller can continue without the Processor (plan §10.6 flags single-operator dependency).

## 16. Liability, indemnity, governing law
**[OWNER INPUT]** Liability caps, indemnities, insurance (cyber cover), who bears regulatory penalties and notification costs, governing law (expected Singapore) and dispute forum. These are commercial and legal terms this draft does not set.

## 17. General
Changes in writing signed by both parties. If a clause is invalid the rest stands. If this agreement and the main services agreement conflict on personal data, this agreement prevails. Notices go to the contacts in clause 1. **[OWNER INPUT]** counterparts and e-signature.

## Signature
| | Controller | Processor |
| --- | --- | --- |
| Name | [NAME] | [NAME] |
| Title | [TITLE] | [TITLE] |
| Signature | | |
| Date | [DATE] | [DATE] |

## Annex A: Inventory reference
Data classes D01 to D24 and the processor table are in `docs/specs/pdpa-data-inventory.md` §8.1 and §8.2, version at signature: [INVENTORY VERSION/COMMIT]. **[OWNER INPUT]** the DPO sets the Inventory to Approved before signature (acceptance criterion 4 of that spec).

## Annex B: Contacts
| Role | Controller | Processor |
| --- | --- | --- |
| DPO | [DPO NAME, EMAIL, PHONE] | n/a |
| Deputy DPO | [DEPUTY DPO] (open input, plan §0.5) | n/a |
| Security / breach contact (24x7) | [NAME, PHONE] | [OPERATOR NAME, PHONE] |
| Deputy operator | n/a | [DEPUTY OPERATOR] (open input) |
