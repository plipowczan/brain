---
title: "OpenCode"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["tool", "ai", "coding-agents", "terminal", "mcp", "agent-skills", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-04_opencode.md"]
agent-created: true
summary: "anomalyco/opencode (MIT) — open-source coding agent by Anomaly: terminal, desktop, mobile and SDK, 200+ model providers, MCP, plugins, SKILL.md skills and permission controls"
repo: "https://github.com/anomalyco/opencode"
homepage: "https://opencode.ai/"
---

# OpenCode

🗒️ [OpenCode](https://opencode.ai/) is an open-source coding agent that runs on your own machine, built by Anomaly and licensed MIT. It comes as a terminal UI, a desktop app, a mobile app and an SDK. On 2026-12-04 the repository had about 231K stars and a commit from the same day.

## Links

### Description

🧩 **What it offers** (from the home page):

- 200+ model providers through Models.dev, including local models
- several agents in parallel on one project
- plugins, local and remote MCP servers, custom agents with their own prompts, models and tools, [[Agent Skills|SKILL.md skills]], custom slash commands
- permissions that decide what runs on its own and what needs approval, and `/undo` for recent file and conversation changes

**Access and price:** free models without an account; sign-in with a ChatGPT Plus/Pro or GitHub Copilot subscription; OpenCode Go with curated models from \$10 a month. The page lists an Enterprise tier without details.

The home page also claims over 22 million monthly developers. That is the vendor's own figure. It says little about data handling beyond "works on your machine".

### Download or use

```bash
npm install -g @opencode/cli
# or: curl -fsSL https://opencode.ai/v2/install | bash
# or: brew install anomalyco/tap/opencode-v2
```

Desktop installers exist for macOS, Windows and Linux.

## Reasoning for

Many tools in this vault name OpenCode as a supported harness, and it had no note of its own. It is the obvious open, provider-independent option next to [[Claude Code]] when the model or the subscription has to be swappable. I have not tested it.

## Alternatives considered

- [[Claude Code]] — Anthropic's agent, tied to Claude models and plans
- [[oh-my-pi]] — another MIT terminal coding agent with many providers and heavier code intelligence built in
- [[Grok Build|Cursor]] — an IDE with agents rather than a terminal-first agent

## Resources

- [OpenCode](https://opencode.ai/)
- [anomalyco/opencode](https://github.com/anomalyco/opencode)

---
Template: [[templates/tool]]
