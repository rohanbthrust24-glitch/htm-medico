# 0009 AI intake channels
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Web chat, WhatsApp (Meta Cloud API), voice (Vonage), third-party API create tickets and can change customer data and book visits.
## Decision
One agent runtime, one tool gateway; model untrusted; verified identity; confirmations; caps; kill switches; red-team gate; Claude via Anthropic API, OpenAI embeddings, Qdrant.
## Consequences
Highest-risk feature; ships last behind an approved threat model.
## Alternatives considered
Vendor-hosted agents (declined).
