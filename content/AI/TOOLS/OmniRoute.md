---
title: "OmniRoute"
date: 2026-09-06
enableToc: true
openToc: true
tags: ["tool", "ai", "llm", "gateway", "proxy", "token-optimization", "cost-optimization", "mcp", "self-hosted", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-10-12_diegosouzapwOmniRoute Never stop coding. Free MIT AI gateway.md", "_raw/processed/2026-12-02_yetonemagpie Pool every plan you pay for.md", "_raw/processed/2026-12-09_openrouter-state-of-ai-2026.md"]
agent-created: true
agent-reviewed: 2026-11-27
summary: "cheaper-inference/OmniRoute (moved from diegosouzapw on 2026-10-21; owned by the Cheaper Inference gateway org) — self-hosted MIT AI gateway: one OpenAI-compatible endpoint over ~380–393 providers and 1,400+ models, quota-aware auto-fallback across 20 routing strategies, and a 12-engine compression stack (RTK → Caveman) that cuts 15–95% of tokens transparently. v3.8.53 (2026-11-06)."
status-checked: 2026-11-13
project-status: active
repo: "https://github.com/cheaper-inference/OmniRoute"
---
# OmniRoute

> [!success] Status check 2026-11-13 — active
> **Verdict:** Commits landed on the default branch on 2026-11-12, and v3.8.53 shipped 2026-11-06 with 1,189 changelog entries from 1,162 commits by 222 contributors.
> **Last release:** v3.8.53, 2026-11-06 (GitHub release; npm omniroute 3.8.53 published the same day). · **last commit:** 2026-11-12 · **licence:** MIT (repo LICENSE and npm). A separate, private OmniRoute-Enterprise-Cloud repo exists in the new owner org…
> **Repo:** https://github.com/cheaper-inference/OmniRoute — **moved/renamed:** Yes. The repo was transferred from diegosouzapw/OmniRoute to the cheaper-inference GitHub organisation on 2026-10-21 (issue #17871; CI broke briefly that day, #17866).
> **Changed since this note:** (1) Ownership: transferred to the cheaper-inference org on 2026-10-21, the org of a commercial sponsor that resells model access, with a private enterprise cloud repo alongside. This sharpens the note's monetisation caveat.

> [!important] My decision 2026-11-27 — keep, with conditions
> OmniRoute stays, under conditions. Still MIT, but since 2026-11-19 the copyright holder in LICENSE is "Cheaper Inference - Created by Diego Souza". Self-hosted only, pinned to `3.8.54` (from npm, or a Docker image referenced by digest, never `latest`), with the desktop app's self-update off, because since v3.8.54 it updates from the sponsor's org. With client data only providers covered by a data processing agreement: no Cheaper Inference gateway and no free providers. I revisit this if the licence or the maintainer changes.

🗒️ **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** — a free, self-hosted **AI gateway**: one OpenAI-compatible endpoint (`http://localhost:20128/v1`) fronting **~380 providers and 1,400+ models** (the v3.8.53 README says 380, the v3.8.54 development branch says 393 and the repo description says 375), with quota-aware auto-fallback and a transparent token-compression pipeline. Works with [[Claude Code]], Codex, [[Grok Build|Cursor]], OpenCode, Cline and Copilot. MIT, v3.8.53 (2026-11-06) as of the 2026-11-13 check (first ingested at v3.8.51, re-clipped at v3.8.52). Node.js `>=22.22.2 <23` or `>=24 <27` (npm `engines`).

Until 2026-10-21 the repo lived under Diego Souza's personal account (`diegosouzapw/OmniRoute`); since then it belongs to the **cheaper-inference** GitHub org, the org of the Cheaper Inference paid model-reselling gateway that the README lists as a sponsor. Old URLs redirect. Diego is still credited as creator and wrote 607 of the 1,162 commits in the v3.8.53 cycle. The org also holds OmniCopilot, prompt-studio and, going by the description of a fork created there on 2026-11-03, a private OmniRoute-Enterprise-Cloud repo whose terms aren't public. The npm name (`omniroute`) didn't change; the GHCR image is now `ghcr.io/cheaper-inference/omniroute`. Since v3.8.54 (2026-11-17) Docker images also ship under the `cheaperinference` org on Docker Hub and the desktop app updates from `cheaper-inference/OmniRoute`; since 2026-11-18 new installs pull `cheaperinference/omniroute`, while `diegosouzapw/omniroute` keeps its history and the `:next` channel. On 2026-11-19 the copyright line in LICENSE changed from "diegosouzapw" to "Cheaper Inference - Created by Diego Souza" (still MIT).

🚀 The headline claim: **~1.62B free tokens/month** (it was ~1.47B at v3.8.51), now framed explicitly as "bring your own provider accounts". At v3.8.53 it is computed from a catalog of 485 free-tier entries across 34 recurring pool keys (489 and 35 at v3.8.52; the v3.8.54 branch says 466), with up to ~2.22B in the first month once signup credits count. It is published with the methodology, re-audited every two weeks, and explicitly allowed to *go down* when a provider ends a free tier. Quotas that open only after a regional identity check (ModelScope today, about 6M) are shown apart and never summed into the headline.

> **Update 2026-10-12 (v3.8.51 → v3.8.52):** counts moved as above, the README's description of `auto/chaos` changed (corrected below), and it now lists new features. See [Update at v3.8.52](#update-at-v3852).
>
> **Update 2026-11-13 (v3.8.52 → v3.8.53):** ownership moved to the cheaper-inference org, counts moved again, and a fresh install no longer promises keyless routing. See [Update at v3.8.53](#update-at-v3853).

## Links
### Description
🧩 What it does:

- **Keyless start, no longer guaranteed** — up to v3.8.52 the README said a fresh install already answers `{"model":"auto"}` by routing to keyless free backends (OpenCode Free, Pollinations, and friends). The v3.8.53 README says the opposite: `auto` needs an eligible route, a fresh install can have no eligible keyless target, and a keyless provider may reject third-party clients. Plan on connecting at least one account of your own.
- **Combos + 20 routing strategies** (19 at v3.8.52) — a combo is a chain of models OmniRoute moves across automatically when quota runs out, a provider fails, or cost spikes. Strategies include `priority`, `cost-optimized`, `headroom`, `reset-aware`, `context-relay`, `cache-optimized`, `lkgp` (last-known-good path), `fusion` (model panel + judge) and `pipeline` (chained steps).
- **Zero-config `auto` variants** — `auto` (balanced, sticks to the last good provider), `auto/coding`, `auto/fast`, `auto/cheap`, `auto/subscription` (only the subscription quota you already pay for; fails closed rather than falling back to billable models), `auto/thrifty` (plan quota first, then the cheapest paid options one rung at a time), `auto/offline` (most quota headroom first), `auto/smart` (quality-first plus 10% exploration), `auto/lkgp`, `auto/chaos` (parallel fan-out to a panel of models, one per provider and five by default, returning a single answer; the v3.8.51 README described it as fault injection for resilience testing, so the docs changed under me). The Auto-Combo engine scores every candidate on 16 live factors.
- **12-engine compression stack** — see below; 15–95% fewer tokens with no client changes.
- **Full CLI, 80+ commands** — `omniroute` (serve), `chat` (TUI), `setup`, `doctor`, plus `omniroute run claude|codex|aider|goose|opencode|qwen|gemini` to launch a CLI through the gateway with credentials injected per process and no config files written.
- **Remote mode** — run OmniRoute on a VPS and drive it from your laptop with the same CLI and scoped `read`/`write`/`admin` tokens; process-spawning routes stay loopback-only.
- **Agent-drivable** — MCP over stdio (`omniroute --mcp`), HTTP (`/api/mcp/stream`, **110 tools**, 33 scopes) and SSE; A2A via `/.well-known/agent.json`; REST, webhooks.
- **Private & local-first** — SQLite on your machine, AES-256-GCM at rest, prompt-injection guard on every LLM route, opt-in credential-masking guardrail, optional OIDC gate for the dashboard.
- **Runs anywhere** — npm or Bun global, Docker, source, Nix/devbox, Arch AUR, Electron desktop, Termux on Android, PWA.

### Download or use
```bash
npm install -g omniroute       # or: bun add -g omniroute
omniroute
```
On npm 11+ the global install may block OmniRoute's required `postinstall`; the README gives an `--allow-scripts=omniroute,…` list for that, and says the list can change between releases. Dashboard at `http://localhost:20128`, API at `http://localhost:20128/v1`. Then Dashboard → **Providers** → connect a provider with your own account or API key, after checking its terms in the Free Tiers Guide. I used to suggest Kiro AI here; Kiro is now marked `tos: avoid` and is excluded from `auto` routing by default, even when connected.

Point a coding agent at it in one command:
```bash
omniroute run claude   --model openai/gpt-5.4
omniroute run codex    --model glm/glm-5.2
omniroute configure codex          # or: claude opencode qwen aider goose gemini cline continue kilo
```
Give Claude Code the whole gateway over MCP (the README prints `claude mcp add-server … --type http --url …`, which isn't Claude Code's documented syntax; this is):
```bash
claude mcp add --transport http omniroute http://localhost:20128/api/mcp/stream
```

## Reasoning for
This is the first gateway I've found that treats **token compression as a first-class routing concern**, not an afterthought — and it ships the two engines I already run separately, [[Caveman]] and [[Headroom]] (as the vendored GCF codec), inside one pipeline. That makes it a direct competitor to hand-assembling the stack from [[Token Optimization for Claude Code]].

Where it earns attention:
- **Quota-aware fallback across free tiers** is the actual pain it solves. Stacking free tiers by hand means dozens of SDKs, dozens of rate limits, and no idea how much headroom is left.
- **`X-OmniRoute-Decision` on every response** names the strategy, provider and latency that served it — routing transparency you can actually debug.
- **`omniroute run <cli>`** avoids the usual mess of rewriting each agent's config file to point at a proxy.

Where I'd be careful:
- Enormous surface for one project (147 domain modules, 222 migrations and 56,000–60,000+ test declarations per the v3.8.53 README, up from 122 / 169 / 39k at v3.8.51) and a fast release cadence (1,162 commits in the v3.8.53 cycle alone) — that's a lot of moving parts between me and the model.
- Heavy affiliate/partner monetisation in the README. Disclosed openly, but it does shape which providers get top billing. Since 2026-10-21 this is sharper: the repo is owned by the org of Cheaper Inference, a gateway that resells frontier models and is itself one of the providers OmniRoute can route to, with a private enterprise-cloud repo alongside. The README says "sponsorship never affects routing priority"; I take that at face value but would watch which providers the defaults and docs push.
- The stealth layer (`wreq-js` JA3/JA4 TLS fingerprint impersonation) exists to make provider endpoints accept traffic they might otherwise refuse. Know that before pointing it at an account you care about.

## The 12-engine compression stack
Default stacked combo is `RTK → Caveman`, and savings compound: `1 − (1 − 0.80) × (1 − 0.46) = 89.2%` (range 78.4–94.6%).

| # | Engine | What it does |
| --- | --- | --- |
| 1 | Session-Dedup | Drops content repeated across turns (content-addressed) |
| 2 | CCR | Archives large blocks behind retrieve markers, fetched on demand |
| 3 | Lite | Whitespace + image-URL trimming |
| 4 | RTK | Smart tool-result filtering, dedup and truncation (command-aware) |
| 5 | Responses Tool Output | Lossless-first JSON for shell/patch/search/build output |
| 6 | **[[Headroom]]** | Lossless tabular compaction of JSON arrays (~30%) via a vendored GCF codec |
| 7 | Relevance | Extractive sentence scoring against the last user query |
| 8 | **[[Caveman]]** | Rule-based prose compression (~65–75% on output) |
| 9 | Aggressive | Summarization + progressive aging of old turns |
| 10 | LLMLingua-2 | ML semantic pruning via MobileBERT ONNX — code-safe, async |
| 11 | Ultra | Heuristic token pruning with an optional small-model tier |
| 12 | OmniGlyph | Experimental context-as-image encoding (opt-in, most aggressive) |

Code blocks, URLs and structured data are always preserved byte-perfect. One-click presets: Lite ~15% · Standard (Caveman) ~30% · Aggressive ~50% · Ultra ~75% · RTK 60–90% · **Stacked (RTK → Caveman) 78–95%**.

Beyond the engines: **output styles** (terse prose, less code, [[Ponytail]]'s lazy-senior-dev YAGNI ladder, action-first ADHD mode, classical-Chinese terse), an **adaptive context-budget dial** that escalates only the cheapest lossless engines needed to fit the model's window, and per-request control via the `x-omniroute-compression` header. The applied plan echoes back in `X-OmniRoute-Compression`.

## Update at v3.8.52
Re-clipped on 2026-10-12 (the earlier snapshot is archived in `_raw/processed/2026-09-06_…`). What changed or is new in the README:

| | v3.8.51 note | v3.8.52 README |
|---|---|---|
| Providers | 352 | ~358 (357 to 359 depending on the section) |
| Chat model IDs | ~1,312 | 1,312 (title says "1200+") |
| Free-tier catalog | 444 entries, 34 pool keys | 489 entries, 35 pool keys |
| Free tokens / month | ~1.47B | ~1.62B (up to ~2.22B in month one) |
| CLI / agent integrations | not counted | 36 (26 coding CLIs + 10 agents) |
| `auto/chaos` | fault injection | parallel panel fan-out, one answer |

New or newly highlighted features:

- **Modality Bridge** (vision, audio, video) and an opt-in **Radar** free-model catalog overlay, both landed around v3.8.50.
- **Quota-Share routing:** splits a shared account's quota fairly across pooled keys, work-conserving so idle slices are lent out. Plus live quota telemetry and adaptive admission (heavy chat requests queue instead of returning 503).
- **OmniConductor:** inbound A2A delegation to your own agent fleet, with Conductor skills on the Agent Card and a dashboard panel with push-to-talk voice chat.
- **Compression hardening:** inflation guard on by default, Caveman packs for German, French, Japanese and classical Chinese, RTK filters for Gradle and .NET output.
- **Transparent MITM decrypt (TPROXY):** captures CLIs that ignore proxy environment variables, using a per-hostname CA and a trust-store installer. Powerful for debugging; it also means installing a root certificate, so I would keep it off any machine holding real credentials.
- **Sponsors and affiliates:** Kimi (Moonshot AI) is named a founding "Open Source Friend" whose credits power the merge-validation stage, and a gateway (Cheaper Inference) is a second sponsor. The README also carries affiliate links, labelled as such. This strengthens the "heavy monetisation" caveat above rather than changing it.
- **Supporter tier:** a separate, mutable ceiling of "approximately 3B tokens/month at most", explicitly not a guarantee.

## Update at v3.8.53
Checked on 2026-11-13 against the repo, the v3.8.53 release (2026-11-06; 1,189 changelog entries from 1,162 commits by 222 contributors) and npm. v3.8.54 is in progress on the default branch `release/v3.8.54`.

| | v3.8.52 | v3.8.53 |
|---|---|---|
| Repo owner | `diegosouzapw` | `cheaper-inference` org (transferred 2026-10-21) |
| Providers | ~358 | 380 in the README (393 on the v3.8.54 branch, 375 in the repo description) |
| Models | 1,312 chat model IDs | 1,400+ (repo description) |
| Routing strategies | 19 | 20 |
| Free-tier catalog | 489 entries, 35 pool keys | 485 entries, 34 pool keys |
| Free tokens / month | ~1.62B | ~1.62B, framed as "bring your own provider accounts" |
| CLI / agent integrations | 36 (26 + 10) | 39 (28 coding CLIs + 11 agents) |
| Fresh install | keyless `auto` works | may have no eligible keyless route |

Unchanged: MCP still exposes 110 tools, and the compression stack is still 12 engines with `RTK → Caveman` as the default stack.

New in v3.8.53 that I'd note:

- **Dashboard re-skin** on a vendored "Keak CI UI Kit".
- **Team billing:** cost centers with shared soft budgets and team usage reporting.
- **Microsoft Entra ID tokens** accepted on `/v1/*` instead of a static API key, with Entra groups mapped onto OmniRoute key groups.
- **Opt-in Gemini prompt-cache mode** (`geminiPromptCacheMode`, off by default) for Antigravity Gemini targets.
- **Proxy subscriptions:** subscription URIs and Clash nodes are turned into outbounds.
- **Bun-first packaging** for global installs.

## Alternatives considered
- **[[oh-my-pi]]** — a coding agent rather than a gateway, but it does its own routing in the harness (fallback chains on 429s, round-robin credentials, path-scoped model sets), so for one agent it can replace the gateway layer.
- **[[magpie]]** — a desktop app and local gateway aimed at a different pool (added 2026-12-02): the subscriptions you already pay for (Claude, ChatGPT, Copilot, Gemini, Grok, coding plans sold as keys) rather than hundreds of providers' free tiers. It rewrites each agent's own config file (about 90 agents) instead of launching CLIs through a wrapper, and its routing groups (`smart` = the subscription that renews soonest, `order`, `rotate`, `usage`, `pace`) play the role of OmniRoute's combos. No compression stack. Its secret masking is off by default, like OmniRoute's opt-in credential-masking guardrail, and it fails closed (503) when on and broken. Same caveats in a different shape: sponsors listed first, a daily usage ping, it reads other agents' sign-ins by default, and pooling a vendor's subscription into another agent may break that vendor's terms. MIT.
- **[[LiteLLM]]** — the mature, boring choice: 100+ APIs in unified OpenAI format with cost tracking and guardrails. No compression stack, no free-tier quota arbitrage, far smaller surface. Better fit for production.
- **[[OpenRouter]]** — hosted, not self-hosted; you pay a margin and hand over your traffic, but there's nothing to run or patch. *(Added 2026-12-09, from OpenRouter's own [[State of AI 2026 (OpenRouter)]].)* "Hand over your traffic" can be narrowed: zero data retention (ZDR) restricts routing to providers that have committed not to log or keep prompts, and provider allow/block lists pin who serves a request. Its router scores providers on effective price including cache hits, speed, reliability and tool-call quality, which is the hosted version of OmniRoute's routing strategies.
- **[[Ollama]]** — different axis entirely: local models rather than routing to remote ones. Complementary; OmniRoute ships an Ollama provider card.
- **Rolling your own** — [[Caveman]] + [[Headroom]] + a thin proxy gets most of the token savings with a fraction of the moving parts.

## Resources
- 🔗 Repo: [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) (formerly `diegosouzapw/OmniRoute`; old links redirect) · [v3.8.53 release](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.53) · [transfer issue #17871](https://github.com/cheaper-inference/OmniRoute/issues/17871) · [omniroute.online](https://omniroute.online/) · [npm](https://www.npmjs.com/package/omniroute)
- 🔗 [Auto-Combo engine](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.53/docs/routing/AUTO-COMBO.md) · [Compression engines](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.53/docs/compression/COMPRESSION_ENGINES.md) · [Free tiers methodology](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.53/docs/reference/FREE_TIERS.md)
- 🔗 [Provider reference](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.53/docs/reference/PROVIDER_REFERENCE.md) · [CLI integrations](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.53/docs/guides/CLI-INTEGRATIONS.md) · [vs alternatives](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.53/docs/comparison/OMNIROUTE_VS_ALTERNATIVES.md)
- 📖 Related: [[oh-my-pi]] · [[LiteLLM]] · [[Caveman]] · [[Headroom]] · [[Ponytail]] · [[Token Optimization for Claude Code]] · [[Ollama]] · [[Context Engineering]]

---
Template: [[templates/tool]]
