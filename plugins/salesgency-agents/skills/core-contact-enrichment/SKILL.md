---
name: core-contact-enrichment
description: Search named buyer roles, confirm employer and role on a current company page, show indexed profile links only as navigation, and run one public DNS MX query per domain.
---

# Contact Enrichment


## Instructions
Search named buyer roles, confirm employer and role on a current company page, show indexed profile links only as navigation, and run one public DNS MX query per domain.

## Output
Look for `roles / mx` in the tool result. Preserve holds and source links.

## Gate
Domain MX is not mailbox verification. Never generate or expose an address in GTM Core, probe SMTP, or use a paid verifier.

## Description

Search named buyer roles, confirm employer and role on a current company page, show indexed profile links only as navigation, and run one public DNS MX query per domain.

## Tools

- gtm_contact_enrichment

Use this tool on the product's existing authenticated MCP connection. Report all holds. Caller-supplied excerpts are not independently verified by this tool. If Exa is not enabled, pass publisher/search candidates manually; never place account data or emails in a provider query. For the last step, keep sequence enrollment blocked and ask an authorized human to review the exact materials.
