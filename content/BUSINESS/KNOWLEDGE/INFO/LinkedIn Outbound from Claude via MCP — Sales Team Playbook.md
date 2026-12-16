---
title: "LinkedIn Outbound from Claude via MCP — Sales Team Playbook"
date: 2026-12-14
enableToc: true
openToc: true
tags: ["knowledge", "info", "business", "sales", "outbound", "linkedin", "lead-generation", "claude", "mcp", "prompts"]
type: knowledge-note
sources: ["_raw/processed/2026-12-14_gojiberry-claude-linkedin-mcp.md"]
agent-created: true
summary: "Gojiberry's playbook for a 5+ SDR team: intent signals, one agent per rep, Claude over MCP drafting and reviewing, Gojiberry sending from each rep's LinkedIn and inbox, reps deciding — with a sequence, key prompts and a first-week rollout"
---
# LinkedIn Outbound from Claude via MCP — Sales Team Playbook

## 🗒️ Description

A playbook (2026-12-07) by Romàn, co-founder of [[Gojiberry]], for Heads of Sales with 5+ SDRs. The idea: stop sending more, contact the people who show buying intent, and run the whole team's LinkedIn and email outbound from Claude over MCP.

It is vendor marketing. Every result figure below is Gojiberry's own claim about its customers, and I have not checked any of them.

