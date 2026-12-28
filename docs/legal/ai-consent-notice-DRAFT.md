# AI Assistant Notice and Consent: DRAFT

> **DRAFT. NOT LEGAL ADVICE.** Customer-facing text for the AI assistant on web chat, WhatsApp and voice. The owner accepted the risk of skipping lawyer review (plan §0.5); a Singapore lawyer review is still recommended before P8.5 and before go-live.
> **[OWNER INPUT]** marks anything the owner must decide. Square-bracket values are placeholders. This notice must match `docs/specs/pdpa-data-inventory.md` (D09 to D13, D20, D21) and the processor agreement; if those change, update this text and **raise the notice version**.
> Notice version: [NOTICE VERSION, for example v0.1]. Record this version with every consent (what, when, version, channel).

## 0. Notes for the team (not shown to customers)
- Show the notice **before the first message** (web chat), at **opt-in** (WhatsApp) and **at call start** (voice). Consent for recording must be given before recording starts.
- The AI must tell people it is an AI. Never ask for NRIC/FIN over chat, WhatsApp or voice.
- Customers who do not consent must still be able to reach a person: show the human option at the same step.
- **Translations required:** Mandarin Chinese, Malay and Tamil versions of every text below (short and full notices, voice script, withdrawal replies, error and refusal lines). Native speakers review them; the evaluation suite runs in all four languages (plan §10.5). Do not use machine translation without review. Tamil voice is offered only after speech quality is measured (plan §10.5); otherwise hand off to staff.
- **WhatsApp** needs approved message templates outside the 24-hour window, and the opt-in record (plan §10.3). Do not put sensitive data in templates.
- Open items that change the wording: retention periods (Inventory open question 2), overseas locations (open question 12), whether IP address is kept (open question 6), whether the spoken one-time code is recorded (open question 7).

## 1. Short notice (shown first, all text channels)

**Web chat banner (before first message):**
> You are chatting with an AI assistant for [COMPANY DISPLAY NAME]. It can answer questions, log a service request, check a request's status and, after you confirm, update some contact details or book a visit. We keep this chat and may process it with service providers outside Singapore. [Read how we use your data] · [Talk to a person instead]
> [ Agree and start chat ]  [ No thanks ]

**WhatsApp opt-in message (template, to be approved by Meta):**
> Hello, this is [COMPANY DISPLAY NAME]'s AI assistant. We will use your WhatsApp number and messages to help with AED service requests. Our providers may process them outside Singapore. Reply YES to agree, or HUMAN to reach a person. Details: [SHORT LINK]. Reply STOP any time to stop.

**Voice script (played at call start, then listens for yes/no):**
> Hello, you have reached [COMPANY DISPLAY NAME]. I am an AI assistant, not a person. This call is recorded and the recording is processed by service providers, some outside Singapore, to help with your request and to check quality. Say "yes" to continue, or say "agent" to speak to a person. Full details are at [SHORT LINK] or from our team.
> *If no consent:* "No problem. I will connect you to a person." (Do not record. Transfer, or give [OFFICE HOURS AND PHONE].)

## 2. Full notice (the page the short notice links to)

### 2.1 Who we are
[COMPANY LEGAL NAME] ("we", "HTM Medico") looks after AED (defibrillator) servicing in Singapore. Our assistant is run for us by [BUILDER NAME] and uses the service providers listed below. Our Data Protection Officer (DPO) is [DPO NAME], [DPO EMAIL], [DPO PHONE], [DPO ADDRESS].

### 2.2 When you are talking to an AI
The assistant is an AI. It is not a person. It can make mistakes. It does not give medical advice and cannot tell you that a device is safe or working. **In an emergency, call 995 immediately.** You can ask for a person at any time, and a staff member can join or take over a conversation.

### 2.3 What the AI can and cannot do
It can answer questions from our approved manuals and FAQs, create a service request, add a note, tell you the status of your own requests once we have checked who you are, and, after you confirm each change in plain words, update some contact details or book or reschedule a visit. It cannot delete anything, change prices, invoices or contracts, or see other customers' information. We never ask for your NRIC or FIN through the assistant.

### 2.4 What we collect and why
| What | Why |
| --- | --- |
| What you type, say or send (text, photos, files) | To answer you and handle your request |
| Your name, phone number or email, and your WhatsApp number or caller number | To identify you, send a one-time code to the contact we already hold, and reply |
| A one-time code check | To make sure we only share account information with the right person |
| Call recordings and transcripts (voice only) | To help with your request, and to check the quality and safety of the AI |
| The notice version you agreed to, and when | To prove your choice |
| Technical data such as time, channel and session id [OWNER INPUT: IP address kept or not] | Security, abuse prevention, fixing faults |

We use this only to provide AED service support, to keep records of our service, and to check and improve the safety of the assistant. **[OWNER INPUT]** confirm purposes, and whether any use for improving the service beyond safety review is intended.

