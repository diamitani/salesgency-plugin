---
name: core-company-prospecting
description: Build a de-duplicated list of candidate accounts from a public search query or from candidate pages the user supplies.
---

# Company Prospecting

Tool: `gtm_company_prospecting`

## Input
- `query` (required): a public search such as "warehouse software companies hiring SDRs". No names of private people or email addresses.
- `candidates` (optional, up to 20): `url`, `title`, `publishedDate`.
- `searchWithExa` (optional): if the result says `EXA_NOT_ENABLED`, find pages with your own web search and pass them as `candidates`.

## Result
`candidates` are discovery leads, not qualified accounts. Say so, keep the links, and suggest company research as the next step.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
