# Spec: customers-sites-contacts
Status: Approved · Approved by/date: project owner, 22/12/2026 (see Approval section)

Module `customers` (P4a, task P4a-01). Sources: MASTER-PLAN §0 P4a, §8.6 (PDPA, NRIC/FIN gate), §8.7, §10.7 (search), `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md` (the "digest": §3.6 customers, §3.7 sites, §3.9 zones, §4 forms, §6 open questions), `docs/requirements/PHASE-3-ENTITY-RELATIONSHIPS.md`, the read-only prototype `reference/aed-database-144.html` (status lists only, no data copied), `docs/specs/identity.md` (approved: sections 6, 8, 8.1, DEC-1, DEC-29, DEC-31), `docs/specs/pdpa-data-inventory.md` row D01, `docs/standards/*`.

Legend: **[DIGEST]** = evidenced by the digest or prototype. **[PLAN]** = stated in the plan or an approved spec. **[PROPOSED]** = architect proposal, not a business rule, owner confirms or changes. **[DEC-n]** = decision n in the decisions log (section 13): either decided by the owner on 22/12/2026, or decided by the lead with the owner free to override. Nothing marked PROPOSED or decided by the lead may be built as final until the owner approves this spec. No status, transition or workflow is invented beyond the decisions log. The former open questions Q1 to Q28 became DEC-1 to DEC-28 (same numbers); DEC-29 splits the customer-record half of Q28.

## 1. Purpose and scope (in / out)
Purpose: the master data every other module hangs off: who the customer company is, where its sites are, and who to contact. Foundation for AED register (P4b), service visits, helpdesk, contracts and the AI intake channels (caller or sender recognition).

In scope (P4a):
- Customer companies (create, edit, status, archive/reactivate, list, detail). [DIGEST §3.6]
- Sites of a customer (create, edit, status, archive/reactivate, list, detail, access requirements). [DIGEST §3.7]
- Contacts: people at a customer or site (several per customer and site, roles, one primary). Personal data in separable encrypted tables. [DIGEST §3.6, §3.7, §4; PLAN P4a-02]
- Masked display with permissioned, audited reveal; erasure of a contact by anonymisation; retention job hook. [PLAN §8.6]
- CSV bulk import with dry run and error report; CSV export without personal fields by default. [PLAN P4a-02; DIGEST "Mass upload", "Export"]
- Search allow-list and indexer feed for Meilisearch. [PLAN §10.7]
- Import of customers, sites and contacts, administrator only (DEC-20); explicit "Deactivate users" action for a customer company (DEC-9).
- No customer-role access of any kind in this module; a customer portal comes later with its own spec (DEC-16).
- Events: `customer.deactivated.v1` required by identity DEC-31, plus the events in section 6.

Out of scope here (named so nothing is lost; each needs its own spec or an owner decision):
- AED, cabinet, spares, installation and stock links (P4b and later). The module exposes `customers.Customers` and `customers.Sites` Go interfaces; it does not join other modules' tables.
- Counters and KPIs in the digest list (AEDs, cabinets, active contracts, open issues, service due, site health, "Attention Required", "Critical"): they depend on other modules and are NOT stored here. They are added to the list responses when those modules exist, by asking their Go interfaces for a page of ids (batched), never by denormalising. [DIGEST §3.6, §3.7]
- Billing organisations, purchasers, credit terms and holds, managed accounts, documents, areas/sub-sites, site conversion to customer, Insights, SAP ID upload (digest §3.6, §3.7). Decided: none of these is in P4a, they get later specs (DEC-1).
- Zones and postal-code directory, technician allocation and "Not serviced" blocks (digest §3.9). Not required to build customers or sites; a site only keeps its postal code and a free-text zone override name with a reason (DEC-2). Zone derivation belongs to the scheduling/zone module.
- Customer portal screens and endpoints of any kind (DEC-16; identity section 8.1: each portal module has its own spec).
- SAP integration and SAP as owner of any field (DEC-3: HTM Medico is master, SAP deferred to the end).
- Individual (non-company) customers and residential sites (DEC-18): they need a spec change first.
- NRIC/FIN. See section 8.8: no field is designed in (DEC-21).

## 2. Business rules
Numbering is by rule ID so tests can cite them.

Customer
- C1 A customer has a company name, a status, an account owner (a staff user) and a classification. Required on create: company name, account owner, industry, classification, status, and a billing address with postal code and address line 1. [DIGEST §4 "Add customer": fields marked required]
- C2 Human number `CUS-nnnnn` from the numbering service; the number is never reused or changed, and nothing is renumbered after an archive. [DIGEST Phase 3 table: `CUS-00001`, ids not reused] Format kept as in the prototype (DEC-4).
- C3 Status values, exactly as the prototype's create/edit form offers: `Active`, `Onboarding`, `Inactive`, `Suspended`, `Former Customer` [DIGEST, prototype]. These five only: `Prospect` is not a status (DEC-5). `Attention Required` is derived from asset health (other modules) and is never stored here.
- C4 Archive / Reactivate exist as row actions and "Show archived" is a list option. [DIGEST §3.6] Archive is held as a separate flag (`archived_at`), not as a status value, so it never overwrites the status and is a different concept from `Inactive` / `Former Customer` (DEC-6). Status change: any status to any status with a mandatory reason, audited, administrator only. Archive and reactivate: administrator only. Archiving does not deactivate the customer's users (DEC-9).
- C5 A customer that is archived (DEC-32), or in `Inactive`, `Former Customer` or `Suspended`, cannot receive a new site (422 `customer.inactive`); `Onboarding` and `Active` can (DEC-7). [DIGEST Phase 3 rules for Inactive and Former Customer]
- C6 There is no hard delete of customers, sites or contacts: no DELETE endpoint exists; removal from daily use is archive (customers, sites) or deactivate / anonymise (contacts) (DEC-8). The 409 codes `CUSTOMER_IN_USE` and `SITE_IN_USE` are therefore not used.
- C7 ALL users of a customer company are deactivated and their sessions revoked via event `customer.deactivated.v1` only when an administrator performs the explicit action `POST /v1/customers/{id}/deactivate-users` (sensitive, step-up, mandatory reason). This is consistent with identity DEC-31 (deactivating a company deactivates ALL its users immediately), so it is deliberate and never a side effect: no status change, archive or reactivation emits the event or touches users. Reactivating the company does not reactivate its users (identity does that, per user). [PLAN: identity DEC-31; DEC-9]
- C8 Customer name change is allowed at any time with audit, because other modules link by id, not by name; `name_key` and the duplicate check are recomputed; the previous name goes to `previousName` only if the editor ticks it (DEC-10). [DIGEST Phase 3 Limits and unresolved decision 1]
- C9 Classification, customer group, customer type, managed accounts: stored as codes from settings-managed lists, no behaviour attached; the lists are maintained by `administrator` only and the owner supplies the initial values (DEC-11). [DIGEST §6 question 10]
- C10 SAP Company ID is optional and unique when present; the prototype warns when it is missing and has a "SAP ID pending/recorded" filter. [DIGEST §3.6, §4] HTM Medico is the master for the customer record; SAP integration is deferred to last and nothing here is owned by SAP (DEC-3, DEC-12). [PLAN §10.6]
- C11 Account owner must be an existing active staff user; the owner's name is shown through `identity.Users` display lookup, never copied here. [PLAN: identity module owns users]
- C12 Every customer and every site is a company at a business address; there is no individual or residential customer and no "individual" flag. Name, address and postal code are business data, stored plaintext and indexed. Supporting individuals needs a spec change first (DEC-18).
- C13 UEN is unique when present. "Company ID" in the digest is the same thing as UEN, so only `uen` exists. A new customer with the same `name_key` and postal code as an existing one is refused with 409 `customer.duplicate_customer` unless the caller confirms with `confirmDuplicate=true` (DEC-12).
- C14 When a staff user who is an account owner or service owner is deactivated, the stored ids stay and an administrator report lists the orphans; the system neither blocks the staff deactivation nor reassigns in bulk (DEC-22).