### 2.5 Who receives it, and overseas processing
We store your data on servers in Singapore (Amazon Web Services, Singapore). **[OWNER INPUT: keep this sentence only once the AWS region is confirmed; the plan assumes ap-southeast-1]** To run the assistant we also send limited data to providers that may process it **outside Singapore**:

| Provider | What for | What they receive |
| --- | --- | --- |
| Anthropic | The AI that writes replies | Your messages or call transcript, with NRIC/FIN and card-like numbers removed first |
| OpenAI | Understanding your question to find the right manual or FAQ | Your question, with NRIC/FIN and card-like numbers removed first |
| Meta (WhatsApp) | Delivering WhatsApp messages | Your number and messages (WhatsApp channel only) |
| Vonage | Phone numbers and call audio | Caller number and call audio (voice only) |
| [SPEECH PROVIDER, TBD] | Turning speech into text and text into speech | Call audio (voice only) |
| Cloudflare | Website security and delivery, bot checks | Web traffic, including chat messages passing through it |

Countries: [LIST COUNTRIES, OWNER INPUT]. **[OWNER INPUT: say this only once the provider agreements are signed:]** We have agreements with these providers that require them to protect your data to a standard comparable to Singapore's PDPA. Our providers are not allowed to use your content to train their AI models. **[OWNER INPUT]** state this only after each provider's written terms confirm it.

### 2.6 How long we keep it
- Chat and WhatsApp conversations: [OWNER INPUT: period], then anonymised.
- Call recordings and transcripts: [OWNER INPUT: period], then deleted or anonymised.
- Service requests and account records: [OWNER INPUT: period].
- Records of your consent: [OWNER INPUT: period].
- Backups: [OWNER INPUT: period]; data you ask us to erase may remain in backups until they expire and is not used.

### 2.7 Your choices and rights
- **Withdraw consent** at any time (see 3). Withdrawing does not affect what we did before. Some services may not be possible without the assistant's processing, but you can always use a person: [PHONE / EMAIL / HOURS].
- **Ask to see, correct or erase** the personal data we hold about you: contact the DPO. We will reply within the time the law requires. **[OWNER INPUT]** state our response target.
- **Complain:** contact the DPO first. You may also contact the Personal Data Protection Commission (PDPC).
- Keep your data safe: do not share one-time codes, passwords or other people's details through the assistant.

### 2.8 How we protect your data
Encrypted in transit and at rest, access limited to authorised staff, access to personal data is recorded, and AI actions are recorded and can be reviewed. If a data breach happens that the law says we must report, we will tell the PDPC and affected people as required.

### 2.9 Contact
DPO: [DPO NAME] · [DPO EMAIL] · [DPO PHONE] · [DPO POSTAL ADDRESS]
Deputy DPO: [DEPUTY DPO] (when named)
Human help: [PHONE] · [EMAIL] · [HOURS]

## 3. Withdrawing consent and talking to a person

| Channel | How |
| --- | --- |
| Web chat | Button "Talk to a person" and link "Stop using AI and request deletion of this chat" (AI action records may be kept in anonymised form, see the retention table); or write to [DPO EMAIL] |
| WhatsApp | Reply STOP to stop all AI messages; reply HUMAN to reach a person; email or call the DPO to withdraw consent and request deletion |
| Voice | Say "agent" at any time to be transferred; call [PHONE] or write to [DPO EMAIL] to withdraw consent for recording and request deletion |
| Any | Write to the DPO. We confirm in writing, record the withdrawal, stop the processing that depends on that consent, and tell any provider that must stop too. [OWNER INPUT: time to act] |

**Replies the assistant uses (fixed templates, translated):**
- On STOP or withdrawal: "Okay. I will stop using AI for your requests and will not message you through this assistant. A team member will help you instead. To ask us to delete your data, contact [DPO EMAIL]."
- On HUMAN or "agent": "I am connecting you to a team member now. [OFFICE HOURS TEXT]."
- On declining recording (voice): "No problem, I will connect you to a person. This call will not be recorded by the assistant."
- On emergency words: "If someone needs help now, call 995 immediately." (fixed script, not an AI answer)
- When unsure or out of scope: "I cannot help with that here. Let me connect you to our staff."

## 4. Consent record (what the system stores per person)
Purpose (AI assistance, call recording), channel, timestamp, notice version, language shown, yes/no, withdrawal time. Stored as Inventory D03 (append-only). A change in this text creates a new version; people shown an older version are asked again when the change is material. **[OWNER INPUT]** define "material".

## 5. Translations checklist
| Text | English | Mandarin | Malay | Tamil |
| --- | --- | --- | --- | --- |
| Web chat banner | draft | required | required | required |
| WhatsApp opt-in template (each language needs its own Meta approval) | draft | required | required | required |
| Voice script | draft | required | required | required, only after speech quality check |
| Full notice | draft | required | required | required |
| Fixed replies (section 3) | draft | required | required | required |
Each translation is reviewed by a native speaker and carries the same notice version number as the English text.
