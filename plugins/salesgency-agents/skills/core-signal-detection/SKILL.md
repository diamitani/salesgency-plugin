---
name: core-signal-detection
description: Date-check and de-duplicate buying signals such as hiring, funding or leadership changes into a review queue.
---

# Signal Detection

Tool: `gtm_signal_detection`

## Input
- `query` (required)
- `signals` (up to 20): `kind`, `title`, `url`, `excerpt`, `publishedDate` (YYYY-MM-DD). The `excerpt` should contain the title text exactly as published.

## Result
- `REVIEW_DATE_AND_PUBLISHER`: dated within 30 days; a person should confirm the date and publisher.
- `HOLD_TITLE_NOT_IN_EXCERPT`, `HOLD_UNDATED`, `HOLD_STALE_OR_FUTURE`: report the hold and why.

A signal is not proof of buying intent. Nothing is written to a CRM.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
