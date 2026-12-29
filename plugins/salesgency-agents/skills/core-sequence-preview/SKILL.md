---
name: core-sequence-preview
description: Stage a short outreach sequence (email, call note, follow-up) against evidence for human review. Never sends.
---

# Sequence Preview

Tool: `gtm_sequence_preview`

## Input (all required)
- `company`, `domain`, `mustHave`, `findings` (as in company research)
- `event`: one signal with `kind`, `title`, `url`, `excerpt`, `publishedDate` within 30 days
- `persona`, `subject`, `firstEmail`, `callNote`, `followup`. Keep each email under 100 words.

## Result
`DRAFT_ONLY` returns the draft. `HOLD_MISSING_CRITERIA`, `HOLD_SIGNAL` or `HOLD_EMAIL_LENGTH` mean fix that first. Enrollment always shows `BLOCKED_NO_SEND`: the user reviews and sends from their own tools.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
