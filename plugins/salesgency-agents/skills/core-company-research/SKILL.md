---
name: core-company-research
description: Check one company against the requirements you set, using excerpts from pages that company publishes.
---

# Company Research

Tool: `gtm_company_research`

## Input (all required)
- `query`, `company`, `domain` (for example `acme.com`)
- `mustHave`: 1 to 8 requirements
- `findings`: up to 16 items of `criterion`, `excerpt`, `url`. The `criterion` must repeat a `mustHave` line, and the `url` must be on the company's own domain.

Open each page before quoting it. The tool does not open pages, so never pass an excerpt you have not read.

## Result
`REVIEW_SOURCE_MATCHES` means every requirement has a source for a person to check. `HOLD_MISSING_CRITERIA` means some do not; name them. Never infer revenue, volumes or decision rights.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
