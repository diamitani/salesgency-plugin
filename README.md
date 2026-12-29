# SalesGency Agents

Sales and go-to-market skills plus the SalesGency MCP server (`https://salesgency.com/api/mcp`). Everything drafts for your review. Nothing is sent or written to a CRM, and nothing is charged without you completing checkout.

## What's in it

| Skill | What it does | Plan needed |
|---|---|---|
| marketplace | Browse products and get a checkout link | No |
| skill-library | Find and run SalesGency skills | Searching no, running yes |
| prospect-pal | Public buying signals and a first-touch plan | Yes |
| enably | GTM setup and training plan | Yes |
| go-to-markus | n8n or Make workflow spec | Yes |
| core-company-prospecting | Candidate account list | Yes |
| core-company-research | Check a company against your requirements | Yes |
| core-signal-detection | Date-check buying signals | Yes |
| core-contact-enrichment | Check roles and domain mail records | Yes |
| core-sequence-preview | Review-ready outreach draft | Yes |

## Install in Claude Code

```
/plugin marketplace add diamitani/salesgency-plugin
/plugin install salesgency-agents@salesgency
```

## Plan and connection

The All Tools Plan is $19.99 a month with 200 agent runs: https://www.salesgency.com/membership
To use the paid tools, generate an MCP key on the membership page, then:

- Claude app: Settings, Connectors, Add custom connector, paste `https://www.salesgency.com/api/mcp`, choose API key.
- Claude Code: `claude mcp add --transport http salesgency-member https://www.salesgency.com/api/mcp --header "Authorization: Bearer YOUR_MCP_KEY"`

Full steps: https://salesgency.com/claude
