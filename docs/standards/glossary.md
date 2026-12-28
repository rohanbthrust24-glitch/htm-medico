# Glossary (use these words; no synonyms)
| Term | Meaning |
| --- | --- |
| AED | Automated external defibrillator, the main tracked asset |
| Cabinet | Housing that holds an AED at a site |
| Customer | Organisation or individual HTM Medico serves (a legal/billing party) |
| Site | A physical location of a customer where AEDs and cabinets are installed |
| Contact | A person at a customer or site (personal data under PDPA) |
| Contract / Lease | Agreement covering AEDs or service; lease covers rented AEDs |
| Service Visit | A technician's scheduled or ad hoc visit to a site (inspection, repair, replacement) |
| Helpdesk Ticket | A request or fault report from any channel, tracked against an SLA |
| SLA | Response and resolution targets, measured on a working-hours calendar |
| Stock code | Identifier of a spare part or consumable (pads, batteries) |
| Warehouse / Stock room | Place where stock is held; stock changes are ledger entries |
| Stock ledger | Append-only record of every stock movement |
| Quotation / Invoice / Credit note | Commercial documents; GST applied with effective-dated rates |
| Partner | An external system that exchanges data with us (SAP, AED API provider, Barra, Digital Matter, generic) |
| Device | A tracker or connected AED reporting telemetry |
| Telemetry | High-volume device messages (heartbeat, location, battery) |
| Intake channel | Web chat, WhatsApp, voice, email or third-party API that creates tickets |
| AI agent | Our Claude-based agent that serves an intake channel through the tool gateway |
| Tool gateway | The narrow, permissioned API an AI agent may call |
| Outbox | Table written in the same transaction as a change so its event is never lost |
| DPO | Data Protection Officer (project owner for now) |
| PDPA / PDPC | Singapore Personal Data Protection Act / Commission |
| NRIC / FIN | Singapore identity numbers; collected only after a DPO decision |
| Spec gate | Rule that no module code starts before the owner approves its spec |
| Task id | Plan identifier such as `P1-02`, used in branches, commits and PRs |
| Lane | One developer's area of the code, with its files and tasks (`docs/plan/WORK-LANES.md`) |
| Slice | One part of a module that is built, reviewed and committed together |
| Claim | Reserving a task by pushing your own task branch |
| Staged tree | Exactly the content selected with `git add` for the next commit |
| Stamp | Record that the AI review passed for exactly the staged content |
| Blocker / Nit | Review finding that must be fixed before the commit / small finding that may follow later |
| Hook | Automatic check in Claude Code that stops a forbidden action |
| ADR | Architecture decision record: one page on why a technical choice was made (`docs/adr/`) |
| DSN | Database connection text (user, password, address, database name); treat it as a secret |
| DLQ | Dead-letter queue: holds messages that still fail after all retries |
| Blind index | Keyed hash of an encrypted value, so that an exact match is found without decrypting |
| Keyset pagination | Reading the next page from the last row seen, not from a page number |
| Step-up | Asking a signed-in user to prove who they are again before a sensitive action |