> [!warning] What the playbook leaves out
> It does not say how Gojiberry sends from a rep's LinkedIn account, and it says nothing about LinkedIn's terms on automation or about consent for cold email in Poland. I have not checked whether either applies here; [[Open Hive Sales Playbooks#⚠️ Where they break|Where they break]] has what I found for a similar setup.

## 🚀 Who does what

| Part | Job |
|------|-----|
| **Claude** | Clarifies the ICP, suggests signals, drafts messages, recommends follow-ups, reviews results |
| **MCP** | Connects Claude to Gojiberry, so nobody copies and pastes between tools |
| **[[Gojiberry]]** | Finds intent signals and sends; one agent per rep, from that rep's LinkedIn account and inbox |
| **Rep** | Reviews leads and messages, owns the conversations |
| **Sales lead** | Approves targeting, checks messages, reads the Friday numbers |

Claude does not log into LinkedIn itself.

## 🧩 Setup

1. **Connect Claude** — add a custom connector named `Gojiberry AI` with the endpoint `https://mcp.gojiberry.ai/mcp`, then confirm. Needs a Claude account with custom connectors. Gojiberry says ChatGPT, Grok and Codex can connect too.
2. **Members** — invite each SDR; each gets a workspace and agents, and the admin can open any of them.
3. **One agent per rep** — connect the rep's LinkedIn account (and optionally inbox).
4. **Review Mode** — every lead and message waits for approval. On for new reps and untested targeting.
5. **CRM and Slack** — sync HubSpot, Pipedrive or Attio; turn on reply alerts.

**Building a rep's agent** takes one prompt: who we sell to, the website, the rep's name and territory. Claude proposes 2–3 ICPs and the signals to track for each, asks which to keep and what tone to use, then creates the source agent, the campaign and the messages. Before anything goes live I approve four things: ICP and signals, the sending LinkedIn account, the campaign steps and delays, and the message text.

## 🎨 Targeting

**One ICP for the team**, built by giving Claude the offer, the average deal size and the last 20 closed-won deals (role, industry, size, region). Ask for role, size, industry, region, buying signals, objections and decision triggers. A shared ICP also makes reps' numbers comparable.

- **Additional Criteria** — a soft instruction ("prioritise fintech").
- **Mandatory Keywords** — a hard filter; add synonyms or good leads drop out.
- **Qualification** — Claude scores a prospect 0–10 on ICP fit, buying maturity and likelihood of reply, then says contact, nurture or discard.

**Signals** (up to 15 per agent; a few strong ones beat many weak ones):

1. Engaging with a competitor's content — called the hottest
2. Visiting your website
3. Posting about the problem (keyword tracking on pain phrases)
4. Hiring for key roles
5. Fundraising — roughly a 60-day window
6. Job change under 90 days
7. Looking like a best customer (Warm Lookalike)
8. Using a specific tool

Being recently active on LinkedIn is the weakest and still counts.

**Splitting across reps:** by territory or segment (same signals, comparable numbers) or by signal (learns fastest which signals the market answers). Once a week, check for contacts sitting in two reps' lists.

**When intent is thin:** Gojiberry's lead database (~800M, claimed), lists Claude finds on the web (event speakers, podcast guests, a startup batch), and email/phone enrichment. Database leads are ICP-fit and active, not high-intent.

## ✍️ Messages

The opener, max 60 words, no links, no corporate jargon:

1. **Their situation**, never the click ("saw you're looking at ways to ramp new reps faster", not "saw you liked a post")
2. **Why I can talk about it**
3. **An open question** — no pitch, no meeting request
4. **A soft exit** — not replying is fine

One house style for the team: an AI template (icebreaker, follow-up, closing) whose instruction Claude drafts from the best rep's top three messages.

## 📒 Sequence

Multichannel order: connection request → LinkedIn message 1 → email 1 → profile visit → LinkedIn 2 → email 2 → LinkedIn 3. Drop the email steps for LinkedIn only.

| When | Move |
|------|------|
| Day 0 | The 4-block opener |
| Day 4 | Add something: a stat, a customer result, a sharper question. No link |
| Day 9 | Break-up, without guilt |
| Day 30 | A new signal → a new conversation with a new angle, not a revived thread |

**Channel rule:** first touch on LinkedIn; no reply after two messages → email; a partial or positive reply → stay where it started. The channel prompt also switches to email when the prospect has been inactive on LinkedIn for over 7 days, and back after two opens without a reply.

An optional **AI voice message** step speaks a different script to each lead in the rep's cloned voice; Gojiberry claims a reply rate above 32% on its own outreach since April 2026.

## 🧩 Routine

- **New SDR:** day 1 — copy a top rep's agent, narrow the ICP to the newcomer's slice, turn on Review Mode; week 1 — review leads and messages together (it doubles as ICP training); week 2 — replies arrive with drafts ready.
- **Daily, per rep:** who answered and whom to follow up; what went out yesterday; which leads showed a new signal.
- **Friday:** replies and positive replies by agent, signal and job title; lead volume, email coverage, average intent score; which signals to pause; one change for next week.

**First week:** day 1 connect, members, ICP → day 2 signals, agents, template → day 3 review first leads and messages → days 4–5 first replies, daily prompts → days 6–7 Friday review and agree what keeps needing approval.

## ☘️ Claimed results

| Claim | Figure |
|-------|--------|
| Intent leads vs a random list | 2–5× more replies |
| LinkedIn acceptance | ~35% |
| Reply rate on messages | ~30% |
| Demos per 100 contacted | 1–3 |

Case studies it cites: Wispra ~30 demos a week (~60% from Gojiberry); GTE Localize 100+ meetings in March–April; Mindflow 31–35% reply rate. It also quotes the Bridge Group's 2025 SDR report (351 companies): 60% of SDRs hit quota, about three months to ramp, median attrition around 40% a year — I have not opened that report.

## 📖 Further reading

- [The playbook](https://gojiberry.ai/how-sales-teams-connect-claude-to-linkedin-mcp) · [step-by-step setup guide](https://gojiberry.ai/how-to-do-outreach-claude-linkedin-mcp)
- [[Gojiberry]] — the tool
- [[Autonomous Sales Agent Playbook]] — the same author's earlier, no-human-in-the-loop design
- [[Open Hive Sales Playbooks]] — agent playbooks for the same pipeline, and the legal limits
- [[Contact a client]] — follow-up timing
- [[Clay]] · [[LinkedIn Strategy]]

---
Template: [[templates/knowledge_note_info]]
