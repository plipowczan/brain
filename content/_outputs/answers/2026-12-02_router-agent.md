---
title: "Router agent — what my notes say"
date: 2026-12-02
type: answer-note
summary: "A router agent only talks to you and dispatches pre-written tickets to workers; it does not split the job. The design rests on one AI LABS retelling of DeepSeek, unverified, and it costs more tokens than one session."
gaps: 7
agent-created: true
---

# Router agent — what my notes say

## 🚀 Short answer

- A **router agent** is the one agent I talk to in a multi-agent coding setup. It writes no code and does not split the job. It tracks workers, hands each one a ticket that is already written, checks the result against the ticket's definition of done, and comes to me only for real choices ([[Router and Workers — DeepSeek Super Agent in Claude Code (AI LABS)]]).
- The point is to separate *talking to me* from *doing the work*, so I stop juggling sessions. DeepSeek (as retold) says a person keeps track of about 3–5 sessions at most.
- The whole design rests on one YouTube retelling (AI LABS) of DeepSeek's "super agent". DeepSeek's published prototype does not confirm the router/worker split or the benchmark ([[DSH Superagent]]).

## 🧩 How the router works (AI LABS' Claude Code rebuild)

- **Router vs lead.** A lead agent takes one task and splits it into steps for sub-agents. The router splits nothing. It dispatches tickets, and a fix goes back to the same worker, which still remembers the ticket.
- **No code, by instruction.** The router is kept from writing code by its instructions, not by removing tools: Claude Code teammates inherit the session's tools, so a tool-less router would start tool-less workers.
- **Tickets do the heavy lifting.** A skill turns a request or a PRD into numbered folders under `specs/tickets/` and interviews me until nothing is ambiguous. Each folder has two files:
  - `rd.md`: what to build, which parts of the app it changes, which it must not touch, every decision taken.
  - `eval.md`: how the checks run, pass criteria, edge cases, definition of done.
  - All tickets start as `draft`; flipping one to `ready` releases it. Their PRD gave 19 tickets.
