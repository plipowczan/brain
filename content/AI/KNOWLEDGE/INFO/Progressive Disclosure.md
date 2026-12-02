---
title: "Progressive Disclosure"
date: 2026-04-30
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "context-engineering", "progressive-disclosure", "agents", "memory"]
type: knowledge-note
sources: ["_raw/processed/2026-04-30_progressive-disclosure.md", "_raw/processed/2026-11-22_Building always-on agents.md", "_raw/processed/2026-12-02_thedotmackclaude-mem Persistent Context Across Sessions for Every Agent.md"]
agent-created: true
agent-reviewed: 2026-08-12
summary: "Index-first context priming — show what exists and retrieval cost, let the agent decide what to fetch"
---

# Progressive Disclosure

## 🚀 Core principle
**Show what exists and its retrieval cost first. Let the agent decide what to fetch based on relevance and need.**

Information architecture pattern that reveals complexity gradually instead of all at once. The default approach for [[Context Engineering]] in agent systems.

## 🎨 The pattern at a glance

![[Progressive Disclosure.png]]

The same 100k context window drawn twice at the same scale — flooded on the left, a hairline on the right — with the three-layer funnel as the mechanism between them, a real Layer-1 index below, and the same shape applied across four domains at the bottom.

Editable source: `Progressive Disclosure.excalidraw` (sibling file), built with the `excalidraw-diagram` skill. Re-render after editing:

```bash
cd .claude/skills/excalidraw-diagram/references
uv run python render_excalidraw.py "content/AI/KNOWLEDGE/INFO/Progressive Disclosure.excalidraw"
```

On `PLSOFT-PCD1` that `uv run` fails with `An Application Control policy has blocked this file (os error 4551)` — Smart App Control blocks the uv-managed interpreter, the same class of gotcha as in [[Running Browser Use on Windows via Edge CDP]]. Workaround: build the venv from the signed python.org install (`%LOCALAPPDATA%\Programs\Python\Python313\python.exe -m venv …`), `pip install playwright`, `python -m playwright install chromium`, then call `render_excalidraw.py` with that interpreter.

## 🗒️ The three layers
1. **Layer 1 — Index** — lightweight metadata: titles, dates, types, token counts
2. **Layer 2 — Details** — fetch full content only when relevant
3. **Layer 3 — Deep dive** — read original source files if required

Mirrors human cognition: scan headlines before articles, TOC before chapters, filenames before opening files.

## ☘️ The problem: context pollution
Traditional RAG dumps everything upfront:
- 35k tokens of past sessions, observations, summaries
- Maybe 2k actually relevant — 6% efficiency
- Wastes attention budget; user prompt buried under history

Progressive disclosure inverts it:
- ~800 tokens of index → agent scans → fetches ~200 tokens on demand
- 100% relevance, 99k tokens free for the actual task

> [!contradiction] Are these savings measured?
> Earlier: an ~800-token index plus ~200 tokens fetched on demand gives 100% relevance and leaves 99k tokens free (source: Claude-Mem documentation, _raw/processed/2026-04-30_progressive-disclosure.md)
> New: Claude-Mem's README gives ~50–100 tokens per index row and ~500–1,000 per full record, and says this ratio "is not a measured recall or end-to-end saving"; the total also includes the timeline and the records fetched (issue #4138) (source: _raw/processed/2026-12-02_thedotmackclaude-mem Persistent Context Across Sessions for Every Agent.md)

## 🧩 The index format
Compact tabular index showing **what exists, when, type, retrieval cost**:

```
| ID    | Time     | T  | Title                                    | Tokens |
|-------|----------|----|------------------------------------------|--------|
| #2543 | 2:14 PM  | 🔴 | Hook timeout: 60s too short for npm     | ~155   |
| #2587 | 12:58 AM | 🔵 | Context hook script file is empty       | ~46    |
| #2592 | 1:16 AM  | ⚖️ | Web UI strategy redesigned              | ~193   |
```

Grouped by **date** (temporal context), **file path** (spatial context), and **project** (logical context).

### Legend system
Emoji icons signal observation type — visual scanning, language-agnostic, token-efficient:
- 🎯 session-request — user's original goal
- 🔴 gotcha — critical edge case or pitfall
- 🟡 problem-solution — bug fix or workaround
- 🔵 how-it-works — technical explanation
- 🟢 what-changed — code/architecture change
- 🟣 discovery — learning or insight
- 🟠 why-it-exists — design rationale
- 🟤 decision — architecture decision
- ⚖️ trade-off — deliberate compromise

## 🎨 Mental model: context as currency
| Approach | Metaphor | Outcome |
|----------|----------|---------|
| **Dump everything** | Spending whole paycheck on speculative groceries | Waste, can't afford what's needed |
| **Fetch nothing** | Refusing to spend any money | Starvation, can't accomplish tasks |
| **Progressive disclosure** | Check pantry, list what's needed, buy that | Efficiency, room for surprises |

## Implementation principles
1. **Make costs visible** — every index row shows token count so the agent makes informed ROI decisions
2. **Use semantic compression** — good titles compress observations into ~10 actionable words. *"Hook timeout: 60s too short for npm install"* not *"Observation about a thing"*
3. **Group by context** — date / file path / project — spatial locality reduces scanning
4. **Provide retrieval tools** — index without `search` / `timeline` / `get_observations` is useless

