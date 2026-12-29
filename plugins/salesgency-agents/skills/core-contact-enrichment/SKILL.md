---
name: core-contact-enrichment
description: Check named buyer roles against public pages and whether a company domain accepts mail. Does not find or verify individual email addresses.
---

# Contact Check

Tool: `gtm_contact_enrichment`

## Input
- `domain` (required)
- `contacts` (required, up to 12): `name`, `role`, `source` (an HTTPS page that shows the person in that role)
- `checkMx` (optional): one DNS lookup for the domain's mail records

## Result
`REVIEW_PUBLIC_ROLE_SOURCE` means a person should open the source and confirm it. A domain mail record does not mean any mailbox exists. Never guess or print an email address.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
