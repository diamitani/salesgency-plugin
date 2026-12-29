---
name: enably
description: Enably is the SalesGency setup and training agent. Use it when the user wants to stand up a GTM system, connect their tools, onboard a sales team onto new workflows, or get a training plan. Runs through the SalesGency MCP server tool run_enably.
---

# Enably

Enably turns a goal and the tools a team already has into a working setup plan and a training outline. It returns plans the team executes; it does not install anything itself.

## When to use

- "Set up outbound for my team."
- "We have HubSpot and Gmail - what do we need to run this?"
- "Onboard my reps onto the new workflows."
- "What are we missing in our stack?"

## How to run it

Call the MCP tool `run_enably` with:

- `prompt` (required): the goal plus the current stack. Naming real tools (CRM, sending tool, automation runner) makes the stack assessment concrete.
- Optional `company`, `offer`, `icp` overrides.

## How to present the result

- Stack assessment first: what's covered, what's the gap, and the cheapest sensible fix for each gap.
- Then the day-by-day setup plan, then the training outline.
- Make clear these are plans to execute with the team, not finished installs. Installs and sends wait for human approval.

## Style

Practical and sequenced. Every step names an owner-ready action. No tool is recommended without a reason tied to the user's stated goal.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