Site
- S1 A site belongs to exactly one customer, set at creation and never changes. [DIGEST Phase 3 table] (Site "Convert to customer" exists in the prototype, digest v117 to v119, out of scope, DEC-1.)
- S2 Required on create: customer, site name, postal code, address line 1. [DIGEST §4 "Add / Edit site"]
- S3 Human number `SITE-nnnnn`, same rules as C2. [DIGEST Phase 3 table]
- S4 Stored status values: `Active`, `Temporarily Closed`, `Inactive`, `Decommissioned`. The prototype also shows `Attention Required` and `Critical`, which are derived from asset and service health and are NOT stored here; `Operational` is a list tab over several statuses. [DIGEST §3.7, prototype] Any status to any other with a mandatory reason, audited, by `administrator` only (DEC-13).
- S5 Only `Inactive` sites take no new jobs and have their open jobs cancelled. [DIGEST §5 row, v99] The cancellation is performed by the service module reacting to `site.status_changed.v1`; this module only emits the event. `Decommissioned` and `Temporarily Closed` have no such effect in this module (DEC-13).
- S6 Archive / Reactivate on sites, with "Show archived", by `administrator` only. [DIGEST §3.7] Same meaning as C4 (DEC-6, DEC-13).
- S7 A site is never hard deleted (see C6, DEC-8); the "site with AEDs cannot be deleted" rule of the digest is satisfied by there being no delete. [DIGEST Phase 3 rules]
- S8 Access requirements held on the site: clearance required, working days and hours, PPE required, special access or service instructions, delivery instruction. [DIGEST §3.7, §4]
- S9 Zone is derived from the postal code, with an override and a mandatory override reason. [DIGEST §5 row] This module stores the postal code and the override (free-text zone name and reason) only (DEC-2).
- S10 An AED may stay at a site after the site or customer became inactive (accepted). [DIGEST Phase 3 rules] Nothing in this module cascades status to AEDs.
- S11 A customer status change, archive or users deactivation does not change its sites' status. [DIGEST Phase 3 unresolved decision 3: "Today it does not"] (DEC-14)
- S12 Site name change is allowed at any time with audit, same as C8 (DEC-10).
- S13 Service owner is a field of its own on each site (optional, an active staff user); it is not inherited from the customer (DEC-17).

