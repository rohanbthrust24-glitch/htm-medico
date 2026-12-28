# 0010 Governance for AI-assisted development
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Junior developers plus Claude Code.
## Decision
Hooks block forbidden edits and unreviewed commits; CI is final; path-scoped rules; skills; agents with file ownership; spec gate; AI review before every commit; 1 reviewer, 2 for sensitive areas.
## Consequences
Local AI review depends on each developer's Claude login; CI review is authoritative.
## Alternatives considered
Bedrock-hosted review (revisit if central audit needed).
