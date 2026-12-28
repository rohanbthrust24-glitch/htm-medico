# Runbook: personal data breach response

Owner: DPO · Status: Draft (needs owner approval) · Related: `docs/specs/pdpa-data-inventory.md`, `docs/legal/processor-agreement-DRAFT.md`, `docs/standards/security-pdpa.md`, plan §8.6, §10.4 row 13.
This is a technical and operational procedure, not legal advice. Check statutory thresholds and timelines against the current PDPA and PDPC guidance at each review (open item: [OWNER INPUT] who confirms, and when). The owner accepted the risk of no lawyer review (plan §0.5).

## 1. Key rule: the clocks
| Clock | Rule | Start |
| --- | --- | --- |
| Processor to Controller | Notify the DPO **without undue delay** | Processor has credible grounds to believe a breach occurred |
| Assessment | Assess promptly and in a documented way. Statutory maximum assessment period: [CONFIRM CURRENT PDPC GUIDANCE; commonly cited as 30 calendar days from awareness, aim for far less] | Organisation becomes aware of a possible breach |
| **PDPC notification** | **Within 3 calendar days** (weekends and holidays count) | The moment the breach is **assessed as notifiable** |
| Individuals | As soon as practicable, at the same time as or after notifying the PDPC, when required (section 7) | Same assessment |

**The 3-day clock starts at the assessment decision, not at discovery. Never delay the assessment to buy time.** Write the decision time in the log in UTC and Singapore time (SGT, UTC+8).

