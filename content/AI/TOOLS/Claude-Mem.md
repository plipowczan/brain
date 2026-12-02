---
title: "Claude-Mem"
date: 2026-12-02
enableToc: true
openToc: true
tags: ["tool", "ai", "memory", "claude-code", "coding-agents", "hooks", "mcp", "progressive-disclosure", "open-source", "apache-2.0"]
type: tool
sources: ["_raw/processed/2026-12-02_thedotmackclaude-mem Persistent Context Across Sessions for Every Agent.md"]
agent-created: true
summary: "thedotmack/claude-mem (Apache-2.0) — hooks send every tool call to a local worker, a second 'observer' agent writes observations and session summaries into SQLite (+ Chroma), and each new session starts with a compact index fetched in three steps (search → timeline → get_observations); Claude Code, Codex, Cursor, OpenCode and 11 more"
repo: "https://github.com/thedotmack/claude-mem"
homepage: "https://docs.claude-mem.ai/"
---

# Claude-Mem

🗒️ [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) by Alex Newman gives a coding agent memory across sessions. It runs a second agent beside yours that takes notes while you work; the next session starts with a short index of what matters and pulls in details only when it needs them. Apache-2.0, TypeScript, built on the Claude Agent SDK.

My [[Progressive Disclosure]] note started from Claude-Mem's own documentation of this idea, in April 2026.

## Links

### Description

🧩 **How it works:**

1. **Your agent works.** Hooks hand each tool call (what it reads, edits and runs) to a small local worker, an HTTP service run by Bun. For [[Claude Code]] that is Setup, SessionStart, UserPromptSubmit, PreToolUse, PostToolUse, PostToolUseFailure, Stop, SubagentStop and SessionEnd.
2. **The observer takes notes.** A second agent turns that activity into short observations and writes a summary when the session ends.
3. **The next session starts with them.** It gets a compact index of the observations that matter for this project and fetches full details on demand. Injection starts on the second session in a project; `/learn-codebase` (~5 minutes) front-loads a whole repo instead.

**Storage:** SQLite at `~/.claude-mem/claude-mem.db` (sessions, observations, summaries) with FTS5 keyword search, and Chroma for semantic search on top.

**Search in three steps** (three MCP tools, driven by the `mem-search` skill):

| Step | Tool | Cost per result |
|---|---|---|
| 1 | `search` — index with IDs, filter by type, date, project | ~50–100 tokens |
| 2 | `timeline` — what happened around a result | — |
| 3 | `get_observations` — full details for the chosen IDs only | ~500–1,000 tokens |

The README is careful about that ratio: index rows are about a tenth the size of a full record, but "the ratio is not a measured recall or end-to-end saving" ([#4138](https://github.com/thedotmack/claude-mem/issues/4138)). The worker also offers code-navigation tools (`smart_search`, `smart_outline`, `smart_unfold`), `save_memory` for a deliberate note, and work tracking.

**Other features:**

- `<private>` tags keep anything inside them out of storage.
- A web viewer (`/viewer`) and "My Work" with live requests, progress and a review queue; TeamBrain as an optional shared workspace.
- Modes: `code` (default), `code--chill` (records only what would be painful to rediscover), `code--<lang>` for observations in another language (`code--pl` exists).
- Recording works with Claude Code, Codex, Cursor, OpenCode, T3 Code, Antigravity CLI, Oh My Pi, Pi, [[DeepSeek Harness]], OpenClaw and more; Copilot CLI, Goose, Roo Code, Warp and Zed can only search memory.

### Download or use

```bash
npx claude-mem install          # finds your agents and asks which to set up
# or inside Claude Code:
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

`npm install -g claude-mem` installs only the library, not the hooks. Needs Node 20.19+ or 22.12+; Bun and uv are installed if missing. On Windows the launcher goes to `%LOCALAPPDATA%\claude-mem\bin\claude-mem.exe` and no Git Bash is needed. `npx claude-mem doctor` checks the setup. To skip the account sign-in, pass an explicit `--provider` or set `CLAUDE_MEM_ONLINE_OPTIN=false`.

## Reasoning for

The idea is the one I already use for this vault and for my agent repos, done automatically: an index first, details on demand. Where it differs from what I run:

- **Claude Code's own auto memory** keeps a `MEMORY.md` index of facts I or the agent chose to save. Claude-Mem records everything the agent did and lets a second model decide what is worth keeping. More recall, but also more noise and a second model's reading of my sessions.
- **[[Context Mode]]** also records a session into SQLite through hooks and restores it, but without an LLM: deterministic events, BM25 search. Claude-Mem pays for an observer model on every session.

Caveats from the README, before I would install it:

- **Commercial funnel.** The installer asks you to sign in by email. Choosing the "claude-mem observer" starts a 30-day free trial on a checkout page that asks for a payment method; after the trial, memory falls back to your Anthropic plan unless you subscribe. The README's "up to 100% more usage from your plan" is marketing, not a measurement. Your own OpenRouter or Gemini key, or your Anthropic plan, are the other observer choices.
- **Defaults that send or keep data.** Anonymous usage analytics are on by default (`npx claude-mem telemetry disable`). Converted copies of tool screenshots are kept under `~/.claude-mem/media-v1/` by default, and uploaded only with Cloud Sync on.
- **A crypto token.** The README ends with "What About CMEM?": a token created by a third party that the author has "officially embraced", with its contract address. I treat that as a red flag for the project's incentives, not a reason to use it.
- **The README talks to agents.** Its Quick Start opens with instructions for an AI agent installing it for someone. That is fine as documentation, but it is text written to steer agents; read it as such.
- Open/commercial boundary: the repo has `docs/ip-boundary.md` on what is open and what is commercial.

Not tried yet.

## Alternatives considered

- [[Context Mode]] — hooks + SQLite FTS5 session memory without an observer model; Elastic License 2.0
- [[Hermes Agent]] — a whole agent with curated memory and FTS5 session search built in
- [[Autoharness]] — distils reusable skills from past sessions instead of observations
- Claude Code's built-in auto memory — a hand-curated index of facts, see [[Building Always-On Agents (Anthropic)]]
- [[HORMA — Structured Agent Memory|HORMA]] — the research version of organise-then-retrieve experience memory

## Resources

- 🔗 Repo: https://github.com/thedotmack/claude-mem · docs: https://docs.claude-mem.ai/ · [Progressive Disclosure philosophy](https://docs.claude-mem.ai/progressive-disclosure) · [telemetry](https://docs.claude-mem.ai/telemetry)
- 📖 Related: [[Progressive Disclosure]] · [[Agent Memory and Knowledge Base Tools Compared]] · [[Context Engineering]] · [[Extending Claude Code — Tools for Its Blind Spots]] · [[AI Tools Map]]

---
Template: [[templates/tool]]
