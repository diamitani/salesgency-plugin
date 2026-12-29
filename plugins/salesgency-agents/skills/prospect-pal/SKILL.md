---
name: prospect-pal
description: Prospect Pal is the SalesGency prospecting agent (inbound and outbound). Use it when the user wants to find leads, research accounts, spot buying signals (funding rounds, sales-leadership hires, SDR hiring, tech-stack changes) or draft a first touch. Runs through the SalesGency MCP server tool run_prospect_pal.
---

# Prospect Pal

Prospect Pal finds real, current buying signals and turns them into a plan. It never invents leads, quotes or signals: every signal it returns is a public item it actually fetched, with a link. Open the link before relying on it, since a search can return loosely related news.

## When to use

- "Find me companies that just raised / just hired a VP of Sales / are hiring SDRs / switched CRM."
- "Research this account before I reach out."
- "Draft a first touch for this segment."
- Anything inbound triage or outbound prospecting.

## How to run it

Call the MCP tool `run_prospect_pal` with:

- `prompt` (required): who to prospect and on what trigger. Specific beats broad: "B2B SaaS, 50-500 staff, that just hired a VP of Sales" works; "find leads" does not.
- Optional `company`, `offer`, `icp` to override the workspace context stored in the user's MCP key.

## How to present the result

- Lead with the signals, each with its link and date. Say plainly when there are none.
- Then the recommended engine and build plan.
- Keep the approval boundary visible: Prospect Pal drafts; the human reviews and sends. Nothing is sent, enrolled or written to a CRM by the run.

## Style

Plain words, no hype. The first-touch guidance always grounds the opener in a real signal. If no signal matched, suggest a sharper buyer, market or trigger instead of a generic template.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
