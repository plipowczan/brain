---
title: "OpenRouter"
date: 2026-12-09
enableToc: true
openToc: true
tags: ["tool", "ai", "llm", "gateway", "api", "inference", "cost-optimization", "privacy"]
type: tool
sources: ["_raw/processed/2026-12-09_openrouter-state-of-ai-2026.md"]
agent-created: true
summary: "Hosted LLM gateway: one API to models from dozens of labs and 100+ inference providers, a router that scores each provider endpoint on effective price, speed, reliability and output quality, and guardrails (spend limits, ZDR, model and provider lists)."
homepage: "https://openrouter.ai/"
---
# OpenRouter

A hosted gateway for language models: one API key and one API in front of models from dozens of labs. For open-weight models, many inference providers often serve the same weights and compete for each request. It's the hosted counterpart to self-hosted gateways like [[LiteLLM]] and [[OmniRoute]], and many agent tools ship it as a ready-made provider preset ([[Hermes Agent]], [[magpie]], [[Mika]]).

> The facts about the platform come from OpenRouter's own [[State of AI 2026 (OpenRouter)]] report, so it is the vendor describing itself. The cross-references to other tools (which ones offer it as a provider, the Headroom caveat) come from those tools' notes. I haven't checked OpenRouter's docs or pricing page for this note.

## Links
### Description
- **Scale (Dec 2025–Nov 2026):** 3.13 quadrillion tokens and 209 billion requests. About 1.8 new models a day, and 108 inference providers serving traffic in November (65 a year earlier). An endpoint is one model–provider combination.
- **The router.** Until October 2026 it ranked providers mostly by input price. Since late October (all models from early November) it scores each endpoint's real-time **Routing Cost** from:
  - realized effective price, including cache hit rates
  - speed: time to first token and throughput
  - reliability and rate limits
  - output quality, such as well-formed tool calls

  Endpoints within **1.3× of the best expected total cost** (the "green zone") get most requests. A faster, more reliable provider can therefore charge more and still win traffic.
- **Same model, many prices.** In November 50 providers served DeepSeek V4.1 Flash 1017, with effective prices 17× apart (\$0.0064–\$0.107 per million tokens).
- **Guardrails** (247,000 set on the platform):
  - **Spend limits**, in 43% of guardrails. In October only 2% of spend-limited keys hit their limit, so they work as circuit breakers.
  - **Zero data retention (ZDR):** routes only to providers that have committed not to log or keep prompts and completions. Accounts with ZDR on send 22% of all spend.
  - **Model allow/block lists** and **provider allow/block lists or controls**.
  - **Data-region pinning**, still rare (4% of large organizations' guardrails).
- **Bring your own key (BYOK)** and **free models** exist. The report excludes both from its "paid usage" figures.

### Download or use
- Web and API at [openrouter.ai](https://openrouter.ai/). Tools that accept an OpenAI-compatible base URL can usually point at it. Several notes here mention it that way: [[OpenWiki]], [[Overmind]], [[Ruflo]], [[Marker]].

## Reasoning for
- **Trying models without integrations.** Switching labs means changing a model name. The report's retention data shows how many accounts do exactly that and leave.
- **Many models side by side.** The average paid account used 4.6 models in November. Hub-and-spoke (one daily driver plus specialists) describes about 60% of organizations. A router fits that pattern better than one SDK per lab.
- **Client work needs the guardrails.** ZDR plus provider allow-lists turn "client data never goes to an unvetted endpoint" into configuration. That's the security-aware routing idea from [[Jev Engineering for Coding Agents]].
- **Weak points:**
  - It's a hosted third party: all traffic passes through it.
  - The provider behind a request changes minute to minute unless pinned.
  - Its own report is the only source behind this note.
  - [[Headroom]] notes that its `wrap` mode would send an OpenRouter key's traffic to OpenAI unless the base URL is set.

## Alternatives considered
- **[[LiteLLM]]**: self-hosted proxy with the same "one OpenAI-format API" idea, plus budgets and virtual keys. Its note lists OpenRouter as the hosted, zero-ops alternative.
- **[[OmniRoute]]**: self-hosted, free-tier and quota arbitrage plus a compression stack. More moving parts, no third party in the path.
- **[[magpie]]**: pools subscriptions you already pay for, rather than pay-per-token APIs.
- **Native provider SDKs**: no middleman, but you build fallback, cost tracking and model switching yourself.

## Resources
- [openrouter.ai](https://openrouter.ai/)
- [[State of AI 2026 (OpenRouter)]]: what flows through the platform in 2026, and the source of this note
- [State of AI 2026 chart data (JSON)](https://openrouter.ai/state-of-ai-2026.json) · [reading guide (llms.txt)](https://openrouter.ai/state-of-ai/2026/llms.txt)

---
Template: [[templates/tool]]