## The 3-layer workflow (Claude-Mem)
- **Layer 1 — search** — `search({ query: "hook timeout", limit: 10 })` → returns IDs (~50–100 tokens each)
- **Layer 2 — timeline** — `timeline({ anchor: 2543, depth_before: 3, depth_after: 3 })` → narrative arc around an observation
- **Layer 3 — get_observations** — `get_observations({ ids: [2543, 2102] })` → full details for selected IDs (~500–1,000 tokens each, per the README of 2026-12-01)

The tool behind these docs now has its own note: [[Claude-Mem]]. Hooks feed every tool call to a local worker, a second "observer" model writes the observations, and a `mem-search` skill drives the three MCP tools. Its README now says plainly that "filtering decides how many records you pay to fetch, not how large each one is".

## The same pattern in agent memory (Anthropic)

Anthropic's example memory layout for always-on agents ([[Building Always-On Agents (Anthropic)]], 2026-11-13) is this pattern applied to what an agent remembers between runs:

- **Loaded at the start of every run:** `instructions.md` (how the user wants the agent to behave), `index.md` (what notes and tasks exist) and `reported.md` (what the agent already told the user)
- **Read only when needed:** the `notes/` folder (one small file per fact about the user) and the `progress/` folder (one file per ongoing task)

The article's reason is the same as here: the always-loaded part is paid on every run, so it stays small, and details come in on demand. My own Claude Code auto memory works the same way: a `MEMORY.md` index of one-line pointers, one file per fact.

## Cognitive load theory
- **Intrinsic load** — inherent task difficulty (unavoidable)
- **Extraneous load** — burden of poorly-presented information. Traditional RAG adds this. Progressive disclosure minimizes it.
- **Germane load** — building mental models. Consistent structure (legend, grouping, semantic titles) supports it.

## ⚠️ Anti-patterns
- ❌ **Verbose titles** — *"Investigation into the issue where hooks time out"* vs *"Hook timeout: 60s too short for npm install"*
- ❌ **Hiding costs** — index without token counts forces the agent to guess
- ❌ **No retrieval path** — index with no MCP search tools is dead weight
- ❌ **Skipping the index layer** — fetching IDs `[1..10]` blind instead of searching first

## Measuring success
- ✅ **Low waste ratio** — relevant tokens / total context > 80%
- ✅ **Selective fetching** — index of 50, agent fetches 2–3
- ✅ **Fast time-to-relevant** — 30s with index vs 90s scanning everything
- ✅ **Appropriate depth** — depth scales with task complexity

## 📒 Key takeaways
1. **Show, don't tell** — index reveals what exists without forcing consumption
2. **Cost-conscious** — visible retrieval costs enable informed decisions
3. **Agent autonomy** — the agent knows current context better than you do
4. **Semantic compression** — good titles make or break the system
5. **Consistent structure** — patterns reduce cognitive load
6. **Two-tier everything** — index first, details on-demand
7. **Context as currency** — spend wisely on high-value information

> The best interface is one that disappears when not needed, and appears exactly when it is.

## 🔗 Related concepts
- [[Context Engineering]] — the broader discipline; progressive disclosure is its core retrieval pattern
- [[Harness Engineering]] — wiring up retrieval tools and indexes in practice
- [[Agent Skills]] — skills are themselves a progressive-disclosure mechanism (load on demand)
- [[LLM Knowledge Bases]] — Obsidian vault here uses index-first navigation (`vault-map.md` → `catalog.md` → notes)
- [[Token Optimization for Claude Code]] — tools that operationalize this pattern
- [[Claude-Mem]] — the session-memory tool whose docs this note started from: an index of observations first, full records on demand
- [[Graphify]] — knowledge-graph index over arbitrary content
- [[Codebase Memory MCP]] — the pattern applied to source code: one graph query (~3.4k tokens) replaces file-by-file grep (~412k tokens), a 99.2% cut
- [[Structural Retrieval for Code]] — the code-retrieval lanes (LSP / graph / grep) that operationalize index-first over source
- [[SkillWeaver — Compositional Skill Routing]] — the pattern applied to tool/skill selection: retrieve a shortlist per sub-task instead of loading the whole MCP library (~884k → ~1.2k tokens/query)
- [[Open Knowledge Format (OKF)]] — a knowledge-format spec whose `index.md` files implement this pattern
- [[HORMA — Structured Agent Memory]] — same organize-then-retrieve principle applied to long-horizon agent memory
- [[Building Always-On Agents (Anthropic)]] — index-first memory files for agents that wake for short runs
- [[DOX — Self-Documenting AGENTS.md]] — this exact pattern applied to a codebase: hierarchical AGENTS.md tree the agent navigates to the minimal edit

## 📖 Further reading
[[Claude Code]]
[[Claude Code Best Practice]]
[[Brain]]
- Cognitive Load Theory (Sweller, 1988)
- Information Foraging Theory (Pirolli & Card, 1999)
- Progressive Disclosure (Nielsen Norman Group)

Source: Claude-Mem documentation, *Progressive Disclosure: Claude-Mem's Context Priming Philosophy*.

---
Template: [[templates/knowledge_note_info]]
