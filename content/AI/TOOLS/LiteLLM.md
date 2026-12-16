---
title: "LiteLLM"
date: 2026-07-24
enableToc: true
openToc: true
tags: ["tool", "ai", "llm", "gateway", "proxy", "cost-optimization", "python", "rust", "open-source"]
type: tool
sources: ["https://github.com/BerriAI/litellm", "_raw/processed/2026-12-09_openrouter-state-of-ai-2026.md"]
agent-created: true
summary: "Open-source AI Gateway — call 100+ LLM APIs in unified OpenAI format, with cost tracking, load balancing, guardrails and logging; Rust core + Python SDK, self-hostable proxy"
status-checked: 2026-11-13
project-status: active
repo: "https://github.com/BerriAI/litellm"
---
# LiteLLM

> [!success] Status check 2026-11-13 — active
> **Verdict:** Commits land on main several times a day (latest 2026-11-13), and stable, LTS and patch releases shipped almost daily in November 2026 (e.g. v1.108.0 LTS 2026-11-04, v1.109.0 2026-11-11, v1.109.1 and 1.108.7 LTS 2026-11-12).
> **Last release:** v1.109.1, 2026-11-12 (latest non-prerelease on GitHub; PyPI litellm 1.109.1 uploaded 2026-11-12). · **last commit:** 2026-11-13 · **licence:** Mixed, which is why GitHub reports NOASSERTION. The root LICENSE puts everything under MIT except the…
> **Repo:** https://github.com/BerriAI/litellm
> **Changed since this note:** (1) Versions went from v1.93.0/1.94.0 (July) to v1.109.1, one minor version per weekly stable release; from the week of 2026-11-02, rc and stable releases ship on Tuesdays instead of Saturdays. (2) A new LTS line (1.108.x, from 2026-11-04) with an 'lts' Docker tag…

`BerriAI/litellm` — an open-source **AI Gateway** that lets you call 100+ LLM APIs (OpenAI, Anthropic, Azure, Bedrock, VertexAI, vLLM, Nvidia NIM, Ollama, HuggingFace…) through **one unified OpenAI-format interface**. Ships in two shapes: a **Python SDK** (import it in code) and a **Proxy Server / Gateway** (a self-hosted service that sits in front of every provider and adds cost tracking, virtual keys, load balancing, rate limits, guardrails, and logging). A Rust core drives the hot path for speed.

For my context this is the **provider-abstraction layer** of the [[LLM App Engineering Stack]] — write once against the OpenAI schema, swap models without touching app code, and get per-key cost accounting for free. It's also the fan-out target of observability tools: [[Langfuse]] traces "any of 100+ models" specifically *through* LiteLLM.

> ⚠️ Supply-chain note: a malicious release hit the LiteLLM ecosystem on 2026-03-24 — which is why [[Browser Use]] dropped it from its core. Pin versions, use the `-stable` Docker tags, and verify cosign signatures (below) before deploying.

## 🔗 Links

### Description
- Repo: https://github.com/BerriAI/litellm
- Docs: https://docs.litellm.ai
- Proxy quick-start (E2E): https://docs.litellm.ai/docs/proxy/docker_quick_start
- License: **MIT** core; some Proxy/Gateway features are under the separate [LiteLLM Commercial License](https://docs.litellm.ai/docs/proxy/enterprise)
- Release cycle: use the `-stable` Docker tags (12-hour load-tested before publish)

### Download or use
```bash
# SDK
pip install litellm
```
```python
from litellm import completion
# same call shape regardless of provider
resp = completion(model="anthropic/claude-sonnet-5",
                  messages=[{"role": "user", "content": "hello"}])
```
```bash
# Proxy / Gateway (self-hosted)
docker pull ghcr.io/berriai/litellm:main-stable
# verify image signature (cosign) — strongest supply-chain check
cosign verify ghcr.io/berriai/litellm:main-stable
```

## 🗒️ Description

### 🧩 Core features
- **Unified interface** — every provider mapped to the OpenAI chat/embeddings/completions schema; switch `model="…"` to change vendor.
- **Proxy Server (AI Gateway)** — virtual API keys per team/user, budgets & spend limits, cost tracking, load balancing / fallbacks across deployments, rate limiting.
- **Guardrails & logging** — pre/post-call hooks, PII masking, and log forwarding to Langfuse, Prometheus, S3, etc.
- **Reliability** — automatic retries and cross-provider fallback routing (e.g. Azure → OpenAI on failure).

### 🧩 Deployment
Self-host the proxy via Docker/Helm; images are **cosign-signed** to GHCR. Stable tags recommended for production; an Enterprise tier adds SSO/RBAC and support.

## ✍️ Reasoning for
- **Vendor independence** — I don't want app code coupled to one provider's SDK. LiteLLM makes the model a config value.
- **Cost governance** — the proxy's virtual keys + budgets are the cleanest way to cap spend per project or client (relevant to any multi-tenant client build).
- **Local + cloud mix** — routes to [[Ollama]] for local models under the same schema as hosted APIs.

Weak points: the 2026-03-24 supply-chain incident means version hygiene is non-negotiable; the proxy is another stateful service to operate; some gateway features are commercial-licensed, not MIT.

## Alternatives considered
- **[[OpenRouter]]** — hosted gateway, zero-ops but a third-party dependency and markup; LiteLLM is self-hostable. *(Added 2026-12-09, from OpenRouter's own [[State of AI 2026 (OpenRouter)]].)* Its router now picks a provider per request by effective price including cache hits, speed, reliability, rate limits and tool-call quality, not by input price alone. For client data it offers zero data retention (ZDR) and provider allow/block lists. Those are the two things a self-hosted LiteLLM setup has to replace with its own fallback rules and its own choice of providers.
- **Portkey** — similar gateway feature set, more managed/commercial.
- **Native provider SDKs** — no abstraction tax, but you re-implement fallback, cost tracking, and key management yourself.
- **[[Ollama]]** — solves *local* serving, not multi-provider routing; complementary, not a replacement.

## 🔗 Resources
- README: https://github.com/BerriAI/litellm
- Proxy docs: https://docs.litellm.ai/docs/proxy/quick_start
- Supported providers: https://docs.litellm.ai/docs/providers

---
Template: [[templates/tool]]