Contact
- K1 A contact is a person at a customer, optionally linked to one site. Several contacts per customer and per site. [DIGEST §3.6 Contacts tab, §3.7 "several PICs, v99"]
- K2 Contact fields: salutation, first name, last name, display name, designation, department, email, mobile and office phone with country code, roles, associated site, active flag. [DIGEST §4 "Contact"]
- K3 Role vocabulary (DEC-15): `primary`, `billing`, `emergency`, `service`, `purchasing` (customer or site contacts), and `main_pic`, `pic`, `site_representative` (only valid on a contact linked to a site; the digest's "Main PIC", "Other PICs" and "site representative" are roles, not separate kinds). A contact may hold several roles.
- K4 At most ONE contact with `primary` per customer and at most ONE `main_pic` per site (active contacts only). [digest shows "Primary contact" as a single column] (DEC-15)
- K5 A contact is deactivated (active flag false), never deleted, and may be reactivated until anonymised (DEC-15). Erasure is anonymisation (section 8.5), automatic 12 months after deactivation (DEC-28).
- K6 Contacts are not users. A contact has no login; customer portal users are identity records linked by `customer_id` only, with no link to a contact row (keeps identity and personal contact data separable). [PLAN: identity DEC-1]
- K7 Contact email and phone are not unique: the same person may be a contact of several customers or sites.

Cross-cutting
- X1 Backend is authoritative for validation, numbering, status rules and scoping; UI mirrors. [PLAN principle 4]
- X2 Free text fields (access instructions, delivery instruction, notes) may contain personal data entered by staff, so they are treated as personal (section 8), length limited, never indexed or logged. They are checked for NRIC/FIN-shaped values and rejected (section 8.8).
- X3 Every list is keyset paged, hard cap 100. Every route declares `x-permission`. Customer-audience callers never supply a customer id (section 7).

## 3. Entities, fields, statuses and transitions

Conventions as identity: `id BINARY(16)` UUIDv7 from Go, `DATETIME(3)` UTC, `version INT` on editable rows, utf8mb4, no ENUM (checked VARCHAR), money none in this module. "PD" column: see section 8.1 classes (N = not personal, B = business data, P = personal, PX = personal, encrypted).

### 3.1 Customer (`customers`)
| Field | Type | Req | PD | Notes |
|---|---|---|---|---|
| id | uuid | yes | N | |
| customerNo | `CUS-nnnnn` | yes | N | numbering service, unique |
| name | string 1-200 | yes | B | company name (C12), searchable allow-list |
| previousName | string | no | B | "Previously known as" |
| uen | string | no | B | UEN / registration number (the digest's "Company ID" is the same, C13); unique when present; business identifier, format validated, lookup by exact match |
| sapCompanyId | string | no | B | unique when present (C10) |
| accountOwnerUserId | uuid | yes | N | staff user, checked through `identity.Users` |
| industry, subIndustry | code | yes / no | N | settings lists (C9) |
| classification | code | yes | N | settings list (C9) |
| customerGroup | code | no | N | settings list (C9) |
| status | string | yes | N | C3 |
| archived | bool | derived | N | `archived_at` |
| paymentTerms | code | no | N | settings list; also owned by contracts later (DEC-1) |
| website | string | no | B | |
| billingAddress | postalCode, country, line1, line2, unitNo | line1+postal yes | B | business address, plaintext, indexed (C12) |
| phone, email | string | no | PX | company line and shared mailbox, in `customer_comms` (encrypted, blind index). Can be a person's own address, so treated as personal |
| createdAt, updatedAt, createdBy, version | | | N | |

Statuses: `Active`, `Onboarding`, `Inactive`, `Suspended`, `Former Customer` [DIGEST]. Initial status default in the form is `Onboarding` [DIGEST prototype: new customers default to Onboarding]. Transitions (DEC-6): any status to any other status of the five, by `customer.status_change` (administrator only), with a mandatory reason (text, max 200); no approval step; audited with who, when, from, to and reason. A status change never touches users (C7) or sites (S11). Effect of status on new sites: C5.

### 3.2 Site (`sites`)
| Field | Type | Req | PD | Notes |
|---|---|---|---|---|
| id, siteNo (`SITE-nnnnn`) | | yes | N | |
| customerId | uuid | yes | N | immutable (S1) |
| name | string 1-200 | yes | B | |
| status | string | yes | N | `Active`, `Temporarily Closed`, `Inactive`, `Decommissioned` (S4) |
| siteType, industry, subIndustry | code | no | N | digest filters "Site type", "Industry"; settings lists (C9) |
| address | postalCode, country, line1, line2, unitNo | postal+line1 yes | B | business address, plaintext, searchable (C12) |
| zoneOverrideName, zoneOverrideReason | string <= 100 / <= 200 | no | N | both or neither; free text until the zone module exists (DEC-2) |
| serviceOwnerUserId | uuid | no | N | digest filter and column "Service owner"; own field per site, not inherited (S13) |
| clearanceRequired | bool | no | N | |
| workingDays, workingHours | string <= 200 | no | N | free text (DEC-19) |
| ppeRequired | bool | no | N | yes/no flag; details go in the access instructions (DEC-19) |
| accessInstructions, deliveryInstruction | text <= 1000 | no | P (free text) | X2; stored in `site_notes` encrypted, not in the main row |
| sitePhone, siteMobile, siteEmail | string | no | PX | `site_comms`, encrypted, blind index on phone/email |
| archived | bool | derived | N | |
| created/updated/version | | | N | |

Statuses: S4. Transitions: any to any with a mandatory reason, administrator only (DEC-13). Effects: S5, S10.

### 3.3 Contact (`contacts` + `contact_pii`)
Non-personal row `contacts`: id, customerId (required), siteId (nullable, must belong to the same customer), isPrimary, roles (`contact_roles` rows), active, deactivatedAt, anonymisedAt, createdAt/updatedAt/version.
Personal row `contact_pii` (1:1, separate table, encrypted): salutation, firstName, lastName, displayName, designation, department, email, mobile, officePhone, with `email_bidx`, `mobile_bidx`, `office_bidx`, masked previews `email_masked`, `mobile_masked`, key and blind-index versions.
Statuses: `active` / `inactive` (flag), plus `anonymised` terminal marker. Evidenced: the contact form has an "active" field [DIGEST §4]. Transitions: active to inactive to active (a deactivated contact may be reactivated, DEC-15); the retention job anonymises a contact 12 months after `deactivated_at` (DEC-28), so reactivation resets `deactivated_at`; anonymised is terminal and irreversible by design (erasure).
`display_name` is encrypted with the other name fields; contacts are not searchable by name (DEC-26). They are found through their customer or site, or by exact phone or email through the blind index.

### 3.4 Import job (`customer_imports`) [PROPOSED, technical state, not a business workflow]
`uploaded` -> `dry_run_ok` | `dry_run_failed` -> `committed` | `commit_failed` | `expired` | `cancelled`. Needed so a commit applies exactly the file that was validated. Commit is partial (DEC-20): valid rows are created, rejected rows are listed in the error report, `committed` carries `ok_count` and `error_count`; `commit_failed` is only for a technical failure of the job itself. A dry run with row errors is `dry_run_failed` but may still be committed by the administrator after reading the counts, which skips the error rows.

## 4. Data model (tables, keys, indexes, partitions) and list queries with expected EXPLAIN
The module owns these tables. No foreign keys to other modules' tables (account owner, service owner checked through the identity Go interface). Foreign keys inside the module use the `-- fk-index:` marker required by migrationlint. All tables non-partitioned (low volume: thousands of customers, tens of thousands of sites and contacts); audit is platform.

### 4.1 Tables
- `customers`: columns per 3.1 except phone/email. Key `PK(id)`. `uq_customers_no(customer_no)`, `uq_customers_uen(uen)` and `uq_customers_sap(sap_company_id)` (NULLs do not collide, C10, C13). `name_key VARCHAR(200)` (NFKC, trim, lowercase, collapsed spaces) for duplicate detection and keyset sort. Indexes: `ix_customers_list(is_archived, status, name_key, id)`, `ix_customers_owner(account_owner_user_id, name_key, id)`, `ix_customers_namekey(name_key)`. Three indexes plus three uniques, at the plan's limit; filters by industry and classification use `ix_customers_list` prefix plus residual filtering at this volume (no extra index until measured).
- `customer_comms`: `customer_id PK`, `phone_enc`, `phone_bidx`, `email_enc`, `email_bidx`, `key_ver`, `bidx_ver`, `updated_at`. `ix_cc_email(email_bidx)`, `ix_cc_phone(phone_bidx)`.
- `sites`: per 3.2, `customer_id` FK-indexed. `uq_sites_no(site_no)`, `ix_sites_customer(customer_id, is_archived, name_key, id)`, `ix_sites_list(is_archived, status, name_key, id)`, `ix_sites_postal(postal_code, id)`, `ix_sites_owner(service_owner_user_id, id)`.
- `site_comms`: `site_id PK`, phone/mobile/email enc and bidx, `key_ver`, `bidx_ver`.
- `site_notes`: `site_id PK`, `access_enc`, `delivery_enc`, `key_ver` (free text encrypted; never in the index, list or logs).
- `contacts`: `id`, `customer_id`, `site_id NULL`, `is_primary`, `active`, `deactivated_at`, `anonymised_at`, timestamps, `version`; generated column `primary_marker BINARY(16) AS (IF(is_primary=1 AND active=1, customer_id, NULL))` with `uq_contacts_primary(primary_marker)` (NULLs do not collide), the same pattern for a site's main PIC (`main_pic_marker` on `site_id`, set when the `main_pic` role is held, K4). `is_primary` mirrors the `primary` role. Indexes: `ix_contacts_customer(customer_id, active, id)`, `ix_contacts_site(site_id, active, id)`, `ix_contacts_inactive(active, deactivated_at)` (retention job).
- `contact_roles`: `PK(contact_id, role_code)`; `ix_roles_code(role_code, contact_id)`.
- `contact_pii`: `contact_id PK`, encrypted columns as 3.3, `ix_pii_email(email_bidx, bidx_ver)`, `ix_pii_mobile(mobile_bidx, bidx_ver)`, `ix_pii_office(office_bidx, bidx_ver)`. Own table so its grants can be narrower and its retention job independent.
- `customer_imports`: `id`, `kind`, `status`, `file_sha256` (HMAC-SHA-256 of the file with a server key, also the `fileSha256` of the API: a client cannot compare it with a SHA-256 of its own; `live_key` is made from it. The comment in migration 0408 says plain SHA-256 and cannot be edited), `s3_key` (encrypted object, deleted at expiry), `row_count`, `ok_count`, `error_count`, `created_by`, `created_at`, `expires_at`. `customer_import_errors`: `import_id`, `row_no`, `column`, `code` (no cell values for personal columns), `PK(import_id, row_no, column)`.
- `customer_exports` (DEC-37): `id`, `status`, `filters` (JSON; codes and ids only), `s3_key`, `row_count`, `attempts`, `created_by`, `created_at`, `updated_at` (lease while running), `expires_at`. `ix_exports_status(status, updated_at)`, `ix_exports_created(created_at)`. States: `queued` -> `running` -> `ready` -> `expired`; `running` -> `failed` after 5 runs, when the requester may no longer export, or when there is no file 24 hours after the request [PROPOSED]; the last also applies to a queued job, and to a worker without the file storage. A job is taken only when queued, or running with a lease older than 5 minutes. Every run writes its own object; all are deleted after `expires_at` (15 minutes after ready, at once after a failure) and only then is `s3_key` cleared. Rows are deleted after 30 days [PROPOSED].
- Platform tables used: `outbox_events`, `idempotency_keys`, `number_counters` (two counters: `customer`, `site`), `audit_log`.
- Encryption and blind index: ADR 0011 and identity section 7 (AES-256-GCM envelope, `key_ver`; HMAC-SHA256 blind index with a separate key; equality lookup only). Phone normalised to E.164 and email to NFKC lowercase before the blind index. The blind-index key follows identity (ADR 0011); a distinct key per purpose is a matter for the architect of ADR 0011, not a business decision.

### 4.2 Queries, indexes and EXPLAIN expectations
Every query is a sqlc query with `LIMIT`; each one gets `EXPLAIN FORMAT=TREE` evidence in the PR (database-design standard). Expectation = access type and no filesort. Volumes assumed: customers 10^3-10^4, sites 10^4-10^5, contacts 10^5.

| # | Query | Index used | Expected plan |
|---|---|---|---|
| Q1 | Customers list: `WHERE is_archived=? [AND status=?] AND (name_key,id) > (?,?) ORDER BY name_key,id LIMIT n+1` | `ix_customers_list` | index range scan, no filesort, rows ~ limit |
| Q2 | Customers by owner (+ `is_archived`) keyset | `ix_customers_owner` | range scan, no filesort |
| Q3 | Customer by id; Q4 by `customer_no` | PK; `uq_customers_no` | const |
| Q5 | Exact lookup by `uen` / `sap_company_id` | `uq_customers_uen`, `uq_customers_sap` | const |
| Q6 | Duplicate check on import and create: `WHERE name_key=?` (+ postal) | `ix_customers_namekey` | ref |
| Q7 | Sites of a customer, keyset | `ix_sites_customer` | range scan, no filesort |
| Q8 | Sites global list with status filter, keyset | `ix_sites_list` | range scan, no filesort |
| Q9 | Sites by exact postal code | `ix_sites_postal` | ref |
| Q10 | Site by id / `site_no` | PK; `uq_sites_no` | const |
| Q11 | Contacts of a customer, keyset on id (UUIDv7, creation order, because names are encrypted and cannot be sorted) | `ix_contacts_customer` | range scan |
| Q12 | Contacts of a site, keyset | `ix_contacts_site` | range scan |
| Q13 | Contact detail: `contacts` PK then `contact_pii` PK, `contact_roles` by PK prefix | PKs | const, const, ref |
| Q14 | Exact contact lookup by email or phone blind index (AI intake, helpdesk): `contact_pii WHERE email_bidx=? AND bidx_ver IN (current, previous)` then join `contacts` | `ix_pii_email` | ref, rows small; bounded `LIMIT 20` |
| Q15 | Per-page enrichment: sites count per customer id for <=100 customers: `WHERE customer_id IN (...) GROUP BY customer_id` | `ix_sites_customer` | range per id, no temp table beyond the group |
| Q16 | Withdrawn (DEC-16: the customer role has no access in this module). Id kept so later references stay stable | n/a | n/a |
| Q17 | Retention scan: `contacts WHERE active=0 AND deactivated_at < ? AND anonymised_at IS NULL LIMIT 500` | `ix_contacts_inactive` | range |
| Q18 | Indexer rebuild: PK keyset scan of each table in batches of 500 | PK | range |
| Q19 | Primary-contact swap inside one transaction: `UPDATE contacts SET is_primary=0 WHERE customer_id=? AND is_primary=1` then set the new one | `ix_contacts_customer` | range, row locks only on the customer's contacts |
| Q20 | Orphaned owners report (C14): distinct `account_owner_user_id` from customers and `service_owner_user_id` from sites (ids only, then `identity.Users` tells which are inactive, in batches of 100) | `ix_customers_owner`, `ix_sites_owner` | covering index scan (loose scan), no filesort |

Rules: reads for lists and exports use the replica; detail pages after a write use the primary (read-your-writes). Filters by industry, classification, group are served by Q1 with residual filtering; if a measured p95 breach occurs, add an index through a new migration, not before.

#### EXPLAIN evidence (P4a-02 migrations 0400-0410, queries in `apps/api/queries/customers/*.sql`)
Run on a throwaway MySQL 8.4.11 container with 50,000 customers, 200,000 sites, 500,000 contacts (and contact_pii, 50k customer_comms, 200k site_comms), `ANALYZE TABLE` done, `EXPLAIN FORMAT=TREE` of the exact statement shapes of each sqlc query (keyset in the expanded OR form). Rules above are unchanged; this is evidence only.

| Query | Plan (MySQL 8.4) | Result |
|---|---|---|
| Q1 customers by name, first and next page | `Index range scan on customers using ix_customers_archived_name over (is_archived=0 AND name_key=? AND ?<id) OR (is_archived=0 AND ?<name_key)`; industry and classification as `Filter` over the scan | seek, no sort |
| Q1 customers by name + status | same shape on `ix_customers_list` (is_archived, status, name_key, id) | seek, no sort |
| Q1 customers by created (desc) | `Index range scan ... ix_customers_created ... (reverse)` | seek, no sort |
| Q2 customers by owner | `Index range scan ... ix_customers_owner over (owner AND name_key AND ?<id) OR (owner AND ?<name_key)` | seek, no sort |
| Q4, Q5 by number, UEN, SAP id | `Rows fetched before execution` (const on the unique key) | const |
| Q6 duplicate check | `Index lookup on customers using ix_customers_namekey (name_key, postal_code)` | ref, rows=1 |
| Q7 sites of a customer | `Index range scan ... ix_sites_customer over (customer_id AND is_archived AND name_key AND ?<id) OR (...)`; status filter residual | seek, no sort |
| Q8 sites global, with and without status | `ix_sites_list` / `ix_sites_archived_name` range scan | seek, no sort |
| Q9 sites by postal code | `Index range scan ... ix_sites_postal over (postal_code AND ?<id)` | seek |
| Q10 site by id / number | PK / `uq_sites_no` | const |
| Q11, Q12 contacts of customer / site | `Index range scan c using ix_contacts_customer` (or `ix_contacts_site`) over (fk, active=1, ?<id), then `Single-row index lookup on p using PRIMARY` | seek, no sort |
| Q13 detail, roles | PK lookups; roles `Covering index lookup using PRIMARY` | const, ref |
| Q14 contact lookup by email, mobile, office blind index | `Covering index range scan on p using ix_pii_email` (or mobile, office) over (bidx AND bidx_ver=0) OR (bidx AND bidx_ver=1), then PK lookup on contacts | ref, 1-2 rows |
| Customer and site comms lookup | `ix_cc_email`, `ix_cc_phone`, `ix_sc_email`; site phone-or-mobile uses an index merge (sort-deduplicate) over `ix_sc_phone` and `ix_sc_mobile` | ref |
| Q15, Q16 counts for a page of ids | `Covering index range scan` on `ix_sites_customer` / `ix_contacts_customer` | covering |
| Q17 retention scan | `Index range scan on contacts using ix_contacts_inactive`, ordered by (deactivated_at, id), no sort | seek, no sort |
| Q18 indexer rebuild | PK range scan | seek |
| Q20 distinct owners | `Covering index skip scan for deduplication` on `ix_customers_owner` / `ix_sites_owner` | covering |
| key re-encryption (`ListContactPIIForRekey`, `ListCustomerCommsForRekey`) | PK range scan with `key_ver` as a residual filter | background job only, no index |

Findings that differ from the index list in section 4.1 (additions, to be confirmed at review; the rules are unchanged):
- Added `ix_customers_archived_name (is_archived, name_key, id)` and `ix_sites_archived_name (is_archived, name_key, id)`. With no status filter the listed `ix_customers_list` / `ix_sites_list` (status before name_key) cannot give name order and MySQL falls back to `Sort: name_key, id` over the whole archived-flag partition (customers cost 4274, sites cost 20570 on this data set). Verified with `IGNORE INDEX`.
- Added `ix_customers_created (is_archived, created_at, id)` for the `createdAt` sort offered by the list. This takes customers to five secondary indexes plus three uniques (the section 4.1 text said three plus three); drop it if the owner only wants the name sort.
- `ix_pii_*` and `ix_cc_*` / `ix_sc_*` have `(bidx, bidx_ver)`, so `bidx_ver IN (current, previous)` is a two-point range, as required.
- A blind-index column holds one value per row; a phone number may be stored as mobile or as office phone, so Q14 for a phone runs the mobile query and the office query (two bounded index lookups).

## 5. API endpoints (method, path, permission, pagination, errors, idempotency)
Contract-first: written into `contracts/openapi/api.yaml` first, `make gen`, never hand-written types. camelCase, ids UUID text, `application/problem+json` errors with stable `code`, `ETag`/`If-Match` on every PATCH (stale = 409 `version_conflict`). Lists: `?limit&cursor&sort&filter[...]`, response `{items,nextCursor}`, max limit 100, keyset `(sortKey,id)`. All endpoints are staff-audience; a customer-audience session holds none of these permissions and gets 403 (DEC-16). Permission names are [PROPOSED] and live in the identity catalogue (`resource.action`); section 7 maps them to roles.

Customers
| Method and path | Permission | Notes |
|---|---|---|
| `GET /v1/customers` | `customer.read` | filters: `status`, `archived`, `accountOwnerId`, `industry`, `classification`, `customerNo`, `uen`, `sapCompanyId`; sort `name` (default) or `-createdAt`; the owner filter with `-createdAt` is 400; keyset |
| `POST /v1/customers` | `customer.create` | `Idempotency-Key` required. Body: customer, optional first site at the billing address, optional primary contact (digest add-customer form). One transaction. 409 `customer.duplicate_customer` on same `name_key` + postal code unless `confirmDuplicate=true` (C13); 409 `customer.duplicate_uen` / `customer.duplicate_sap_id` on a taken UEN or SAP id |
| `GET /v1/customers/{id}` | `customer.read` | personal comms returned masked |
| `PATCH /v1/customers/{id}` | `customer.update` | `If-Match` |
| `POST /v1/customers/{id}/status` | `customer.status_change` | `{status, reason}`; audited; never touches users (C7) |
| `POST /v1/customers/{id}/archive`, `/reactivate` | `customer.archive` | per C4; never touches users |
| `POST /v1/customers/{id}/deactivate-users` | `customer.deactivate_users` (sensitive, step-up) | `Idempotency-Key` required; body `{reason}`; deliberate, irreversible by this module; emits `customer.deactivated.v1` so identity deactivates ALL the company's users and revokes sessions (C7, DEC-9); audited; the UI asks for a typed confirmation of the customer number |
| `GET /v1/customers/owner-orphans` | `customer.read` | C14 report (Q20): ids of customers and sites whose account or service owner is an inactive staff user; ids and counts only |
| `POST /v1/customers/exports` | `customer.export` (sensitive, step-up) | `Idempotency-Key` required. 202 job; administrator only; no personal fields (section 8.6); filters `status`, `industry`, `classification`, `accountOwnerId`, `archived`: one that is sent empty, null or as an all-zero id is 400; 503 without the file storage |
| `GET /v1/customer-exports/{id}` | `customer.export`, no step-up | status, row count and `expiresAt`; a job of another administrator is 404, like an unknown one |
| `GET /v1/customer-exports/{id}/file` | `customer.export` (sensitive, step-up) | the CSV file, audited at every download; 409 `state_conflict` while queued or running; 404 when failed or expired, unknown, or requested by another administrator; 503 without the file storage |

There is no `DELETE` endpoint for customers, sites or contacts (C6, DEC-8).

Sites
| Method and path | Permission | Notes |
|---|---|---|
| `GET /v1/customers/{id}/sites` | `site.read` | Q7 |
| `GET /v1/sites` | `site.read` | filters `status`, `archived`, `customerId`, `postalCode`, `serviceOwnerId`, `clearanceRequired` |
| `POST /v1/customers/{id}/sites` | `site.create` | `Idempotency-Key`; 422 `customer.inactive` per C5; takes a share lock on the customer row |
| `GET /v1/sites/{id}`, `PATCH /v1/sites/{id}` | `site.read`, `site.update` | `customerId` immutable (400 if sent changed) |
| `POST /v1/sites/{id}/status` | `site.status_change` | `{status, reason}`; administrator only (DEC-13) |
| `POST /v1/sites/{id}/archive`, `/reactivate` | `site.archive` | administrator only |
| `GET /v1/sites/{id}/notes` | `site.read_notes` | decrypts the free-text access and delivery instructions, audited as a read of personal-class data |

Contacts
| Method and path | Permission | Notes |
|---|---|---|
| `GET /v1/customers/{id}/contacts`, `GET /v1/sites/{id}/contacts` | `contact.read` | items carry the display name, designation, roles, active, and masked email/phone only |
| `POST /v1/customers/{id}/contacts` | `contact.create` | `Idempotency-Key`; promoting to primary demotes the previous primary in the same transaction (Q19) |
| `GET /v1/contacts/{id}` | `contact.read` | masked |
| `PATCH /v1/contacts/{id}` | `contact.update` | `If-Match`; a changed email or phone re-encrypts and recomputes the blind index and mask |
| `POST /v1/contacts/{id}/deactivate`, `/reactivate` | `contact.update` | |
| `POST /v1/contacts/{id}/reveal` | `contact.reveal` (sensitive, step-up) | body `{fields:[email|mobile|officePhone], reason}`; POST so it is never cached or put in a URL; response `Cache-Control: no-store`; writes the audit entry before returning the value; rate limited per user |
| `POST /v1/customers/{id}/reveal`, `POST /v1/sites/{id}/reveal` | `contact.reveal` (sensitive, step-up) | same rules as the contact reveal, for the record's own phone, mobile and email; one shared limit of 30 reveals per hour per user across contacts, customers and sites (DEC-30) |
| `POST /v1/contacts/{id}/anonymise` | `contact.anonymise` (sensitive, step-up) | irreversible; requires `reason`; emits `contact.anonymised.v1` |
| `POST /v1/contacts/lookup` | `contact.lookup` | body `{email}` or `{phone}`; exact match through the blind index; returns contact ids and customer ids only, max 20; audited with the field kind, never the value; body not logged |

Bulk import (section 8.7 for PDPA rules)
| Method and path | Permission | Notes |
|---|---|---|
| `POST /v1/customer-imports` | `customer.import` (step-up) | multipart CSV + `kind` (`customers`, `sites`, `contacts`) + `dryRun=true` (default). Always runs the full validation; returns the job. `Idempotency-Key`; same `file_sha256` within 24 h returns the same job |
| `GET /v1/customer-imports/{id}` | `customer.import` | status, counts, `expiresAt` |
| `GET /v1/customer-imports/{id}/errors` | `customer.import` | CSV error report: `rowNo, column, code, message`; no cell value for personal columns |
| `POST /v1/customer-imports/{id}/commit` | `customer.import` (step-up) | returns 202 with status `committing`, runs in the background and is polled through the import; only from `dry_run_ok` or `dry_run_failed` with at least one valid row, same file, same user, not expired; applies in batches; partial commit: valid rows are created, rejected rows are skipped and listed in the error report; create only, a row that matches an existing customer (`name_key` + postal, UEN, SAP id) or site is an error row, never an update (DEC-20) |
| `GET /v1/customer-import-templates/{kind}` | `customer.import` | blank template with the allowed columns only |

Customer-audience endpoints: none (DEC-16). The customer role has no access in this module; a customer portal gets its own spec later. The former `/v1/me/customer...` endpoints and the `*.read_self` permissions are removed.

Common errors: 400 validation (field-level `errors[]`), 401, 403 `FORBIDDEN`, 404, 409 `version_conflict` / `customer.duplicate_customer` / `contact.primary_contact_conflict`, 401 `auth.step_up_required` (per identity step-up contract), 413 / 422 for import limits, 429 rate limit. No stack traces; personal values never in `detail`.

Import limits [PROPOSED]: UTF-8 CSV, <= 5 MB, <= 5000 rows, header required and must equal the template (unknown columns rejected, not ignored), CSV formula-injection characters (`=`, `+`, `-`, `@` as first character) neutralised on any later export, MIME and magic-byte check, antivirus scan if the platform file service provides one.

## 6. Events produced and consumed
Outbox, JSON Schema in `contracts/events/`, versioned, **ids only, no personal data in any payload**. Consumers re-read through the Go interface.
| Event | When | Consumers |
|---|---|---|
| `customer.created.v1`, `customer.updated.v1` | create, edit | Meilisearch indexer, other modules (cache) |
| `customer.status_changed.v1` | status change; carries `from`, `to` | contracts/service modules later |
| `customer.deactivated.v1` | only the explicit `deactivate-users` action (C7, DEC-9); never a status change or archive | identity: deactivate all its users and revoke sessions (DEC-31) |
| `customer.archived.v1`, `customer.unarchived.v1` | archive flag changes | indexer (remove/add) |
| `site.created.v1`, `site.updated.v1`, `site.archived.v1` | reactivation emits `site.updated.v1` | indexer |
| `site.status_changed.v1` | status change; `from`, `to` | service/job module (cancel open jobs when inactive, S5), indexer |
| `contact.created.v1`, `contact.updated.v1`, `contact.deactivated.v1` | reactivation emits `contact.updated.v1` | AI intake caches, helpdesk (carry ids only) |
| `contact.anonymised.v1` | erasure | all modules clear display caches |
| `customer.import.completed.v1` | commit finished; counts only | notification (email to the importer) |
| `customer.export.ready.v1` | export file ready; `export_id` and `actor_id` only | notification (email with the link to the requester, DEC-37) |
| `customer.export.failed.v1` | export given up after 5 runs or 24 hours [PROPOSED]; `export_id` and `actor_id` only; not sent when the requester may no longer export | notification (email to the requester) |
Consumed: `identity.user.deactivated.v1` and `identity.user.anonymised.v1` (to flag account owner / service owner references as needing reassignment: the module keeps the id, shows "inactive user", and an admin report lists them, Q20). No blocking and no bulk reassign tool in P4a (C14, DEC-22). The former event `customer.reactivated.v1` is dropped: no status maps to users.

## 7. Permissions and row scoping
Catalogue entries (staff audience unless noted): `customer.read`, `customer.create`, `customer.update`, `customer.status_change`, `customer.archive`, `customer.deactivate_users` (sensitive), `customer.export` (sensitive), `customer.import` (sensitive), `site.read`, `site.read_notes`, `site.create`, `site.update`, `site.status_change`, `site.archive`, `contact.read`, `contact.create`, `contact.update`, `contact.reveal` (sensitive), `contact.anonymise` (sensitive), `contact.lookup`. No customer-audience permission exists in this module (DEC-16). "Sensitive" = step-up MFA within 10 minutes (identity P5, 9.7). Staff-audience permissions can never be granted to the customer role (identity audience rule).

Matrix per decisions DEC-6, 9, 13, 16, 20, 23, 24, 25 (the owner confirms the lead-decided cells on approval). Scope: `all`.
| Permission | administrator | office_staff | technician | auditor | manager | customer |
|---|---|---|---|---|---|---|
| customer.read | yes | yes | no | yes | yes | no |
| customer.create / update | yes | yes | no | no | no | no |
| customer.status_change / archive | yes | no | no | no | no | no |
| customer.deactivate_users (sensitive) | yes | no | no | no | no | no |
| customer.import (sensitive) | yes | no | no | no | no | no |
| customer.export (sensitive) | yes | no | no | no | no | no |
| site.read | yes | yes | no | yes | yes | no |
| site.read_notes | yes | yes | no | no | yes | no |
| site.create / update | yes | yes | no | no | no | no |
| site.status_change / archive | yes | no | no | no | no | no |
| contact.read (masked) | yes | yes | no | yes | yes | no |
| contact.create / update | yes | yes | no | no | no | no |
| contact.reveal (sensitive) | yes | yes | no | no | no | no |
| contact.anonymise (sensitive) | yes | no (admin, with the DPO request) | no | no | no | no |
| contact.lookup | yes | yes | no | no | no | no |
`manager` has all domain `*.read` but no create/update, and no approval permission exists in this module [PLAN: identity DEC-30]. `technician` has no permission in this module until service visits exist, when scope `assigned` gets a source (DEC-23). Auditor and manager cannot reveal (DEC-25).

Row scoping: all staff roles with a read permission see all customers and sites; there is no per-account-owner restriction (DEC-23). The customer role has no access, so no `ScopeCustomer` machinery is built in this module (DEC-16); a customer-audience session is refused by the permission check before any query runs.

## 8. PDPA: personal data fields, encryption, retention, erasure, audit
This section is mirrored in inventory row D01 (updated as Draft, pending owner approval of this spec). It is a technical design, not legal advice; the lawful basis is for the DPO.

### 8.1 Classification
Classes: **N** not personal; **B** business information about a company (all customers and sites are companies at business addresses, C12, DEC-18); **P** personal, plaintext allowed with justification; **PX** personal, encrypted and separable.
| Data | Class | Storage | Lookup | Display | In search index | In events / logs |
|---|---|---|---|---|---|---|
| Customer name, previous name, UEN, SAP id, industry, classification, status, owner id | N / B | plaintext, `customers` | normal indexes | clear | name, previous name, number, status, filters only | ids only |
| Billing and site address, postal code | B | plaintext | postal index, exact | clear to staff roles | site address, postal code (explicit allow-list, plan §10.7) | no |
| Customer phone/email, site phone/mobile/email | PX | `customer_comms`, `site_comms` encrypted | blind index, exact only | masked, reveal | **never** | never |
| Contact name, designation, department, salutation | PX | `contact_pii` encrypted | none (not searchable) | clear to roles with `contact.read` (DEC-26) | **never** | never |
| Contact email, mobile, office phone | PX | `contact_pii` encrypted + blind index + stored mask | exact only | masked; audited reveal | **never** | never |
| Site access and delivery instructions (free text) | P | `site_notes` encrypted | none | via `site.read_notes`, audited | never | never |
| Contact roles, flags, ids, site link | N | plaintext | indexes | clear | no | ids only |
| NRIC/FIN | gated | no field exists | n/a | n/a | never | never |

Rules: personal data never in logs, URLs, cache keys, search, event payloads or AI prompts unredacted. Request logging records route template and ids only; `POST /v1/contacts/lookup` and `/reveal` bodies are excluded from request logging by a deny-list at the middleware. Exception strings never include field values.

### 8.2 Encryption and blind index
Envelope AES-256-GCM, KMS-wrapped data key, `key_ver` per row, background re-encryption on rotation (identity section 7, ADR 0011). Blind index HMAC-SHA256 with the separate HMAC key, `bidx_ver` per row; lookups try current then previous version while rotation runs. Exact match only, no prefix, no partial. Phone normalised to E.164; email to NFKC lowercase. Name search is deliberately impossible, in MySQL and in Meilisearch (DEC-26): staff find a contact through its customer or site, or by exact phone or email through the blind index (`POST /v1/contacts/lookup`).

### 8.3 Masked display and audited reveal
Lists and detail return `emailMasked` (for example `j***@e****.sg`) and `mobileMasked` (`+65 ****1234`), plus `officePhoneMasked` for contacts, computed at write time and stored (no decrypt on read). Reveal: `contact.reveal`, step-up, mandatory reason (text, max 200, not personal data: validated), per-user rate limit of 30 reveals per hour, HTTP 429 beyond it, counted in Redis by user id (DEC-27), response `no-store`. Audit entry `contact.revealed` with actor, contact id, field names, reason, request id, time; the value is never written. The audit entry is written in the same transaction before the value is returned; if the audit write fails, the reveal fails (fail closed). Site notes read is audited the same way.

### 8.4 Retention
This module implements retention as configuration read by the P3-05 purge framework, with no hard-coded period in code: a job (Q17) anonymises a contact once `deactivated_at` is older than the configured period, which is set to 12 months (DEC-28, owner decision). Customer and site records are kept indefinitely as the business ledger [PROPOSED] (DEC-29); they are company data and are archived, never deleted. The DPO records the lawful basis for D01. Import files: deleted from S3 on commit, cancel or at `expires_at` (24 h) whichever first. Error reports contain no personal values and are deleted with the job after 30 days [PROPOSED].

### 8.5 Erasure by anonymisation
`POST /v1/contacts/{id}/anonymise` (or the retention job): in one transaction, `contact_pii` is overwritten (encrypted columns set to NULL, blind indexes NULL, masks NULL, `display_name` set to a fixed placeholder), `contacts.anonymised_at` is set, `active=0`, primary flag cleared, roles kept (not personal), the row is not deleted, so references from tickets and visits stay valid. Events `contact.anonymised.v1` makes other modules clear their caches. The audit log keeps ids and actor only. Search index holds no contact data, so there is nothing to purge there. Backups hold the data until they age out; the erasure runbook states that period (plan §8.6 backup retention). Customer-company erasure: a company is not a person and all customers are companies (C12), so there is no company erasure; records are kept (DEC-29). Irreversible: no un-anonymise endpoint.

### 8.6 Export
Default CSV export excludes every PX and P column; it contains customer number, name, status, owner id, industry, classification, site count columns, and site address. Exporting personal columns, masked or not, is not provided (DEC-24). Export is for `administrator` only and requires `customer.export` with step-up, is audited with filters and row count, and neutralises CSV formula characters. Delivery (DEC-37): a background job builds the file; the requesting administrator gets an email with a link that is valid for 15 minutes after the file is ready. The link grants nothing by itself: the download needs a session, `customer.export` and step-up again, only the requester can fetch the file, and every download is audited. No file is attached and the email holds no personal data. The link opens the page `/customers/exports/{id}` of the web app [PROPOSED]; an email that could only be sent after the 15 minutes is not sent [PROPOSED], and neither is one to a requester who may no longer export. An export that has no file 24 hours after the request ends as `failed`, with the "failed" email [PROPOSED]. The object is private, its key is recorded before the upload and is cleared only after the object was deleted.

### 8.7 Import and PDPA
The CSV template contains only the allowed columns; import is for `administrator` only (DEC-20); personal columns (contact names, emails, phones) are accepted only for `kind=contacts` (which link to a customer by `customer_no` and optionally a site by `site_no`), are encrypted at the moment of commit, and the uploaded object is encrypted at rest with the PII KMS key and deleted at commit or expiry. Dry run stores no personal values in the database: the error report carries row number, column and error code only. Rows that look like NRIC/FIN (pattern check) in any column are rejected with code `NRIC_NOT_ALLOWED` before the DPO gate passes. Import is audited (import id, kind, counts, actor; no hash of the file, because the log outlives an erasure [DECIDED by lead 24/12/2026, owner to confirm (owner action 92), was: file hash]) and emits only counts in events.

### 8.8 NRIC/FIN
The DPO gate (plan §8.6, §8.7: legal necessity per use, DPIA, separate table, own KMS key, own permission, masked reveal, no logs/exports/search/emails, retention and erasure path) has not passed. **No NRIC/FIN field, column, table or import column is designed in this spec.** The customer and contact forms in the digest do not require it; the only candidate use in the plan is identity verification for contracts and leases, which belongs to the contracts spec. Until the gate passes: server validators and the import reject NRIC/FIN-shaped values in every free-text and CSV field (X2). Decided: no NRIC/FIN use in P4a; revisit with the contracts spec and the DPO gate (DEC-21).

### 8.9 Audit
Append-only `audit_log` entries (actor, action, target type and id, before/after for non-personal fields only, personal fields recorded as "changed" without values, reason, request id): customer and site create/update, status change (from, to, reason), archive/reactivate, users deactivation (reason), primary-contact change, contact create/update/deactivate, reveal, notes read, lookup, anonymise, import dry run and commit, export, denied attempts at sensitive endpoints. Reads of non-personal list and detail data are not audited individually.

### 8.10 Sub-processors and transfers
No new processors. AWS (host, KMS), Cloudflare (edge). Meilisearch holds the allow-listed fields only, on a KMS-encrypted volume in a private subnet. Notification of the importer uses the existing P3 email path.

Inventory D01 carries the fields above as Draft; after the owner approves, the architect marks it final and the DPO records the lawful basis.

## 9. Concurrency and performance budget (p95)
Risks and controls:
1. Two staff edit the same record: `version` + `If-Match`, stale update gets 409; UI shows a conflict.
2. Two requests make different contacts primary: demote-then-promote in one transaction, order of locks fixed (customer row, then contacts by id ascending), plus the unique generated-column guard (`uq_contacts_primary`) so a race fails with 1062 mapped to 409 and retries once.
3. Site created while the customer is being set Inactive: site create takes `SELECT ... FOR SHARE` on the customer row and checks status; the status change takes the row `FOR UPDATE`. Either the site commits before the status change, or it is refused.
4. Users deactivation versus user sign-in: handled by the event plus identity re-check on each request; the window is bounded by the outbox relay latency (stated in the identity spec). The action is idempotent (a second call finds no active users and still returns 200); a double click cannot double-emit because the endpoint requires `Idempotency-Key`.
5. Number allocation: `number_counters` single-row pattern inside the create transaction; a rolled-back create releases nothing and consumes nothing; numbers are never reused.
6. Import versus manual edits: the commit applies in batches of 200 rows, one transaction per batch, each row re-checks duplicates (`name_key`), and a row that collides becomes an error row rather than overwriting. Rows are create-only, so a collision is an error row, never an update. Two imports of the same file are prevented by `file_sha256` and the job's single `committing` claim (`UPDATE ... WHERE status='dry_run_ok'`, check rows affected).
7. Erasure versus concurrent edit: anonymise is a versioned update; an edit racing it gets 409, never resurrects data.
8. Stale search index: results are hydrated from MySQL by id with the caller's scope applied, so a deleted or out-of-scope hit is dropped and never shown. Indexer outage degrades search only; exact lookups (Q3, Q4, Q5, Q10, Q14) keep working.
9. Reveal and lookup abuse: per-user rate limits, audit, alert on bursts [PROPOSED].
10. Hot paths: list endpoints use only the listed indexes; counts are batched per page (Q15), not per row (no N+1).

Budgets (p95, server time, replica reads, 100 rows): customer and site lists <= 200 ms; detail <= 100 ms; contact lookup <= 150 ms; create/update <= 250 ms; reveal <= 250 ms (KMS data key cached, identity section 7); import dry run <= 30 s for 5000 rows; commit throughput >= 50 rows/s. Slow query log at 200 ms. Search itself budget is in the search spec.

## 10. UI screens and states (loading, empty, error, forbidden)
For P4a-03; states for every screen: loading skeleton, empty (with the next action if permitted), error with retry and trace id, forbidden (a clear message, not a blank page), conflict (409) with reload.
- Customers list: tabs All, Active, Inactive (digest tabs "Attention required" is hidden until the data exists), search box (Meilisearch with exact-lookup fallback; customers and sites only, never contacts), filters, Show archived, Export and Mass upload (administrator only), Add customer. Columns limited to what this module owns until others exist.
- Customer detail: Overview, Sites, Contacts tabs now; other digest tabs appear when their modules exist. Status change dialog with reason (administrator). Archive/Reactivate (administrator). A separate, clearly marked "Deactivate users" action (administrator, step-up, reason, typed confirmation of the customer number, warning that ALL users of the company are deactivated immediately). Owner-orphans report.
- Customer form (create/edit) and the optional first site and primary contact.
- Sites list (global and per customer), site detail with access requirements, site form, notes shown only with `site.read_notes`.
- Contacts: list with masked email/phone, add/edit, Reveal button (asks for reason and step-up), Deactivate, Anonymise (admin).
- Import screen: pick kind, download template, upload, dry run result (counts, error table, error report download), commit with confirmation, progress, result.
- No customer portal page (DEC-16).
- UI hides what the user cannot do, but the server is authoritative. Dates DD/MM/YYYY, English with i18n catalogues.

## 11. Tests (unit, integration, negative authorisation, concurrency, e2e journey)
Coverage floor 80%. Real MySQL, Redis, Redpanda via testcontainers; no DB mocks.
- Unit: validators (postal code, UEN, E.164, required fields), status value checks, `name_key` normalisation, masking functions, NRIC-shape detector, CSV parser (BOM, quotes, formula characters, oversize, duplicate header).
- Integration: create/edit/status/archive per C and S rules; C5 refusal; S1 immutability; K4 single primary; audit rows written; outbox events written in the same transaction as the change; encryption round trip and `key_ver` re-encryption; blind-index lookup with current and previous version; anonymisation leaves no plaintext in any column (scan test); import dry run versus commit equality; EXPLAIN assertions for Q1 to Q19 in a CI test that fails on `Using filesort` or a full scan; indexer allow-list test (the indexed document has only the allowed keys); contract tests for every operation (`x-permission` present).
- Negative authorisation (all required, each asserts status code and that no data and no side effect occurred):
  1. Every endpoint without a session returns 401.
  2. Each role without the permission gets 403 on each endpoint (matrix test generated from section 7): technician, auditor and manager cannot create/update customers, sites or contacts; office_staff cannot change customer or site status, archive, import, export or deactivate users.
  3. Customer user (DEC-16) calls every endpoint of this module (customers, sites, contacts, import, export, lookup, reveal, anonymise, notes, deactivate-users, owner-orphans): 403, no data and no side effect.
  4. Withdrawn (DEC-16: no customer-audience endpoints). Number kept stable.
  5. Withdrawn (DEC-16). Number kept stable.
  6. `contact.reveal`, `customer.import`, `customer.export`, `customer.deactivate_users` and `contact.anonymise` without a fresh step-up: 401 `auth.step_up_required`, nothing revealed or changed; no event emitted.
  7. Auditor and manager reveal (DEC-25): 403 and no audit "revealed" row. The 31st reveal by one user within an hour: 429 and no value (DEC-27).
  8. Masked fields: no endpoint returns an unmasked email or phone except the three reveal operations (contact, customer, site); a test walks every response schema for PX fields.
  9. Reveal with audit write failure (simulated): request fails, value not returned.
  10. Technician (DEC-23) gets 403 on every endpoint of this module.
  14. Status change, archive and reactivate of a customer, and any site status change, never emit `customer.deactivated.v1` and never touch users; only `deactivate-users` does (C7, DEC-9).
  15. There is no DELETE route for customers, sites or contacts (404/405, absent from OpenAPI) (C6, DEC-8).
  16. Import: office_staff gets 403; a duplicate row becomes an error row and never updates the existing record (DEC-20).
  11. IDOR: a site id from customer A used under `/v1/customers/{B}/contacts` returns 404; a contact with `siteId` of another customer is rejected (422).
  12. Tampered `If-Match`, expired import job, import commit from another user's job: rejected.
  13. NRIC-shaped input is rejected in free text and CSV; logs contain no personal value (log scrape test over the whole suite for the fixture emails/phones).
- Concurrency: parallel primary-contact promotion (exactly one primary remains); parallel site create versus customer status change to Inactive (C5); parallel same-file import commit (one wins); parallel updates with the same `If-Match` (one 200, rest 409); number allocation under 50 concurrent creates (unique, no reuse).
- e2e (Playwright): sign in as administrator, import a CSV customer file (dry run with an error, partial commit, download the error report); as office_staff open the customer, add a site and a contact, see masked fields, reveal with reason, check the audit entry exists; as administrator run "Deactivate users" with step-up and see the customer's user lose access; as a customer user get a forbidden result; as auditor see read-only.
- Fixtures are fictional (reserved test domains and number ranges); no real data.

## 12. Acceptance criteria
1. Every section 2 rule has a passing test citing its ID.
2. OpenAPI, event schemas and generated code are in sync (`make gen` clean, contract test green, no operation lacks `x-permission`).
3. All section 4.2 queries have EXPLAIN evidence in the PR, matching the stated expectation, and the CI EXPLAIN test is green.
4. No personal field appears in: any log, any event payload, any URL, any search document, any default export, any error body (verified by the tests in section 11).
5. Contact email and phone and names exist only in `contact_pii` / `*_comms` / `site_notes` as ciphertext; `SELECT` over the DB dump contains no plaintext fixtures.
6. Reveal (contact, customer, site) requires permission, a fresh step-up and a reason; reading site notes requires `site.read_notes` only (DEC-31). Both record an audit row and fail closed.
7. Anonymisation removes all plaintext and blind indexes, keeps referential integrity, emits the event, and is irreversible.
8. CSV import: dry run reports row-level errors without writing business data; commit applies exactly the validated file; error report downloadable and free of personal values; limits enforced.
9. A customer-role user can use nothing in this module (negative test 3 green); the explicit `deactivate-users` action ends all the company's users' access via `customer.deactivated.v1`, and no other action does.
10. All negative authorisation tests in section 11 are green.
11. Performance budgets met at 10^4 customers, 10^5 sites and contacts in the seeded test data.
12. No NRIC/FIN field, column or CSV column exists; the NRIC-shape rejection is in place.
13. The owner has approved this spec including the "Owner must confirm" list in section 13; the DPO has recorded the basis and retention for D01.
14. `docs/plan/PROGRESS.md` and the PDPA inventory D01 row are updated in the implementing PR.

## 13. Decisions log and approval
Every former open question is answered. DEC-n answers question n (DEC-29 is the customer-record half of question 28). The Who column carries the tag `[DECIDED by owner 22/12/2026]` or `[DECIDED by lead, owner may override]`. A rule cited in the body keeps its ID; the body already reflects each decision.

| DEC | Date | Decision | Who |
|---|---|---|---|
| DEC-1 | 22/12/2026 | Scope: only customers, sites and contacts in P4a; billing organisations, purchasers, documents, areas and sub-sites come in later specs (Q1 a) | [DECIDED by lead, owner may override] |
| DEC-2 | 22/12/2026 | Zones: a site keeps only the postal code and a free-text zone override name plus reason; the zone module comes later (Q2 a) | [DECIDED by lead, owner may override] |
| DEC-3 | 22/12/2026 | HTM Medico is master of the customer record; SAP integration is deferred to the end, SAP owns no field (Q3 a) | [DECIDED by lead, owner may override] |
| DEC-4 | 22/12/2026 | Numbers stay `CUS-nnnnn` and `SITE-nnnnn` (Q4 a) | [DECIDED by lead, owner may override] |
| DEC-5 | 22/12/2026 | `Prospect` is not a status; five statuses only (Q5 b) | [DECIDED by lead, owner may override] |
| DEC-6 | 22/12/2026 | Any status to any status with a mandatory reason, administrator only for status change and archive; Archive is a separate flag, not a status (Q6 a + c) | [DECIDED by lead, owner may override] |
| DEC-7 | 22/12/2026 | New site allowed for `Onboarding` and `Active`, refused for `Suspended`, `Inactive`, `Former Customer` (Q7 a) | [DECIDED by lead, owner may override] |
| DEC-8 | 22/12/2026 | Never hard delete customers, sites or contacts; archive, deactivate or anonymise only (Q8 a) | [DECIDED by lead, owner may override] |
| DEC-9 | 22/12/2026 | Only an explicit "Deactivate users" action (administrator, step-up, reason) deactivates a customer's users, consistent with identity DEC-31 (ALL users of the company, immediately); status changes and archive never do (Q9 d) | [DECIDED by lead, owner may override] |
| DEC-10 | 22/12/2026 | Customer and site names may be renamed at any time with audit (Q10 a) | [DECIDED by lead, owner may override] |
| DEC-11 | 22/12/2026 | Industry, classification, group, site type, payment terms are settings lists, initial values from the owner, maintained by administrator only (Q11 a + a) | [DECIDED by lead, owner may override] |
| DEC-12 | 22/12/2026 | SAP id unique when present; UEN unique when present; "Company ID" is the UEN (one field); same name plus postal code warns and allows with confirm (Q12 a, a, a, a) | [DECIDED by lead, owner may override] |
| DEC-13 | 22/12/2026 | Only `Inactive` stops jobs and cancels open ones; site status change and archive by administrator only (Q13 a + b) | [DECIDED by lead, owner may override] |
| DEC-14 | 22/12/2026 | A customer status change does not change its sites' status (Q14 a) | [DECIDED by lead, owner may override] |
| DEC-15 | 22/12/2026 | Roles `primary`, `billing`, `emergency`, `service`, `purchasing`, plus site roles `main_pic`, `pic`, `site_representative`; one primary per customer, one main PIC per site; a deactivated contact may be reactivated (Q15 a, yes) | [DECIDED by lead, owner may override] |
| DEC-16 | 22/12/2026 | The customer role has NO access in this module; a portal comes later with its own spec; customer-audience endpoints, permissions, scoping and tests removed (Q16 a) | [DECIDED by owner 22/12/2026] |
| DEC-17 | 22/12/2026 | Service owner is its own optional field per site (Q17 a) | [DECIDED by lead, owner may override] |
| DEC-18 | 22/12/2026 | All customers and sites are companies at business addresses: plaintext business data, indexed; individual customers need a spec change first (Q18 a) | [DECIDED by owner 22/12/2026] |
| DEC-19 | 22/12/2026 | Working days and hours are free text; PPE is a yes/no flag (Q19 a + c) | [DECIDED by lead, owner may override] |
| DEC-20 | 22/12/2026 | Import customers, sites and contacts; partial commit with an error report; create only; administrator only (Q20 c + e + f + h) [PROPOSED] | [DECIDED by lead, owner may override] |
| DEC-21 | 22/12/2026 | No NRIC/FIN use and no design in P4a; revisit with the contracts spec and the DPO gate (Q21 a) | [DECIDED by lead, owner may override] |
| DEC-22 | 22/12/2026 | When an owner staff user leaves, the id stays and an administrator report lists the orphans; no block, no bulk tool (Q22 a) | [DECIDED by lead, owner may override] |
| DEC-23 | 22/12/2026 | Technicians see nothing until service visits exist; all staff with a read permission see all customers and sites (Q23 a + d) | [DECIDED by lead, owner may override] |
| DEC-24 | 22/12/2026 | Export contains no personal columns, masked or not; administrator only (Q24 a + e) | [DECIDED by lead, owner may override] |
| DEC-25 | 22/12/2026 | Neither auditor nor manager can reveal masked contact data (Q25 a) | [DECIDED by lead, owner may override] |
| DEC-26 | 22/12/2026 | Contact names are encrypted and not searchable; staff find contacts through the customer or site, or by exact phone or email via blind index (Q26 a) | [DECIDED by owner 22/12/2026] |
| DEC-27 | 22/12/2026 | Reveal rate limit 30 per hour per user (Q27 a) | [DECIDED by lead, owner may override] |
| DEC-28 | 22/12/2026 | A contact is anonymised 12 months after deactivation (Q28 a) | [DECIDED by owner 22/12/2026] |
| DEC-29 | 22/12/2026 | Customer company records are kept indefinitely as the business ledger (Q28 e) [PROPOSED] | [DECIDED by lead, owner may override] |
| DEC-30 | 22/12/2026 | Customer and site phone, mobile and email are revealable exactly like contacts: `contact.reveal`, step-up, reason, audited, shared limit of 30 per hour per user | [DECIDED by owner 22/12/2026] |
| DEC-31 | 22/12/2026 | Site access and delivery notes need `site.read_notes` and an audit entry per view; no step-up and no reason | [DECIDED by owner 22/12/2026] |
| DEC-32 | 22/12/2026 | Site status is required on create; naming a new main PIC demotes the previous one; an archived customer cannot receive a new site | [DECIDED by lead, owner may override] |
| DEC-33 | 22/12/2026 | A rename (or a billing postal code change) repeats the duplicate-customer check as C8 requires: 409 `customer.duplicate_customer` unless `confirmDuplicate=true`, as on create; the owner-orphans report is a capped, unpaged exception that says when it is cut; reactivating a contact never restores the primary or main PIC role | [DECIDED by lead, owner may override] |
| DEC-34 | 22/12/2026 | Giving the `primary` or `main_pic` role to a deactivated contact is refused with 422 `validation_failed` (field `roles`, code `contact_inactive`), so that reactivation can never bring a role back (follows K4 and DEC-33) | [DECIDED by lead, owner may override] |
| DEC-35 | 23/12/2026 | Import: a site row is a duplicate when customer, normalised name and postal code all match an existing site or an earlier row; uploading the same file again within 24 hours returns the first job and its report, also when that job failed | [DECIDED by owner 23/12/2026, relayed by lead] |
| DEC-36 | 23/12/2026 | Contact lookup is limited to 60 per hour per user, separate from the 30 reveals of DEC-27 and DEC-30 | [DECIDED by owner 23/12/2026, relayed by lead] |
| DEC-37 | 23/12/2026 | Export delivery: email to the requesting administrator with a short-lived link that still requires signing in and the export permission; no attachment and no personal data in the email; every download is audited | [DECIDED by owner 23/12/2026, relayed by lead] |
| DEC-38 | 23/12/2026 | First release: customers and sites are found by choosing what to search by (for example UEN or customer code) and typing the exact value; a search by company name comes with the search module (P3-05) | [DECIDED by owner 23/12/2026] |

Count: 4 questions decided by the owner (Q16, Q18, Q26, Q28 a); 24 questions plus the customer-record half of Q28 decided by the lead.

### Owner must confirm when approving
These lead-decided items carry privacy or business risk, so the owner confirms or overrides each explicitly:
1. DEC-9: "Deactivate users" is a deliberate administrator-only action with step-up, a reason and a typed confirmation, because it deactivates ALL users of the company immediately (identity DEC-31); status changes and archive never do it.
2. DEC-20: import of contacts (personal data) is in P4a, administrator only, partial commit, create only. [PROPOSED]
3. DEC-24: export carries no personal columns at all, and only the administrator may export.
4. DEC-25: auditors and managers can never reveal contact data (they see masked values only).
5. DEC-27: 30 reveals per hour per user; beyond that the user gets 429.
6. DEC-29: customer company and site records are never purged. [PROPOSED] The DPO also records the lawful basis for D01.

## Approval
Approved by: project owner (also DPO), in the session of 22/12/2026, answering "Approve, confirming all six" to the approval question, which listed the six lead decisions the owner confirmed: DEC-9 (deactivating a customer is an explicit action that deactivates all its users), DEC-20 (CSV import of customers, sites and contacts, create-only, administrator only, error report), DEC-24 (exports hold no personal columns, administrator only), DEC-25 (auditor and manager cannot reveal masked contact data), DEC-27 (30 reveals per hour per user), DEC-29 (customer company and site records kept indefinitely).
Date: 22/12/2026
Status: Approved.
