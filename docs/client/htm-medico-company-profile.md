# HTM Medico: company and client profile (from the public website)

Source: https://www.htmmedico.com.sg/ and its pages, read on 22/12/2026. Everything here is quoted or
summarised from public pages; nothing is invented. Where the site was unclear it says so. This is
**business evidence for specs**, not a requirement list: a module spec still needs owner approval
before any of it becomes a rule (CLAUDE.md spec gate).

Rules for using this file:
- Client logos in `logos/clients/` are third-party trademarks shown on HTM Medico's site. Keep them as
  evidence only. Do **not** put them in the application, demos, fixtures or marketing without the
  owner's written confirmation that HTM Medico may use them.
- Testimonials on the site name private individuals. Their names are deliberately **not** copied here (PDPA).
- Fixtures and seed data stay fictional; never seed these real client names.

## 1. The company

| Item | Value (as published) | Page |
|---|---|---|
| Legal name | HTM Medico Pte Ltd (logo reads "HTM MEDICO PTE. LTD.") | home, structured data |
| Founded | 2010 | home, about-us |
| Name meaning | HTM = "Help The Masses" | about-us |
| Slogan | "Brighter Health, Brighter Life!" | about-us |
| Positioning | "Singapore's No. 1 AED specialist / distributor", "100% Focus on AED and CPR Solutions", "over 15 years" in the market, "Largest AED Installation based in Singapore" | home, about-us |
| Address | 625 Aljunied Road #04-05A, Aljunied Industrial Complex, Singapore 389836 | home footer, structured data |
| Phone | (65) 6744-5911 | footer |
| Fax | (65) 6748-2718 | leasing page |
| Email | sales@htmmedico.com.sg | footer |
| Office hours | Monday to Friday, 09:00 to 18:00 (from the site's structured data) | home |
| Map position | 1.3251366, 103.8788316 | structured data |
| Social | Facebook `htmmedico`, Instagram `htmmedico`, LinkedIn `company/htm-medico`, YouTube channel | home |
| Logo (website) | `logos/htm-medico-logo-website.png` (320×132), favicon `logos/htm-medico-favicon.png` | home |

The app already uses the logo extracted from the reference prototype (`apps/web/src/assets/htm-medico-logo.png`,
"HTM MEDICO / SAFE LIFE"); the website logo is kept here for comparison only.

Install-base claims on the about-us page: **2,500 HeartSine 500P units in all Singapore schools** and
**1,850 HeartSine 500P units in all Singapore Army camps**. News (23/11/2026): "50 SMRT buses equipped
with life-saving defibrillators" (article body not read).

## 2. Notable clients (logos shown on the site)

The about-us page groups logos under: **Government Organizations**, **Hotel, Entertainment & Residential**,
**Office, Bank and Others**, **Schools**, each followed by "And More...". The page does not tag each logo
with its group, so the grouping below is ours, by the organisation's obvious sector.

| Sector (our grouping) | Organisations shown |
|---|---|
| Government and statutory boards | Ministry of Education, Ministry of Health, Ministry of Manpower, MINDEF, National Parks, National Environment Agency, People's Association, Singapore Civil Defence Force (SCDF), Singapore Prison Service, Parliament of Singapore, PUB, JTC Corporation, Sport Singapore |
| Utilities, transport, aviation | SP Group, SMRT Taxi, Changi Airport Group, Jewel Changi Airport |
| Hotel, entertainment, residential, attractions | Marina Bay Sands, Swissotel, Gardens by the Bay, National Gallery Singapore, Downtown East, Singapore Turf Club, Studio M, SAFRA, Jumbo Seafood |
| Office, bank and others | DBS Bank, UOB, Maybank, UBS, CapitaLand, Certis, Amazon, Grab, Federal Express, Twitter, Mediacorp, Johnson Controls, Schindler, Kajima, Sheng Siong, Nestle, GlaxoSmithKline, Pfizer, Novartis |
| Schools and education | National University of Singapore, Singapore Institute of Technology, Singapore Polytechnic, Temasek Polytechnic, Ngee Ann Polytechnic, Republic Polytechnic, ITE, Canadian International School, NTUC LearningHub, Nanyang Technological University (NTU), Singapore Management University (SMU), Singapore University of Social Sciences (SUSS) |
| Religious organisations | Church of Our Saviour, Heart of God Church, Masjid Al-Muttaqin, Palelai Buddhist Temple |
| Health and community | Singapore Heart Foundation, St John Singapore |

The home page also has a "NOBLE CLIENTS" logo strip of 13 logos (saved in `logos/clients/`).
Total: 63 organisations. Where a logo had no alt text, the name was read from the image (Certis, National Gallery
Singapore, Schindler, Sheng Siong, Singapore Institute of Technology) or inferred from its file name (for example
MINDEF, SP Group, Maybank, NTU, SMU, SUSS); those inferred names were not checked against the image.
Organisations named only as event hosts (not clients): National Fire and Emergency Preparedness Council
(NFEC), Singapore Heart Foundation (Project Heart 2026).

Testimonials (names omitted): buyers mention HeartSine 350P and LIFEPAK CR2 purchases, onsite CPR/AED
training for staff after purchase, fast delivery, and buying **through a reseller** ("thru Yeap Medical").

## 3. What HTM Medico sells and services

| Line | Items named on the site |
|---|---|
| AEDs | HeartSine AED (samaritan PAD 350P, 360P, 500P mentioned), LIFEPAK CR2, PRIMEDIC HeartSave Y Series, PRIMEDIC HeartSave myPAD |
| AED accessories | AED floor cabinet, AED bracket, first aid respondent kit, 2-way double-sided AED sign, flat AED sign, AED directional sign, HeartSine paediatric cartridge, HeartSine adult cartridge |
| Training equipment | HeartSine trainers TRN-300/350/360/500, LIFEPAK CR2 training system, low-cost AED trainer, Brayden PRO / Junior / Baby CPR manikins |
| Other products | PulseOn Arrhythmia Monitor, first aid boxes (MOM guidelines), 2-fold stretcher, PPE (fire blanket, safety gumboots, insulative fireman boot, goggles) |
| Services | AED leasing program, annual AED preventive maintenance program, training courses, AED refresher sessions, 24/7 technical support (leasing) |

Training courses (from the enquiry form): CPR + AED Certification; Standard First Aid + AED Certification;
Basic Cardiac Life Support (BCLS) + AED Certification; Occupational First Aid; CPR & AED Refresher.
AED refresher sessions cover CPR, demonstrations on HeartSine, LIFEPAK CR2 and Primedic, and maintenance awareness.

## 4. AED leasing program (most system-relevant service)

- Price claim: "Starting from $2/day". Lease period: **1 year**, renewable ("flexible renewal terms").
- Package: AED unit, batteries, electrode pads, AED cabinet, signage and poster.
- Delivery, installation and commissioning included.
- Preventive **and** corrective maintenance; **annual review** (full yearly inspection and performance check).
- Unlimited consumables replacement (pads and batteries, after use or expiry).
- After an emergency use: data retrieval, replace pads, clean and check, return to ready state;
  "immediate equipment replacement"; help with legal and administrative steps.
- Fault: troubleshooting, repair or replacement unit.
- Public liability insurance up to S$1,000,000 included.
- 24/7 technical support.
- "Connectivity: IoT Monitoring": the AED sends status, self-test results and maintenance alerts to a central system.
- Training tiers: **Basic** (online AED awareness), **Premium** (online + onsite), **Premium+** (online,
  onsite and two AED & CPR certification trainings per year).
- Target settings listed: church, clinic, construction, dormitory, home use, hotel, logistics, mosque,
  nursing home, office, school, shopping mall, temple.

## 5. Preventive maintenance program

"Annual AED Preventive Maintenance Program": yearly check-up, battery and pad replacement, keeps the
device ready and up to date. No price, frequency beyond yearly, or response time is published.

## 6. How a client engages today (website forms)

All forms post to the website (WordPress Contact Form 7), not to any client portal. There is no client login.

| Form (page) | Fields (required marked *) |
|---|---|
| Request for quotation, also on preventive maintenance page | Company*, Name*, Email*, Phone*, Products* (HeartSine AED, LIFEPAK AED, Brayden Manikin, PulseOn Arrhythmia Monitor, CPR/AED Training Solutions, Preventive Maintenance, First Aid Supplies, Personal Protection Equipment, Others + free text), Subject, Message, How did you find us (6 checkboxes), Declaration (consent checkbox) |
| AED leasing (two forms) | Company*, Name*, Email*, Phone*, Request* (For Company / For Personal / For Event), How do you know us* (Google, Facebook, LinkedIn, Referral, Email, Others), consent to receive marketing |
| Training course | Company*, Name*, Email*, Phone*, Subject* (the five courses above), Message, How did you find us, Declaration (marketing consent) |

PDPA: the site footer states visitors consent to collection, use and disclosure under the site's
Personal Data Protection Policy (`/pdpa/`).

## 7. What this means for the system (input to future specs, not decided)

| Website fact | Where it would land | Status |
|---|---|---|
| Clients are organisations (government, hotels, banks, schools, malls, religious sites) with many sites | Customers/sites model (P4a) | Matches the approved spec (companies at business addresses, DEC on Q18) |
| "Home use" and "For Personal" leasing exist | Individual customers | **Owner decision 22/12/2026: companies only for now.** Home and personal leases stay outside the system until a later spec adds individual customers with full personal-data protection |
| Sales through resellers ("thru Yeap Medical") | Customer/partner relationship | Not in any spec; owner question |
| Lease: 1-year term, renewal, package contents, insurance, consumables, post-use replacement | Contracts and leasing (P7), inventory (P5), service visits (P6) | For the P7 spec |
| Annual inspection, pad/battery expiry and replacement | AED register (P4b), service visits/PM (P6) | For P4b/P6 specs |
| Post-use data retrieval and immediate replacement | AED activation/RMA (P6) | For the P6 spec |
| IoT monitoring of AED status and self-tests | Telemetry (P9), partner APIs (P8) | Consistent with the plan |
| Training courses and tiers | Not in the current plan | **Owner decision 22/12/2026: later phase.** Recorded as a future module; nothing changes in the current plan |
| Quote requests from the website | Quotations (P7), omnichannel intake (P8.5) | Website form could feed intake later |
| 24/7 technical support promise | Helpdesk SLA (P6) | Needs the SLA policy for leasing clients |
| Office hours Mon to Fri 09:00 to 18:00 | SLA working-hours calendar (P6) | Default calendar candidate |

## 8. Gaps (not on the site)

No client list per sector beyond logos; no SLA or response-time numbers; no maintenance price; no
warranty terms; no coverage area beyond Singapore. The sitemap listed in robots.txt returns 404.
Page footers say "© Copyright 2024" while news is dated 2026.
