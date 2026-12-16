---
title: "Autonomous Sales Agent Playbook"
date: 2026-04-14
enableToc: true
openToc: true
tags: ["knowledge", "info", "business", "ai", "agents", "sales", "automation", "lead-generation"]
type: knowledge-note
sources: ["_raw/processed/2026-04-14_Autonomous_Sales_Agent_Playbook.md", "_raw/processed/2026-11-27_open-hive-playbooks.md", "_raw/processed/2026-12-14_gojiberry-claude-linkedin-mcp.md"]
agent-created: true
summary: "Playbook for building autonomous AI sales agents replacing $1.4k/mo SaaS stacks with ~$20/mo agent architecture"
---

# Autonomous Sales Agent Playbook

## 🗒️ Description
A playbook by Romàn from [gojiberry.ai](https://gojiberry.ai/) — how to replace a traditional marketing stack (\$1,400+/mo) with a single autonomous sales system for ~\$20/mo. It's not about a chatbot — it's an always-on operator that handles speed-to-lead, context research, and follow-up without a human in the loop.

## 🚀 Key Insight: Speed-to-Lead
- Average lead response time: **47 hours** (Harvard Business Review, 2,241 firms)
- A response within 5 minutes = **21x higher chance** of qualification vs. 30 min
- The agent answers in < 2 minutes, follow-up rate ~100%

> [!contradiction] Replies without a human, or drafts only
> Earlier: the agent handles follow-up "without a human in the loop" and answers a lead in under 2 minutes (source: _raw/processed/2026-04-14_Autonomous_Sales_Agent_Playbook.md)
> New: Open Hive's Reply Handler & Meeting Booker says "Do NOT auto-send any reply. Save everything as drafts" and flags objections for review; speed comes from the draft being ready, not from sending (source: _raw/processed/2026-11-27_open-hive-playbooks.md)

> [!contradiction] The same author now keeps the rep in the loop
> Earlier: follow-up runs "without a human in the loop" (source: _raw/processed/2026-04-14_Autonomous_Sales_Agent_Playbook.md)
> New: Romàn's team playbook of 2026-12-07 gives each reply an AI-drafted answer and "the rep decides what to send"; Review Mode holds every lead and message for approval, and the team chooses when to relax it (source: _raw/processed/2026-12-14_gojiberry-claude-linkedin-mcp.md)

## 🧩 Architecture — 4 components

| Component | Role | Tool |
|-----------|------|-----------|
| **Eyes** | Detection of high-intent signals | [Gojiberry.ai](https://gojiberry.ai/) |
| **Body** | Workflow execution, data movement | OpenClaw (self-hosted) |
| **Brain** | Context analysis, writing messages | Claude (Anthropic API) |
| **Memory** | Lightweight CRM | Markdown files (1 file = 1 lead) |

## 🎨 Context Engine — 4 phases
1. **Signal Detection** — continuous listening for intent signals (comments, DMs, inbound)
2. **Research Loop** — before the agent writes a word, it gathers context: profile, company, recent news, pain points → JSON dossier
3. **Intent Triage** — lead prioritization:
   - P0: Buyer / call request → immediate reply
   - P1: Product inquiry / service interest → qualify + value prop
   - P2: Networking → draft a gentle decline
   - P3: Spam → ignore
4. **Copywriting Engine** — personalized messages grounded in the collected context

## 📒 File-Based CRM
- One Markdown file per lead
- Folders as stages (state machine): `new/` → `qualified/` → `contacted/` → `won/` / `lost/`
- Zero vendor lock-in, readable forever

## 🧩 5 Workflow Arsenal
1. **Outbound campaign builder** — building outbound campaigns
2. **Inbound content monitor** — monitoring inbound content
3. **Trial-to-paid nudger** — trial → paid conversion
4. **Win-back agent** — recovering lost customers
5. **Market intel briefing** — market briefing

## ☘️ Cost Comparison

| | Old way (Human + SaaS) | Agent stack |
|---|---|---|
| Response time | ~47h | < 2 min |
| Follow-up rate | ~30% | ~100% |
| Monthly cost | ~\$1,447/mo | ~\$20/mo |
| Maintenance | High | Low |

Stack: GoHighLevel (\$297) + Zapier (\$74) + Calendly (\$16) + Mailchimp (\$60) + VA (\$1,000) = **\$1,447/mo**
Agent: OpenClaw (\$0) + TidyCal (\$29 lifetime) + Resend (\$0) + Claude API (~\$15) + VPS (~\$5) = **~\$20/mo**

## 🧩 The approval-first counterpart (2026-11-27)

[[Open Hive Sales Playbooks]] cover the same ground — signal detection, research, triage, copy, a file-or-table CRM — but stop at a draft. The Reply Handler sorts each reply into seven classes (interested, not now, wrong person, objection, unsubscribe, out of office, question) and maps each to a next step: interested → a time slot with the booking link, objection → a draft flagged for my review, unsubscribe → off every sequence at once. My own agent repos follow that model, not the one above ([[Open Hive Playbooks — Fit for My Agent Systems]]).

## 🧩 The newer team design (2026-12-07)

[[LinkedIn Outbound from Claude via MCP — Sales Team Playbook]] is the same author's later version, built for a team of SDRs: [[Gojiberry]] no longer only detects signals, it also sends, from one agent per rep on the rep's own LinkedIn account and inbox, and Claude drives it over MCP. No OpenClaw and no Markdown CRM; meetings sync to HubSpot, Pipedrive or Attio.

## 🔗 Links
- [[LinkedIn Outbound from Claude via MCP — Sales Team Playbook]] · [[Gojiberry]]
- [[Open Hive Sales Playbooks]] · [[Open Hive]] — the approval-first version of the same stack
- [[AI/KNOWLEDGE/INFO/Agentic Coding|Agentic Coding]] — related concept of AI agents in development
- [[BUSINESS/TOOLS/Make|Make]], [[BUSINESS/TOOLS/n8n|n8n]] — alternative automation platforms mentioned in comparison

## 📖 Further reading
- [gojiberry.ai](https://gojiberry.ai/) — autonomous sales agent platform
- [OpenClaw](https://openclaw.com/) — open-source workflow execution engine
- Source: Notion playbook by Romàn (gojiberry.ai co-founder)

---
Template: [[templates/knowledge_note_info]]
