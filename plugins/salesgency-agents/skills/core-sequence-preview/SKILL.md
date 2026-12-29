---
name: core-sequence-preview
description: Prepare a three-touch sequence for human review only.
---

# Sequence Preview


## Instructions
Supply source evidence, the buyer role, and two email drafts plus a call note to stage a review. The MCP tool does not write or send messages. Show approvedRecipient=false and enrollment=BLOCKED_NO_SEND.

## Output
Look for `draft / enrollment` in the tool result. Preserve holds and source links.

## Gate
Research and preview only. No delivery connector, CRM write, test message, lead enrollment or sends.

## Description

Require a qualified account, eligible source signal and supported persona.

## Tools

- gtm_sequence_preview

Use this tool on the product's existing authenticated MCP connection. Report all holds. Caller-supplied excerpts are not independently verified by this tool. If Exa is not enabled, pass publisher/search candidates manually; never place account data or emails in a provider query. For the last step, keep sequence enrollment blocked and ask an authorized human to review the exact materials.
