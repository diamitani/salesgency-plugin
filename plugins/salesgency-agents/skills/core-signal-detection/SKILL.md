---
name: core-signal-detection
description: Search current industry and employer job pages for relevant events.
---

# Signal Detection


## Instructions
Search current industry and employer job pages for relevant events. Optionally supply one bounded Exa Search Lite discovery result after free-tier approval. Match the employer, source, exact title and publication date. Dedupe account, signal type, source and date. A candidate event within 30 days queues human verification; stale, future, undated or ungrounded signals hold.

## Output
Look for `signals` in the tool result. Preserve holds and source links.

## Gate
Do not infer buying intent or write a task into a CRM.

## Description

Search current industry and employer job pages for relevant events.

## Tools

- gtm_signal_detection

Use this tool on the product's existing authenticated MCP connection. Report all holds. Caller-supplied excerpts are not independently verified by this tool. If Exa is not enabled, pass publisher/search candidates manually; never place account data or emails in a provider query. For the last step, keep sequence enrollment blocked and ask an authorized human to review the exact materials.
