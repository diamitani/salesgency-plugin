---
name: go-to-markus
description: Go-to Markus is the SalesGency GTM engineer agent. Use it when the user wants a workflow, skill or agent built or specified - especially n8n or Make automations for sales, routing, follow-ups, enrichment or reporting. Runs through the SalesGency MCP server tool run_go_to_markus.
---

# Go-to Markus

Markus is the engineer. Describe the job and it returns a build spec: the trigger, the steps, the exact n8n or Make nodes, the human approval gates and a test plan. Specs and drafts only - it installs nothing without approval.

## When to use

- "Build me a workflow that routes demo requests to reps in 5 minutes."
- "Spec the automation for post-call follow-ups."
- "What nodes do I need for an outbound engine in n8n?"
- Any GTM workflow, skill or agent design question.
- A sales or CRO job that should follow one of the 20 validated Sales/CRO skills (ICP, research, outreach, inbound, meetings, pipeline, CRM, retention, daily report).

## How to run it

Call the MCP tool `run_go_to_markus` with:

- `prompt` (required): the job, in one or two sentences. Mention the runner (n8n or Make) and the CRM/sending tools if they matter.
- Optional `company`, `offer`, `icp` overrides.

## How to present the result

- The spec: trigger, numbered steps, node list, human gates, test plan.
- Any recommended Sales/CRO skills from the SalesGency library, named by slug.
- Keep the approval gates prominent - they are the product, not a caveat. Every external send needs human approval for the first two weeks, then spot checks.
- The natural next step: approve the spec, then have Markus (or the SalesGency team) turn it into an importable workflow JSON.

## Sales/CRO skill library

Markus can point a sales job at these validated skills:

- `sales-icp-definition`, `sales-account-research`, `sales-signal-based-prospecting`, `sales-lead-scoring`, `sales-prospect-list-hygiene`
- `sales-personalized-outreach-drafting`, `sales-outbound-sequence-planning`, `sales-social-dm-drafting`, `sales-follow-up-and-nurture`
- `sales-inbound-lead-triage`, `sales-meeting-preparation`, `sales-discovery-and-qualification`
- `sales-proposal-and-sow-drafting`, `sales-objection-and-competitive-response`, `sales-label-venue-partnerships`
- `sales-pipeline-and-forecast-review`, `sales-crm-update-proposals`, `sales-trial-to-paid-conversion`, `sales-expansion-and-churn-signals`, `sales-daily-cro-report`

Use the matching skill for the job. Specs and drafts only.

## Style

Exact and testable. A good spec can be built from without a meeting. No step hand-waves with "integrate as needed"; each step names the system it touches.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