- **`board.md` is the control surface**: status (draft / ready / done), mode (solo = a sub-agent; team = Claude Code's experimental agent teams) and runs (in parallel, or waits on ticket N and why).
- **The cast:**

  | Agent | Model / effort | Job |
  |-------|----------------|-----|
  | router | Opus, high | starts the watchdog, dispatches ready tickets, verifies results, asks me when a choice is needed |
  | watchdog | Sonnet, medium, context capped at 150k | every 10 minutes lists stuck, looping or silent agents for the router |
  | worker | Sonnet | one ticket in its own git worktree |
  | merger, checker, reproducer, tester | not stated | merge worktrees, test in a browser, replay and fix small bugs |

- **Launch:** `claude --agent router` in `auto` permission mode, then give it a ticket number. A ticket that waits on another starts once its blocker is merged.

## 📒 What the evidence is worth

- **DeepSeek's test, as retold:** slowest task 15.7 min with router + workers vs 29.5 min for one session told to use sub-agents, five runs each. The single session kept working itself, each new message interrupted it, and it often ignored the sub-agent instruction. Unverified: the DeepSeek post was not read (press coverage confirms the design article exists, per [[DSH Superagent]]), and the task set is not described.
- **AI LABS' own run:** about an hour, three tickets built, one human choice. No baseline run of the same tickets in a single session.
- **Cost:** every worker has its own context window, so token use is clearly higher than one session. In [[Fable 5.2 — Nine Rules for Using It (AI LABS)]] the same channel measured lead-and-workers at about 1.7× Opus alone on a small feature (one run), because the lead rereads everything it checks. That lead is not a router. The router note only *guesses* that the router's checking step carries the same reread cost.
- **Why routing costs that much:** [[Jev Engineering for Coding Agents]] prices it per context rebuild. Handing work to a cheaper model and back loses when the helper loads the full transcript and the frontier model rereads everything it produced: in its example, 4.15 for staying on Opus vs 6.19 for the Opus → Sonnet → Opus route, in its own cost units. Routing pays only when the cheaper model gets a small, purpose-built context and the return trip is cheap.

## ⚖️ Open disagreements

- **Which model should run the router.** AI LABS uses Opus on high because it launches everyone else. DeepSeek reportedly uses a lighter model, finding the job simpler than expected. Nobody in my notes tested the difference. A week later AI LABS put Fable 5.2 in the lead role, still on `high` ([[Fable 5.2 — Nine Rules for Using It (AI LABS)]]).
- **Do agents delegate at all?** This is a marked contradiction in [[Jev Engineering for Coding Agents]]:
  - Earlier claim: sub-agents are rare, because choosing what context to pass in and merge back is hard, so the model avoids them (Jev notes, 2026-09-29).
  - Newer claim: Fable 5.2 starts sub-agents quickly when instructions invite delegation, and at its highest effort uses them to review its own work (AI LABS Fable video, published 2026-11-14).
  - Anthropic's Fable guide, per the Jev note, sits between: rarely with a minimal sub-agent tool, readily when prompts invite delegation. Unresolved.
  - Why it matters here (my inference): in DeepSeek's test, as retold, the single session often ignored the sub-agent instruction. That is the behaviour the router setup is built around, so how readily a model delegates decides how much the router adds.
- **Strong or cheap checker.** The router verifies results itself. [[Software Factory with Claude Code (ZazenCodes)]] routes review to Haiku or Sonnet, and its author warns that a weaker reviewer nitpicks and can cost more overall. AI LABS found a stronger model reviewing in a fresh session worked better, though the video doesn't say compared with what ([[Fable 5.2 — Nine Rules for Using It (AI LABS)]]).

## 🧭 Same family, different names

| Pattern | Who splits the work | Where state lives | Note |
|---|---|---|---|
| Router + workers | nobody at run time: a skill and an interview write the tickets up front | `board.md` and ticket folders | [[Router and Workers — DeepSeek Super Agent in Claude Code (AI LABS)]] |
| Lead + workers | the lead (Fable), which also picks a worker model per task: Sonnet for simple, Opus 5.5 for harder, Haiku for search and logs | not stated | [[Fable 5.2 — Nine Rules for Using It (AI LABS)]] |
| Orchestrator + deterministic spine | an intake agent labels risk, and the label decides which reviewers run | `factory/bin/job`, the only writer of `job.json` | [[Software Factory with Claude Code (ZazenCodes)]] |
| Shepherd + explorers / optimizers | the shepherd picks the branch and the worker type; it writes no code and reads only `findings.md` | git worktrees | [[Swarm Research — Orchestrating Coding Agents]] |
| Orchestrator + narrow workers | the orchestrator pilots one row itself, writes a skill and a playbook, then fans out | a tracker table | [[Pilot, Skill, Playbook — Open Hive's Fan-out Pattern]] |

What they share, in my reading: in four of the five, state lives in files (board, `job.json`, worktrees, tracker table) rather than in the coordinating agent's context. Only the shepherd is described as reading nothing but summaries; the router writes no code by instruction, while the Hive orchestrator runs the pilot row itself. The lead and the router both reread what they check.

## 🔀 Other things called "router" in the vault

Known from catalog summaries only, not opened for this answer: the model gateways [[OmniRoute]] and [[magpie]] (route requests across providers or subscriptions, with fallback), [[SkillWeaver — Compositional Skill Routing]] (routes intent to the right tool over huge MCP libraries) and [[Laya]] (a decision engine that handles 100+ languages via a router). They route *requests*, not *work*.

## ☘️ What to do with it

- The router note's own advice: try it on a small project in [[Claude Code]] before trusting it, with solo tickets only at first, since agent teams are experimental.
- My inference: the 1.7× field number (measured on a lead, not a router) and the Jev arithmetic (a mid-session model hand-off) suggest it will not pay on one feature. A written ticket covers the inbound half of Jev's condition, a small, purpose-built context for the worker. The return trip, the router rereading what it checks, is unmeasured. So a backlog of independent, fully specified tickets is the likelier place for it to pay.

## What this rests on

- [[Router and Workers — DeepSeek Super Agent in Claude Code (AI LABS)]] — the definition, router vs lead, tickets, board, agent cast, launch, numbers, claim check, and the router-model disagreement
- [[DSH Superagent]] — DeepSeek's prototype: its README confirms the minimum-human-attention philosophy, not the router/worker split or the benchmark
- [[Fable 5.2 — Nine Rules for Using It (AI LABS)]] — the lead-and-workers setup, worker model per task, the 1.7× cost, the stronger fresh reviewer, the lead moving to Fable
- [[Jev Engineering for Coding Agents]] — the routing arithmetic, pricing per context rebuild, the contradiction on how often agents start sub-agents
- [[Software Factory with Claude Code (ZazenCodes)]] — orchestrator plus a single-writer script, risk-based reviewer routing, the cheap-reviewer caveat
- [[Swarm Research — Orchestrating Coding Agents]] — the shepherd that writes no code and reads only findings
- [[Pilot, Skill, Playbook — Open Hive's Fan-out Pattern]] — pilot before fan-out, narrow workers, the tracker table
- Inference: the family table and what the patterns share; that a written ticket covers the inbound half of what Jev says routing needs; "a backlog, not a feature" (partly the router note's own guess); why the Jev contradiction matters for a router.
- Not independent: the router note and the Fable note come from the same channel (AI LABS), and the router note's Fable section draws on the same source file as the Fable note. Their agreement is one channel's view.

## Gaps

- DeepSeek's design article (*Exploring Super-agent Design*) is unread, so the router/worker split and the 15.7 vs 29.5 min benchmark rest only on AI LABS' retelling (an open todo in [[DSH Superagent]]).
- AI LABS' actual router files (agent definitions, ticket skill, watchdog script) sit in their paid community and are not in the vault.
- No run of my own and no baseline: the vault records no router setup I have tried, and AI LABS ran no single-session comparison of the same tickets.
- The router model choice (Opus on high vs a lighter model) is untested by anyone in my notes.
- No measured cost for router + workers: the 1.7× figure is for a lead on one small feature, one run, and the router's reread cost is a guess.
- Unresolved contradiction: [[Jev Engineering for Coding Agents]] — how often agents start sub-agents.
- Partial reading. The catalog was searched by keyword (router, routing, orchestration, dispatch), not read in full. [[Jev Engineering for Coding Agents]], [[Swarm Research — Orchestrating Coding Agents]] and [[Pilot, Skill, Playbook — Open Hive's Fan-out Pattern]] were read in excerpts only (their routing, sub-agent and orchestrator passages). [[Orca]], [[Two-Slice Teams — Git and Code Review After Agents (Przeprogramowani)]], [[Specification-Driven Development]] and [[Elephant-Goldfish Model (EGM)]] are linked from the router note but were not opened, and the other "router" notes are known only from their catalog summaries.
