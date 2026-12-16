---
title: "Gojiberry"
date: 2026-12-14
enableToc: true
openToc: true
tags: ["tool", "sales", "outbound", "linkedin", "lead-generation", "mcp", "automation"]
type: tool
sources: ["_raw/processed/2026-12-14_gojiberry-claude-linkedin-mcp.md"]
agent-created: true
homepage: "https://gojiberry.ai/"
summary: "Commercial B2B outbound platform (YC P26): intent signals, one sending agent per rep on their own LinkedIn and inbox, lead database and enrichment, driven from Claude over MCP"
---
# Gojiberry

A commercial B2B outbound platform (YC P26). It spots prospects showing buying intent and runs LinkedIn and email sequences from each sales rep's own account. I know it only from the vendor's own pages; I have not used it.

## Links
### Description

- **Signals:** competitor engagement, website visitors, keyword posts, hiring, funding, job changes, lookalikes, tech stack; up to 15 per agent
- **Agents:** one per LinkedIn account, optionally with an inbox (Gmail, Google Workspace, Outlook, Microsoft 365, with warm-up ramp)
- **Review Mode** and a Copilot review queue; **Uni-Box** for replies with AI-drafted answers
- **Targeting:** Additional Criteria (soft) and Mandatory Keywords (hard filter)
- **Extras:** lead database (~800M, claimed), email waterfall over 15+ sources plus phone numbers, AI voice messages in a cloned voice, AI message templates
- **Integrations:** HubSpot, Pipedrive, Attio, Slack
- **MCP:** `https://mcp.gojiberry.ai/mcp`, for Claude and, the vendor says, ChatGPT, Grok and Codex

### Download or use

[app.gojiberry.ai](https://app.gojiberry.ai/registration) — free trial; teams of 5+ go on a Custom plan. I have no price figures.

## Reasoning for

A ready-made sending and signal layer when a team wants intent-based outbound without building it. The full workflow is in [[LinkedIn Outbound from Claude via MCP — Sales Team Playbook]].

Before using it: the source article does not say how it sends from a LinkedIn account, and addresses neither LinkedIn's terms on automation nor Polish consent rules for cold email. I have not checked whether either applies; see [[Open Hive Sales Playbooks#⚠️ Where they break|Where they break]].

## Alternatives considered

- [[Open Hive]] — open-source agent runtime with its own [[Open Hive Sales Playbooks|sales playbooks]]
- [[Clay]] — enrichment and outbound platform
- Building it: the [[Autonomous Sales Agent Playbook]] stack, where Gojiberry is only the signal detector

## Resources

- [gojiberry.ai](https://gojiberry.ai/)
- [Connect Claude to LinkedIn via MCP — team playbook](https://gojiberry.ai/how-sales-teams-connect-claude-to-linkedin-mcp)

---
Template: [[templates/tool]]