## 2. Roles
| Role | Person | Contact | Duties |
| --- | --- | --- | --- |
| DPO (incident owner for decisions) | [DPO NAME] | [PHONE / EMAIL] | Decides notifiable or not, files with PDPC, approves messages |
| Deputy DPO (target until a deputy is named: there is none yet) | [DEPUTY DPO NAME] (open input, plan §0.5) | [PHONE / EMAIL] | Acts when DPO is unreachable for more than [OWNER INPUT: for example 2] hours |
| Operator (incident commander for technical work) | [OPERATOR NAME] | [PHONE / EMAIL] | Contains, preserves evidence, restores |
| Deputy operator | [DEPUTY OPERATOR NAME] (open input) | [PHONE / EMAIL] | Acts when operator is unreachable |
| Business owner / executive | [OWNER NAME] | [PHONE / EMAIL] | Approves public statements and spend |
| Scribe | [NAME, or the DPO's delegate] | | Keeps the incident log |
| Legal adviser | [NAME OR "none engaged"] | | Optional; recommended if one is engaged |

Rule: the people in the table must be reachable 24x7. Until deputies are named the plan carries a known single-person risk (plan §10.6). **[OWNER INPUT]** fill the table before M1 go-live; list the escalation phone tree below it.

## 3. Step 1: Detect and report (0 to 1 hour)
Sources: alerts (anomalous reads of sensitive fields, export spikes, failed-login storms, WAF/Cloudflare, AWS GuardDuty or CloudTrail, secret scanner), AI misbehaviour (wrong-customer data, unsafe write, leaked prompt), staff or customer report, partner or sub-processor notice, lost device, mis-sent email.
1. Anyone who suspects a breach tells the operator and DPO at once: [HOTLINE / CHAT CHANNEL]. Do not wait for proof. Do not discuss in public channels or with customers.
2. Open the incident: id `INC-[YYYYMMDD]-[NN]`, a private incident log (UTC and SGT timestamps, who, what, decisions) kept in [PRIVATE LOCATION, no personal data in the log: use ids].
3. Record "time of awareness" and who became aware.

## 4. Step 2: Contain (start immediately, in parallel with assessment)
Choose what applies; record each action and time.
- Stop the bleed: disable the affected account, session, token or partner client; rotate keys and secrets (Secrets Manager, KMS data keys if exposed); block IPs; revoke leaked credentials; remove public access (S3, security groups, Meilisearch or Qdrant exposure).
- AI incidents: **kill switch** per agent, tool or channel in Settings; disable writes; revoke provider keys if leaked.
- Isolate hosts only after taking snapshots (section 5). Do not wipe or reboot before evidence is kept.
- Recover misdirected data: ask recipients to delete mis-sent email or files and confirm in writing.
- Stop ongoing exports and long-lived webhooks to partners if the leak is on that path.
- Do **not** run production restores or erasures that could destroy evidence without the DPO's say.

## 5. Step 3: Preserve evidence
1. Snapshot affected volumes and databases (encrypted, restricted access) before changes; copy logs (application, audit, CloudTrail, VPC flow, Cloudflare, ALB, Redpanda, DB) to a locked S3 evidence bucket with object lock or versioning, hash the files, record hashes in the log.
2. Keep the append-only audit rows (Inventory D19 and D20) for the period; export the relevant window.
3. Chain of custody: who copied what, when, from where.
4. Keep evidence off developer laptops. No real personal data in tickets, chat or this log; use ids and Inventory classes.
5. Retain evidence for [OWNER INPUT: period]. Handle it as personal data (restricted, encrypted).

## 6. Step 4: Assess (decision by DPO, document the reasoning)
Facts to establish (answer each, "unknown" is allowed but must be chased):
1. What happened, when it started and ended (or is ongoing), how it was found.
2. Which systems and Sub-processors (Anthropic, OpenAI, Meta, Vonage, speech provider, AWS, Cloudflare, email/SMS provider).
3. Which Inventory data classes (D01 to D24) and which fields (NRIC/FIN, NRIC-type identifiers, phone, email, address, call audio, chat transcripts, location, bank data, credentials).
4. Number of individuals (per class), and who they are (customers, staff, technicians, public).
5. Was data encrypted and were the keys exposed too (field encryption, KMS)? Was it accessible in the clear, copied, altered, deleted or only made unavailable?
6. Who obtained it (known person, unknown, public) and what they can do with it.
7. What containment achieved.

Decision tree (confirm criteria against current PDPC guidance each time; this is a summary):

```
Is personal data involved (unauthorised access, collection, use, disclosure,
copying, modification, disposal, or loss of storage medium)?
├─ No  → Not a PDPA breach. Record, handle as a security incident, close. Review.
└─ Yes
   ├─ Likely to result in SIGNIFICANT HARM to any affected individual?
   │    (look at the data types: NRIC/FIN, financial or bank data, health-related
   │     or medical details linked to a person, credentials/authentication data,
   │     precise location linked to a person, call recordings, children's data,
   │     data enabling identity theft, and the circumstances)
   │    └─ Yes → NOTIFIABLE
   ├─ Of SIGNIFICANT SCALE (the count in current guidance; commonly cited as
   │    500 or more individuals: [CONFIRM CURRENT THRESHOLD])?
   │    └─ Yes → NOTIFIABLE
   └─ Neither
        ├─ Data was encrypted to a standard making access unlikely, and keys
        │   not exposed → document; likely not notifiable; DPO decides.
        └─ Otherwise → not notifiable by the criteria, but record the reasoning,
           consider voluntary notice to individuals, fix the cause.
```
Is the breach we hold as a **Data Intermediary** (Processor) only? Then the Processor tells the Controller without undue delay, and the Controller (organisation) assesses and notifies. In this project the Controller assesses and files (processor agreement clause 10.4). **[OWNER INPUT]** confirm.

Record the decision: `NOTIFIABLE` or `NOT NOTIFIABLE`, who decided (DPO or deputy), date and time (UTC and SGT), and reasons. **If notifiable, the 3-calendar-day PDPC deadline = decision time + 72 hours; write the exact deadline in the log.** Set reminders at +24h and +48h. Aim to file as early as possible; do not wait for the last day, and do not wait for full facts: file with what is known and update later.

## 7. Step 5: Notify
### 7.1 PDPC (if notifiable)
- Who files: DPO (deputy if unavailable). How: the PDPC's online breach notification channel [PDPC NOTIFICATION URL / CONTACT, CONFIRM CURRENT].
- When: within 3 calendar days of the notifiable decision (section 6).
- Content: use template A. Follow-up: send updates if facts change; keep the PDPC reference number in the log.
- Where a breach affects also another organisation's data (for example a partner), tell that organisation if the contract or law requires. **[OWNER INPUT]**
- Where law or contract requires telling other regulators or insurers: [OWNER INPUT: list, for example cyber insurer, sector regulator].

### 7.2 Affected individuals
- Required when the breach is likely to cause **significant harm** to them. Notify as soon as practicable, at the same time as or after the PDPC. Tell them what happened, data involved, what to do, and who to contact. Template B (email/SMS/WhatsApp, with the plain-language text translated to Mandarin, Malay and Tamil where the person's language is known).
- Exceptions (remedial action removes the likelihood of harm, or data encrypted to a standard making it unintelligible) can apply; the DPO decides and records why. A law enforcement or PDPC direction may delay or forbid notifying; follow it.
- Do not put NRIC/FIN or other sensitive data in the notice. Send through a channel verified for that person; do not send links that ask for passwords.

### 7.3 Others
Partners affected (template C), sub-processors involved (ask for their log extracts and written statement), insurers, police [if a crime, report via SPF: OWNER INPUT], customers' own DPOs if an organisation customer's data is involved, staff (template D internal). Public statements only by the business owner and DPO.

## 8. Step 6: Eradicate and recover
1. Remove the cause: patch, close the hole, rotate every secret in scope, fix IAM, add the missing control.
2. Restore from known-good if integrity is in doubt; **re-apply erasure requests after any restore** (plan §8.6).
3. Verify with a security check; watch for recurrence for [OWNER INPUT: for example 14] days, with heightened alerts.
4. Keep the kill switch on until the red-team suite and a manual review pass (AI incidents).
5. Offer affected people practical help where appropriate (for example credit monitoring or ID-theft guidance if identity data was exposed). **[OWNER INPUT]** budget and policy.

## 9. Step 7: Post-mortem (within 10 working days of closing)
Blameless review led by operator and DPO: timeline (detect, contain, assess, notify, close), root cause, what worked, what failed, whether the clocks were met, controls to add (tests, alerts, spec changes, Inventory updates), owners and dates. Record in `docs/adr/` if a decision changes. Update this runbook, the Inventory, the threat model and the processor agreement if needed. Keep the incident file, including PDPC correspondence, for [OWNER INPUT: period]. Run a **tabletop drill** at least [OWNER INPUT: yearly] and before go-live.

## 10. Quick checklist
- [ ] Incident opened, awareness time recorded
- [ ] DPO and operator informed (deputies if not reachable)
- [ ] Contained, kill switches used where relevant
- [ ] Evidence preserved and hashed
- [ ] Facts gathered (data classes, count, systems, Sub-processors)
- [ ] **Assessment decision logged with time; deadline written (decision + 3 calendar days)**
- [ ] PDPC notified (reference: ______)
- [ ] Individuals notified, or reason for not notifying recorded
- [ ] Partners / sub-processors / insurer informed as needed
- [ ] Root cause fixed, secrets rotated, restores re-erased
- [ ] Post-mortem held, docs updated

## 11. Notification templates
Fill the placeholders from facts only. Do not include personal data of affected people in the PDPC form beyond what it asks. Keep one sentence per fact. Say "unknown" instead of guessing.

### Template A: PDPC notification (content to enter in the PDPC form; field names may differ, confirm current form)
```
Organisation: [CONTROLLER LEGAL NAME], UEN [UEN]
Data Protection Officer: [DPO NAME], [PHONE], [EMAIL]
Incident reference (internal): INC-[YYYYMMDD]-[NN]
Date and time of awareness (SGT): [DATETIME]
Date and time assessed as notifiable (SGT): [DATETIME]
Date and time of this notification (SGT): [DATETIME]

Description of the breach: [WHAT HAPPENED, HOW DISCOVERED, WHEN STARTED AND ENDED]
Type of breach: [unauthorised access / disclosure / loss / modification / disposal]
Personal data involved: [DATA CLASSES AND FIELDS, with Inventory IDs]
Number of individuals affected: [NUMBER OR ESTIMATE]; of whom [N] are in Singapore
Categories of individuals: [customers / contacts / staff / technicians / public]
Why we consider it notifiable: [SIGNIFICANT HARM: reasons] [SIGNIFICANT SCALE: number]
Systems and third parties involved: [SYSTEMS, SUB-PROCESSORS]
Containment and remedial actions taken: [LIST WITH TIMES]
Security measures in place at the time: [ENCRYPTION, ACCESS CONTROL, MONITORING]
Individuals notified: [YES on DATE / NO, planned on DATE / NOT REQUIRED because REASON]
How they were or will be notified: [CHANNEL]
Support offered to individuals: [DESCRIPTION]
Outstanding unknowns and planned follow-up: [LIST]
Contact for the PDPC: [NAME, PHONE, EMAIL]
```

### Template B: notice to affected individuals
Subject: Important information about your personal data
```
Dear [NAME / "customer"],

We are writing to tell you about an incident that involved some of your personal data held by [COMPANY DISPLAY NAME].

What happened: On [DATE] we found that [PLAIN-LANGUAGE DESCRIPTION]. [WHETHER IT IS STILL ONGOING].
What data was involved: [LIST, for example name, phone number, email]. [We confirm that [NRIC/FIN, financial data, passwords] was / was not involved.]
What we have done: [CONTAINMENT AND FIXES].
What you can do: [SPECIFIC STEPS, for example be careful with unexpected messages or calls claiming to be us; we will never ask you for a password or one-time code by message or phone; change your password if you use the same one elsewhere; contact your bank if financial data was involved].
We have informed the Personal Data Protection Commission [IF DONE].
Contact: If you have questions, contact our Data Protection Officer: [DPO NAME], [DPO EMAIL], [DPO PHONE], [HOURS].

We are sorry this happened.
[SENDER NAME, TITLE], [COMPANY LEGAL NAME]
```
Translations: Mandarin, Malay and Tamil versions prepared in advance and reviewed by native speakers: [OWNER INPUT].

### Template C: notice to a partner or sub-processor
```
Subject: Security incident INC-[...] affecting [SERVICE/DATA]
To: [PARTNER CONTACT]
We became aware on [DATE/TIME SGT] of an incident involving [SYSTEM]. Data of yours that may be affected: [LIST OR "none known"].
Please: [ACTIONS, for example rotate API credentials, preserve logs from DATE to DATE, send us a written statement of events on your side by DATE].
Contact: [OPERATOR NAME, PHONE, EMAIL]; DPO [DPO NAME, EMAIL].
```

### Template D: processor-to-controller first notice (processor agreement clause 10)
```
Subject: URGENT: possible personal data breach INC-[...]
To: DPO [DPO NAME, EMAIL, PHONE]; [CONTROLLER SECURITY CONTACT]
Time we became aware (SGT): [DATETIME]. Status: [ONGOING / CONTAINED].
What we know: [FACTS]. Data classes (Inventory IDs): [LIST]. Approx. individuals: [N / UNKNOWN].
Systems / Sub-processors involved: [LIST].
Actions taken so far: [LIST]. Evidence preserved: [YES, location].
Next update: by [TIME]. Contact: [OPERATOR NAME, PHONE].
```

### Template E: internal staff alert
```
Security incident in progress (INC-[...]). Do not discuss outside this channel. Do not delete or change any data or logs. Report anything unusual to [HOTLINE]. Do not speak to media or customers about it; refer them to [DPO NAME]. Next update: [TIME].
```

## 12. Incident log format
`time (UTC / SGT) | who | action or finding | evidence ref`. Entries use ids and Inventory classes only, never personal data values.

## 13. Open items for the owner
[OWNER INPUT] DPO and deputy DPO details; operator and deputy operator; 24x7 contacts and phone tree; confirm current PDPC thresholds, assessment period and notification channel; who files for the Controller and Processor; insurer, regulator and police lists; evidence and incident-file retention; drill schedule; individual-support budget; translated templates; confirm that the Controller (not the Processor) files with the PDPC.
