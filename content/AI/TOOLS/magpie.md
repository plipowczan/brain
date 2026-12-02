---
title: "magpie"
date: 2026-12-02
enableToc: true
openToc: true
tags: ["tool", "ai", "llm", "gateway", "proxy", "subscriptions", "cost-optimization", "coding-agents", "privacy", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-02_yetonemagpie Pool every plan you pay for.md"]
agent-created: true
summary: "yetone/magpie (MIT) — a desktop app plus local gateway (127.0.0.1:3425) that pools every subscription and key you pay for (Claude, ChatGPT, Copilot, GLM, Kimi…) so any of 90+ agents can use any of them, with routing groups that fail over when a quota runs out and optional secret masking before a prompt leaves the machine"
repo: "https://github.com/yetone/magpie"
homepage: "https://usemagpie.ai/"
---

# magpie

🗒️ [yetone/magpie](https://github.com/yetone/magpie) puts every model plan you pay for behind one app and one local gateway, so every coding agent can use all of them: "Claude Code on your ChatGPT Pro. Codex on your Claude Max. Claude Desktop on your GLM Coding Plan." When one plan runs out, the next takes over. MIT, written in Go; runs on macOS, Windows and Linux (menu-bar app, window, TUI, web UI and CLI), in Docker and on Termux. Not affiliated with Apache Magpie.

The README says who it is for: you use more than one agent, more than one provider or more than one account. One agent on its vendor's own plan doesn't need it.

## Links

### Description

🧩 **The gateway** at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates between them, including streaming, tool calls and reasoning. Anything that takes a base URL can point at it (`ANTHROPIC_BASE_URL=http://127.0.0.1:3425`, `OPENAI_BASE_URL=…/v1`).

**What it pools:**

- **Subscriptions you are signed in to** — Claude (it drives the real local `claude` binary and bridges your agent's tools over MCP), Codex/ChatGPT, GitHub Copilot, Gemini Code Assist, Antigravity, Grok, plus any OpenCode auth plugin or pi package. Several accounts per subscription, with failover between them. "Daily warm-up" starts each Claude and ChatGPT account's 5-hour window at times you choose.
- **Coding plans sold as keys** — GLM, Kimi Code, Volcengine, Bailian, StepFun.
- **Pay-as-you-go keys and local models** — presets for Anthropic, OpenAI, Gemini, Vertex, Bedrock, DeepSeek, Mistral, Groq, OpenRouter, Vercel AI Gateway, Together, Fireworks, Ollama, LM Studio and many more; model lists come from the vendor and models.dev.

**Any model, any agent.** A searchable list of `provider/model` per agent; magpie rewrites the one key that matters in the agent's own config file, atomically, keeping comments and formatting. **Profiles** ("Budget", "Focus") switch all agents in one move. It supports about 90 agents, including Claude Code, Claude Desktop, Codex, Gemini CLI, OpenCode, Cursor CLI, Zed, VS Code, Copilot CLI, Cline, [[Hermes Agent]], [[DeepSeek Harness]], [[oh-my-pi]] and OpenClaw.

**Routing groups** — several models an agent picks as one (`group/daily-coding`):

| Mode | What it does |
|---|---|
| `smart` | of the subscriptions with quota left, use the one that renews soonest |
| `order` | first model until it can't answer, then the next |
| `rotate` | next member on each turn |
| `usage` | least-used member first |
| `pace` | the account with the most of its week left per hour until reset |

A conversation stays with the account that answered it while the vendor's prompt cache is worth keeping. Groups can contain groups. **Intent routing** has a small model of your choice read each new turn and send it to a strong or a cheap model.

**Privacy masking** (off by default, Settings → Privacy): API keys, private keys, tokens, emails and checksum-valid card and ID numbers in a prompt are replaced on your machine with placeholders such as `{{API_KEY_k3v9x2mq}}`, and put back in the reply, including streamed tool-call arguments. The same value always gets the same placeholder, so the prompt cache stays valid. An optional local model (1.6 GB, CPU) finds names, addresses and passwords no rule can. Values are held in memory only; if masking is on and can't run, the request is held back (503). The cost: the model never sees the real value, so a task about the value itself ("why is this token refused?") fails unless you put it under Never mask.

**Also:** gateway middleware plugins in JavaScript (`onRequest`, `onEvent`, `onResponse`) with ready-made packages modelled on New API (`param-override`, `model-map`, `system-prompt`, `word-guard`, `think-tags`); usage and cost per key, plan and account with OTLP export; quota windows (`magpie quota`) and a reminder before a window renews unused; local-network sharing with per-client limits; remote magpie, Docker, sync over WebDAV, S3 or an encrypted GitHub repo; a library that writes instructions, MCP servers, skills and subagents into each agent's files; web search, image and video tools for any agent over MCP; WSL agents wired on Windows.

### Download or use

Download from [usemagpie.ai](https://usemagpie.ai/), or `curl -fsSL https://usemagpie.ai/install.sh | sh`. Mac builds are signed and notarised, and every release file carries a GitHub Actions build attestation (`gh attestation verify <file> -R yetone/magpie-releases`). Also `go install github.com/yetone/magpie@latest`, Nix or the Docker image. The uninstall flag puts your agents' configs back as they were.

```bash
magpie provider add deepseek sk-…              # a preset needs only the key
magpie claude deepseek/deepseek-v4-pro          # Claude Code on DeepSeek
magpie group add "Opus anywhere" models=claude/claude-opus-5-5,copilot/claude-opus-5.5 routing=smart
magpie claude group/opus-anywhere               # fail over between subscriptions
magpie quota                                    # what's left on every plan
```

## Reasoning for

The problem is real for me: I pay for more than one plan, and each one works only in the agent it was bought for. magpie solves that at the config level (it edits each agent's file for you) and at the traffic level (one gateway, failover between accounts). Compared with [[OmniRoute]], which I keep under conditions, magpie is aimed at subscriptions and agent configs, while OmniRoute is aimed at free tiers, hundreds of API providers and token compression.

The masking feature is the most interesting part to me: agents read `.env` files and logs, and a masking layer that works on the stream, keeps placeholders stable for the cache and fails closed is the right design. It is off until you turn it on.

Caveats:

- **Vendor terms.** Using a Claude, ChatGPT or Copilot subscription inside a different agent may break that vendor's terms. The [[last30days]] README quotes an r/ClaudeCode comment that running OpenClaw through anything other than the API meant "you were gonna get banned eventually". I would not route a client's work or my main account through a pooled subscription before checking the terms.
- **It reads your other agents' sign-ins by default.** magpie finds subscriptions by reading Claude Code's and Codex's credential files and the Keychain. Turn it off in Settings → Privacy → Subscription accounts, with `magpie accounts discovery off`, or per run with `MAGPIE_NO_ACCOUNTS=1`.
- **A daily usage ping** (random id, version, system, which agents, providers and models by magpie's own ids, plus partner-listing counts). `DO_NOT_TRACK=1` turns it off. Partner links go through `usemagpie.ai/go/…`, which counts clicks whatever the settings.
- **Sponsors and partners** (Kimi plus five sponsor logos in the README) are listed first in the add sheet and the Plugins page — the same pattern as OmniRoute's affiliate links.
- **Closed contribution.** The repository doesn't take pull requests; feedback goes to Discord.

Not tried yet.

## Alternatives considered

- [[OmniRoute]] — self-hosted gateway over hundreds of providers' free tiers, quota-aware fallback and a 12-engine compression stack
- [[LiteLLM]] — the mature API gateway for production apps; keys, not subscriptions
- [[oh-my-pi]] — does its own routing and credential rotation inside one agent
- CC Switch — the provider switcher whose config magpie can import

## Resources

- 🔗 Repo: https://github.com/yetone/magpie · site and docs: https://usemagpie.ai/ · [reference](https://github.com/yetone/magpie/blob/main/docs/reference.md) · [privacy page](https://usemagpie.ai/docs/privacy) · [plugins](https://github.com/magpie-community/plugins)
- 📖 Related: [[Token Optimization for Claude Code]] · [[LLM App Engineering Stack]] · [[AI Tools Map]]

---
Template: [[templates/tool]]
