---
title: "Claude Code Advisor"
date: 2026-12-06
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "claude-code", "claude", "cost-optimization", "orchestration", "multi-agent", "token-optimization"]
type: knowledge-note
sources: ["_raw/processed/2026-12-06_Post by @xsmryze on X.md", "https://code.claude.com/docs/en/advisor (read 2026-12-06)", "https://code.claude.com/docs/en/settings-reference#advisormodel (read 2026-12-06)"]
agent-created: true
summary: "Claude Code's advisor: the main model consults a stronger one (/advisor, advisorModel, --advisor) that reads the whole transcript, uncached, on every call; the 'Sonnet builds, Haiku explores, Opus advises' setup from X checked against the docs"
---

# Claude Code Advisor

## 🗒️ Description

The **advisor** is an experimental Claude Code tool: the model running your session (the main model) can consult a stronger model at key moments. The advisor receives the full conversation, including every tool call and result, and returns guidance; the main model keeps the session and does the work. This note gathers what the docs say, the popular "Sonnet builds, Haiku explores, Opus advises" setup from an X post, and where the two disagree. Advisor facts were spread over five notes before; the rest of the vault now links here.

### How to turn it on (docs, 2026-12-06)

- **`/advisor`** opens a picker; `/advisor opus` sets it, `/advisor off` turns it off. The choice is saved to `advisorModel` in `~/.claude/settings.json` and **persists across sessions**. The settings reference names one exception: a pick made from a Remote Control client, or in a session attached to a remote worker, applies to that session only.
- **Settings:** `{"advisorModel": "opus"}`.
- **One session only:** launch with `claude --advisor opus`. The flag overrides the saved setting for that session without changing it. It is not listed in `claude --help`.
- **Off everywhere:** `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`.

Models are named by alias (`fable`, `opus`, `sonnet`) or full ID (`claude-opus-5-5`, `claude-haiku-5-5`). The advisor must rank at or above the main model; Haiku 4.5 can call an advisor but cannot be one. Supported main models: Fable, Opus 4.6+, Sonnet 4.6+, Haiku 4.5, Haiku 5.5.

### When it is consulted

The docs: Claude decides. "It tends to consult before committing to an approach, when an error keeps recurring, and before declaring a task done, but the timing is model-driven rather than rule-based." No setting forces or caps the calls; you can ask for a consultation in the prompt.

### What it costs

- On the API you pay the advisor model's input and output rates. On a subscription, advisor use counts toward your plan's usage limits, except that a **Fable** advisor bills to usage credits on plans where Fable usage does. It shows in `/usage`.
- **Caching:** switching the advisor on or off mid-session does not invalidate the main model's prompt cache, and the advisor's returned guidance is cached as part of the transcript later. But **the advisor's own read is not cached: each call processes the full transcript anew**.

### Where it works

The Anthropic API, Claude Platform on AWS and Claude Models on Google Cloud (Anthropic-managed; those two need v2.1.300+). Not on Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry. It depends on a feature flag fetched from Anthropic, so sessions with `DISABLE_TELEMETRY` don't get it. Fable as advisor needs Fable access. The page warns that behaviour, pricing and availability may change.

## 🔗 Links

- [[Claude Code]] — the harness; the advisor is one of its built-in tools
- [[7 New Claude Features (RoboNuggets)]] — where I first noted `/advisor`, with one user's Fable-as-advisor numbers
- [[Fable 5.2 — Nine Rules for Using It (AI LABS)]] — Fable's other placements: fresh-context reviewer and lead over cheaper models
- [[Jev Engineering for Coding Agents]] — the routing arithmetic the advisor has to beat
- [[oh-my-pi]] — a harness with an `advisor` model role that reads every turn instead of being called
- [[Cursor Plugins]] — Cursor's `advisor` plugin, the same idea on another harness

## 🧩 The setup from X (@xsmryze, 2026-12-02)

A widely shared post presents the advisor as "one of the best tricks" Anthropic shared, with a model per job:

```bash
claude --model sonnet --advisor opus
```

- **Sonnet 5.5** runs the session and writes the code.
- **Haiku 5.5** read-only subagents explore in parallel: `search` (maps the repo), `grep` (finds call sites), `docs` (pulls the API reference).
- **Opus 5.5** is on call as advisor and reads the whole transcript when consulted: "before a plan locks", "when the same error shows up twice", "before calling it done".
- **Jev** answers the micro-decisions that need no thinker (which file, which tool, retry or stop) in milliseconds.

The promise: "Opus-level judgment on every big call, without paying Opus rates for every routine turn." It closes with a prompt to paste into Claude Code that rebuilds your setup around this tree: Sonnet + Opus advisor, the three Haiku subagents, a `CLAUDE.md` rule to consult the advisor at the three moments, and Jev routing, shown as a diff before any edit. I describe it here; I haven't run it.

### Checked against the docs

| The post says | The docs say |
|---|---|
| `claude --model sonnet --advisor opus` | correct; `--advisor` is the single-session form, `/advisor` and `advisorModel` persist |
| Opus "only steps in at three moments" | those are tendencies; timing is model-driven, so a `CLAUDE.md` rule nudges, it doesn't enforce |
| the advisor reads the whole transcript | correct, and that read is uncached on every call |
| Opus judgement without Opus rates | no numbers given; each consultation costs a full, uncached read at Opus rates |
| Jev routes micro-forks | the advisor docs don't mention Jev; the post doesn't say how to wire it in, and its prompt leaves that to the agent |

A commenter asked how caching survives when work is split across models. The docs answer part of it: switching the advisor on or off doesn't invalidate the main model's cache, and its guidance is cached in the transcript afterwards, but they don't say whether a call itself affects the main cache. The advisor's own read gets no reuse between calls.

## 📒 What I take from it

- **The cost question is consultations × transcript length.** Every advisor call rereads the whole session at the advisor's rates, uncached. On a short task with two or three consultations that is cheap next to running Opus on every turn. On a long session where the advisor is called often, it is the frontier-model reread that [[Jev Engineering for Coding Agents]] says makes mixed routes lose. Nobody has published numbers for either case; the one data point I have is Jay's ~460 Fable calls at 3% of an Ultra plan over four days ([[7 New Claude Features (RoboNuggets)]]), on his workload.
- **The Haiku explorers are the part with evidence behind it.** A read-only subagent with a narrow brief that returns paths and line ranges is the FastContext pattern the Jev note cites (main-agent tokens cut by up to 60%). Claude Code's own Explore agent already works this way.
- **Corroborated in my own setup:** the session that wrote this note ran Opus 5.5 with an advisor and consulted it before showing me the ingest plan. It caught two archive file names that would have broken Windows' path limits, the kind of plan-locking catch the advisor is for.
- **The docs say `/advisor` is not per chat.** Two of my notes said `/advisor fable` sets the advisor for one chat; per the docs it saves to `advisorModel` and sticks, except when picked over Remote Control or in a remote-worker session. For a one-off, the docs point to the flag. Both notes carry a contradiction callout until I've seen it on my own machine.

## 📖 Further reading/watching

- Docs: [Advisor — Claude Code](https://code.claude.com/docs/en/advisor)
- Source post: [@xsmryze on X, 2026-12-02](https://x.com/xsmryze/status/2128262159272669332)
- [[Token Optimization for Claude Code]] · [[Context Engineering]] — the other levers on what a session costs

---
Template: [[templates/knowledge_note_info]]
