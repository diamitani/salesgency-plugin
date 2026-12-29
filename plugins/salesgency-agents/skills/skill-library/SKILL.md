---
name: skill-library
description: Find and run a SalesGency sales skill, workflow or template. Use when the user asks what SalesGency skills exist, or wants help with outreach, sequencing, CRM, research, meetings or pipeline work using a SalesGency skill.
---

# Skill Library

## Steps
1. Call `list_skills` with a short `query` (for example "outreach" or "crm"). Searching needs no account.
2. Show the closest matches with their names and links.
3. When the user picks one, call `use_skill` with its `id` and the `task` in plain words. It returns the skill's instructions and the names of its files.
4. Call `get_skill_file` with the `id` and `path` only for files the task needs.
5. Carry out the task with those instructions. Keep every send, CRM write and purchase waiting for the user's approval.

## Access

Needs the SalesGency All Tools Plan ($19.99 a month, 200 agent runs a month): https://www.salesgency.com/membership. If the tool asks for a key or sign-in, say so plainly and send the user to https://salesgency.com/claude for the connection steps. Never ask them to paste a key into the chat. Do not make up a result in place of the tool.
