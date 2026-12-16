---
title: "State of AI 2026 (OpenRouter)"
date: 2026-12-09
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "llm", "research", "trends", "agents", "open-weights", "pricing", "caching", "inference", "economics", "cost-optimization"]
type: knowledge-note
sources: ["_raw/processed/2026-12-09_openrouter-state-of-ai-2026.md"]
agent-created: true
summary: "OpenRouter's 2026 usage report (3.13Q tokens): agents send 79% of tokens, open-weight models win volume while closed models keep about three-quarters of spend, and price per token fell 84%, mostly from caching and traffic mix rather than list-price cuts."
---

# State of AI 2026 (OpenRouter)

## 🗒️ Description
OpenRouter's yearly report on what runs through its API: models from dozens of labs, often with several inference providers competing to serve the same model. It covers **3.13 quadrillion tokens and 209 billion requests from December 2025 to November 2026** (data through 2026-11-30, published December 2026). OpenRouter says itself that it is not the whole market, but it sees a wide cross-model slice of real usage.

This note is built from the report's text, which I pasted into the inbox. I didn't have the charts or the chart data, and the methodology part (Part VIII) came through as headings only. Caveats are at the end.

My one-line takeaway: in 2026 agents became the main consumers of tokens, and their economics are set by the cache. What a token costs now depends less on the list price than on how much of the context is reread from cache, which model family the traffic goes to, and how input-heavy the work is.

## 🔗 Links
- [[OpenRouter]]: the platform itself, its router and its guardrails
- [[AI Trends 2026]]: the analysts' forecasts for 2026; this report is a year-end measurement
- [[Token Optimization for Claude Code]]: why the cache is the lever that matters
- [[Jev Engineering for Coding Agents]]: the KV-cache thesis, and routing priced per context rebuild
- [[Fable 5.2 — Nine Rules for Using It (AI LABS)]]: Fable vs Opus, here seen from the market side
- [[AI Bubble — What Happens After the Crash]]: the Jevons paradox argument, here with numbers
- [[State of Developer Ecosystem 2026 (JetBrains)]]: the other big 2026 report, which surveys developers instead of measuring traffic
- [[LiteLLM]] · [[OmniRoute]]: self-hosted gateways, the alternative to a hosted router

## 🚀 Agents took over the traffic
- **Scale.** 25× more tokens than the year before (127T → 3.13Q). In the week of November 9 the platform processed 182T tokens, about 39× the same week a year earlier, and nearly half the year's tokens arrived in the last eight full weeks. About 1.8 new models went live per day.
- **The crossover.** Tokens from agentic API keys passed human ones in the week of February 2 (OpenRouter names February 6 as the first day). By November agentic keys sent **79% of tokens** (19% in December 2025) and **54% of spend**, but only **21% of requests**. In the week of November 23 agents used 8.3× the tokens humans did.
- **How "agentic" is measured.** Each key gets a score from 0 to 1 from a weighted classifier with seven signals, including tool-call rate, time between requests, turns per request and tools sent. A score of 0.5 or more counts as agentic, below 0.25 as human, the rest as mixed. The label describes how a key behaves, not who is behind it.
- **Agents behave differently** (October):

  | | Agentic keys | Human keys |
  |---|--:|--:|
  | Turns per conversation | 112 | 6 |
  | Requests that call a tool | 80% | 1% |
  | Median gap between requests | 8.5 s | 47 s |
  | Average tokens per request | 86,200 | ~3,500 |
  | Requests asking for structured output | 5% | 25% |
  | Input read from cache (Nov) | 91% | 27% |

- **Agents reread themselves.** 99% of agentic tokens are input: earlier instructions, files and tool results sent back at every step. Output per agentic request still doubled from December to October, and **reasoning was 59% of that output**.
- **Labs went agentic at different times.** Anthropic's agentic share jumped from 24% to 42% in the week Opus 4.5 launched (early December 2025) and kept rising. DeepSeek stayed in single digits until V4 Flash in late April, then went from 16% (April) to 52% (May). OpenAI went from 44% (July) to 71% (August). By November Google was the only lab still under 50%, though its newest models (Gemini 4 Argon) are in the upper 80s. Coding-heavy labs went agentic first.
- **What each lab is used for.** Software is 72% of Moonshot AI's classified tokens but 17% of Google's, where data work leads (31%). OpenAI splits about evenly between data (38%) and software (36%). Specialists exist too: 99% of the tokens of TypeSafe's Jev go to data and classification work, and Perplexity also specializes.

## 💰 Price per token fell 84%, and list prices weren't the main reason
A million paid tokens cost \$0.88 on average in the first full week of January 2026 and \$0.14 in the week of November 23. The fall was steepest in mid-summer (\$0.57 in the week of July 13, \$0.28 by early September).

OpenRouter splits the decline into its drivers with a Shapley decomposition. The numbers are percentage points of the 84%:

| Driver | Points | What happened |
|---|--:|---|
| Prompt caching | 33 | Cached share of paid input went from 28% to 85% |
| Shift to open-weight models | 28 | Paid open-weight tokens grew 123×, closed-weight 15× |
| More input-heavy traffic | 16 | Input:output ratio went from 11.5 to 45.7 |
| Cheaper newer models | 3 | Traffic moving to cheaper successors or cheaper siblings |

- **The cache is the biggest lever.** On average an uncached input token costs nearly 8× a cached one, and an output token 28×. Providers raced for it. In January 14 open-weight providers had meaningful agentic traffic, with a median agentic cache rate of 55%, and only DeepSeek was above 80%. By November there were 75, with a median of 91%: 61 above 80% and 41 above 90%. DeepSeek led at 99%, then Databricks and Pareto Inference (98%) and Inferact vLLM (96%). SiliconFlow went from 16% to 91%, NVIDIA from 11% (June) to 91%. OpenRouter estimates that flat cache rates would have cost its customers hundreds of millions more.
- **The mix effect.** Open-weight prices fell 79% and closed-weight prices 58%, yet the platform average fell 84%, more than either group. Volume moved toward the group that was already cheap.
- **Input-heavy agents lower the blended price** mechanically, because each output token is spread over more input. Human keys stayed at about 8 input tokens per output token all year. Agentic keys went from 61 to **94**.
- **Agentic traffic flipped from the most expensive to the cheapest.** Agentic keys paid \$1.00 per million in January (human keys \$0.82) and \$0.12 by November (−88%), against \$0.41 for human keys.
- **List prices do get reset, at successor launches.** Labs rarely discount a model they already sell. At January's token mix, 7 of 11 successor models launched cheaper. The biggest cuts were in the small tiers: Haiku 5.5 −85% vs Haiku 4.5 (\$1.08 → \$0.16), GPT-6 Luna −68% vs GPT-5 mini, DeepSeek V4.1 Flash 1017 −37% vs V3.2. Sonnet 5.5 came in 34% cheaper and Opus 5.5 20% cheaper. Some went up: Kimi K3.1 Pro +175% vs Kimi K2, Gemini 3.8 Flash +38%, GLM 5.3 +36%.
- **Each lab got cheaper for its own reasons:**

  | Lab | Blended price/M, Jan → Nov | Main reasons |
  |---|---|---|
  | DeepSeek | \$0.34 → \$0.03 (−90%) | Cheaper new releases; cache rate 8% → 91% |
  | Anthropic | \$2.72 → \$0.82 (−70%) | List cuts on Haiku, Sonnet and Opus 5.5 (31 points, Opus 18); Opus grew 30% → 47% of tokens and Fable reached 6%, but Haiku also grew 11% → 24%, so the family mix netted out |
  | Moonshot AI | \$0.63 → \$0.44 (−30%) | Moved upmarket (Kimi K3, K3.1 Pro: +62 points), offset by cache 37% → 91% and input-heavy coding |
  | Google | \$0.72 → \$0.52 (−27%) | Pricier new models (+9 points); smaller cache gain (29% → 51%) on more human traffic |

- **Price by task spans two orders of magnitude**, from \$0.05 per million for embeddings to \$10.87 for speech transcription. Most text work sits between \$0.07 and \$0.28: software implementation (18% of classified tokens) \$0.15, debugging \$0.12, classification and tagging (16%) \$0.10. Math and logic is the text outlier at \$1.01. Media lives in its own regime: images \$3.15, video \$6.32, speech synthesis \$9.53. **Media is 12% of classified spend on about 1% of tokens.**
- **The cheapest model in a family isn't always the most used.** At six of the ten largest labs, traffic pools at the bottom of the price ladder: MiniMax M3.1 Flash (\$0.003) carried 81% of MiniMax's tokens, DeepSeek's two cheapest Flash models 84%, and GPT-6 Luna (\$0.052) 45% of OpenAI's, out of 53 paid models priced \$0.05–\$19.25. The exceptions: Opus 5.5 carried 47% of Anthropic's tokens (3× Haiku 5.5), Gemini 3.8 Flash led Google above its cheaper options, Grok 4.7 carried two-thirds of xAI's, and Kimi K3 (\$0.66) 70% of Moonshot's. Moonshot's average price (\$0.59) was higher than Google's (\$0.56) and OpenAI's (\$0.36), so open-weight no longer means cheap.

### Jevons paradox, then a wobble
From the week of January 5 to the week of November 23, **paid tokens grew 52×, price per token fell 84%, and paid spend grew 8.4×**. For nine months that was the Jevons paradox in action: cheaper tokens unlocked more work, and total spend rose with them.

Then weekly spend reached 8.2× January's level (week of October 5) and stayed flat for six weeks. It was at 7.6× on November 16, while paid tokens rose from 31× to 44×, and it passed its October level only in the last week of November. Month on month, spend growth was in low single digits against 33% for tokens. OpenRouter offers two explanations: tighter AI budgets after months of expansion, or ultra-cheap agentic models (V4.1 Flash 1017) taking demand from pricier tiers. Spend also stalled for about six weeks in October–November 2025 and about seven at the end of 2024, and both times it roughly quadrupled over the next four months.

## 🧩 Open-weight wins volume, closed wins spend
- **Tokens:** open-weight share went from 31% (week of December 1, 2025) to **73% (November 9) and 78% (November 23)**. The roughly-30% equilibrium from last year's report didn't hold. Kimi K2.5 and MiniMax M2.5 first pushed it past 50% in February. Closed releases (Xiaomi MiMo-V2-Pro, Alibaba Qwen3.6 Plus) knocked it back to 31% in March. From late April it stayed above half.
- **Spend:** open-weight was near 10% through March, then went from 15% to 29% in two weeks in July, when Kimi K3 launched (July 16) and took 8% of all platform spend within two weeks. Closed models still take **nearly three-quarters of spend**, and closed-weight spend still grew nearly 6× from January to mid-November.
- **Within open weights:** DeepSeek leads volume (46% of open-weight tokens) and spend (31%). Z.ai nearly matches DeepSeek's spend on about a third of the tokens. Moonshot AI has 4% of the tokens but 21% of the spend. NVIDIA is third in tokens and under 1% of spend (Nemotron 3 Ultra at under a penny per million, compare [[NemoClaw]]).
- **Geography:** 7 of the top 10 open-weight labs are in China, with 83% of open-weight tokens over the year and 87% in the last eight weeks. Where a model was built doesn't decide where it runs: once weights are out, any provider can serve them.
- **Llama faded out:** a third of open-weight tokens in January 2025, under 0.1% by November 2026. Meta's next model, Muse Spark (April), is closed.
- **DeepSeek's Flash run:** 30% of open-weight tokens in January, 17% in March, then V4 Flash (late April) and its successors took it to 65% by November. In the week of November 9, V4.1 Flash 1017 alone handled nearly half of all open-weight tokens. The winter spikes of MiMo, Kimi and MiniMax didn't last.
- **Across 37 task categories** (October 1–November 30), DeepSeek V4.1 Flash 1017 led tokens in 29 and Claude Opus 5.5 led spend in 18. In software implementation, the largest task by spend, Flash 1017 took 33% of tokens, and Opus 5.5 took 3.5% of tokens but 27% of spend. The exceptions: in security assessment, open-weight led on both tokens and spend; media went to specialists (Nano Banana 2 for images, compare [[Awesome Nano Banana Pro Prompts]]; Seedance 2.5 for video, compare [[GPT Image 2 + Seedance Workflow]]); in interactive roleplay, Claude Sonnet 4.5 still led spend (17%) more than a year after launch, which OpenRouter reads as affinity for a model's style beating raw intelligence.

## 🧩 The model race
- **Closed frontier (Anthropic, OpenAI, Google, xAI), share of their combined spend:** Anthropic had 68% in June. GPT-6 Astra (September 3) took 15% in its first month, which brought it to Anthropic 40%, OpenAI 39%. Claude Opus 5.5 followed three weeks later at **\$4 input / \$20 output per million**, under half of Astra's \$10 / \$50. In October it took 23% on its own, and Anthropic was back at 52%. OpenAI ended the period at 27% (12% a year earlier). Google jumped from 19% (week of November 9) to 34% two weeks later on the back of Gemini 4 Neon (12% alone). Anthropic stayed between 42% and 54% every week since October. OpenRouter's line: you're only as good as your last great model.
- **Coding tokens changed hands constantly.** Fourteen models led coding tokens for at least one week. Grok Code Fast 1 held the first nine weeks, Xiaomi's MiMo-V2.5 had the longest run (11 weeks from late May, peak 44%), and Tencent's Hy4 Flash had 42% in the week of November 16. By lab, DeepSeek went from 3% to 36% of coding tokens and has led since late September.
- **Coding spend stayed with Claude, but less so.** Claude led coding spend in 44 of 52 weeks. Opus 4.5 held 74% in mid-January. By the week of November 23 the leader, Gemini 4 Neon, held 17%. Anthropic had 76% of coding spend in January and 63% in early July, OpenAI passed it in late September (28% vs 25%), and Anthropic was back to 39% by November 9. Moonshot AI (13%), Z.ai (12%) and DeepSeek (9%) together took 34% of coding spend, up from 4% a year earlier.
- **Benchmarks vs traffic.** Of the ten highest-scoring models on the Artificial Analysis Intelligence Index, only Opus 5.5 and Sonnet 5.5 took more than 1% of tokens in November (six of the ten launched that month). The index leader is Claude Fable 5.2. DeepSeek V4.1 Flash 1017 ranks 19th with about half Fable's score, yet it and the original V4.1 Flash handled over a third of all tokens. Price explains much of it: \$0.02 vs \$0.59 per million (blended) for Opus 5.5, about 30× apart. Opus 5.5 still led all models in spend (14%).
- **Model half-lives are short.** GPT-5.6 Luna peaked at 18% of all tokens (week of September 7) and lost more than half of that within two weeks. V4.1 Flash hit 28% (October 5) and fell to about 10% two weeks later, when its own successor V4.1 Flash 1017 took about 20%. Models under three months old got 82% of tokens in October (52% a year earlier), and models under one month 43%. Models over six months old fell from 19% to 6%.
- **Open weights outlive deprecation.** DeepSeek retired V4 Flash from its own API, but third-party providers kept serving it, and V4 Flash 0731 still had about 2% of all tokens in mid-November. A closed model is gone once its lab turns it off.
- **Retention.** Among accounts that first used a lab between December 2025 and April 2026, no lab kept more than 41% of its month-1 active accounts by month 6: DeepSeek 41%, Google 38%, Anthropic 37%, Xiaomi 16%. The time frame changes the ranking: Z.ai was level with Anthropic and Google at month 2 (65%) but at 20% by month 6, while DeepSeek dipped early (53%) and then held.
- **The "glass slipper" effect.** In all 11 major 2026 models with enough data, launch-week users were more likely than later users to still be active after four weeks (GPT-5.6 Luna 34% vs 11%, Kimi K3 21% vs 10%). Early users switch mostly when a successor arrives in the same family.
- **Loyalty is the wrong frame.** Accounts spending \$10,000+ a month used **44 models on average in October**, up from 23 in June.

## 🧩 The inference marketplace
- **Providers serving traffic grew from 65 to 108.** The average open-weight model went from 3.3 to 4.4 providers, but weighted by tokens from 9 to 38: providers crowd onto the few blockbuster models where agentic volume is. OpenRouter flags the downside: a new model may fail just because it can't get compute.
- **Same weights, different prices.** 50 providers served DeepSeek V4.1 Flash 1017 in November. Effective prices ran from \$0.0064 to \$0.107 per million (about 17×), with a token-weighted average of \$0.019. Speed, uptime, cache hit rates and spare capacity decide routing, not the sticker price alone.
- **Volume draws providers, not low price.** GLM 5.3 had the most providers (43) at \$0.22. Kimi K3 had 24 at \$0.59. Some tiny specialists under a fifth of a cent ran on one or two providers. A new model needs a competitive price to be tried at all; after it wins traffic, providers follow the volume.
- **The provider leaderboard churns.** Six of the seven largest open-weight providers held first place for at least one month. MiniMax led four months in the first half and was sixth by November. Novita led three months and was seventh by October. Relace jumped to first in September and was fifth a month later. DeepInfra opened and closed the period on top. Each flagship launch resets the order around whoever brings up fast, well-cached capacity first.
- **OpenRouter's router now prices the whole answer.** Until October it ranked providers mainly by input price, so cheap endpoints won even when slow, unreliable or expensive once cache and output were counted. The new router scores each endpoint's real-time "Routing Cost": effective price including cache hits, speed (time to first token, throughput), reliability, rate limits and output quality such as well-formed tool calls. Endpoints within 1.3× of the best expected total cost (the "green zone") get most requests, so a faster, more reliable provider can charge more and still win. Details in [[OpenRouter]].

## 🧩 How organizations use and limit AI
- **Multi-model is the norm.** The average paid account went from 3.2 to 4.6 models (January → November). The median startup ran 4 models from 3 labs in October, the median enterprise 3 from 2. The top tenth of startups used 19 models from 8 labs a month (15 and 7 in January), and the top tenth of enterprises went from 14 to 18 models.
- **Hub-and-spoke.** About 60% of organizations keep most usage on one "daily driver" model and fan out to others for specific workloads.
- **More tokens, same bill.** Of 2,734 enterprise accounts that spent at least \$100 in June and were still paying in November, 57% sent more tokens per day in November, and 31% of those spent the same or less doing it. Among startups, 52% grew their tokens and a third of those spent the same or less.
- **Guardrails.** Spend limits appear in nearly half of all guardrails: large organizations 49%, startups 46%, developers 45%. Large organizations then lean on zero data retention (ZDR, 37% of their guardrails), model allow/block lists (27%) and provider controls (25%). Hobbyists put provider lists first (38%) and use ZDR in under one in five guardrails. Strict data-region pinning is rare (4% even at large organizations), though demand for in-region routing has spiked recently.
- **Spend limits act as circuit breakers.** 43% of OpenRouter's 247,000 guardrails set a spend limit. In October, 95% of spend-limited keys stayed under 80% of their ceiling and only 2% hit it.
- **ZDR is now table stakes for enterprise work.** Accounts with ZDR on are a small share of accounts but send 16% of tokens and **22% of spend** (9% of spend a year earlier). ZDR routes only to providers that have committed not to log or keep prompts and completions.

## ⚠️ Caveats
- **Vendor data from one aggregator.** These are OpenRouter's numbers about OpenRouter, published by OpenRouter. Its users are developer-heavy and multi-model by design (why else use a router), so shares here are not market shares. Nothing in this note was checked against another source.
- **Two different growth bases.** "25× the tokens, 9× the spend" is all usage, year over year. "Tokens 52×, spend 8.4×, price −84%" is paid usage only (it excludes free models, bring-your-own-key traffic, resellers and internal accounts), from the week of January 5 to the week of November 23.
- **Figures that don't line up:**
  - Providers grew from 78 to 131 in total (Part II) but from 65 to 108 among those serving traffic (Part VI).
  - V4.1 Flash 1017 has 50, 38 and 51 providers in three figures.
  - The share of tokens on models under three months old is 82% for October in the text and 84% for November in the headline.
  - Opus 5.5's blended price is \$0.59 in one figure (November) and \$0.85 in another (October 5–November 1).
  - The router rollout is "late October" in one sentence and "100% of traffic in mid-October" in the next.
- **List price is not effective price.** The successor comparison (−85% for Haiku and so on) prices both models at January's token mix. Blended effective rates include caching and each model's real input/output mix.
- **A headline that overstates its body.** Fig. VII.2's title says nearly a third of enterprises "saw spending fall"; the body says 31% of the accounts that grew their tokens spent "the same or less".
- **Undefined terms.** My copy has no definitions section, so "paid", "blended effective rate", "stealth models" and "classified tokens" are used as the report uses them. I haven't read the chart data (`state-of-ai-2026.json`).
- **Agentic vs human is a behaviour label.** OpenRouter notes that some "human" traffic may be simple software, which would make the agentic share even larger.
- **It dates fast.** By the report's own numbers, most of the models named here will have moved on within a quarter.

## ☘️ What it means for me
- **Watch the cache hit rate, not the token count.** My Claude Code sessions in [[Agentic Systems]] are exactly the agentic pattern measured here: long, input-heavy and reread at every step. The cost lever is keeping the prefix stable and not switching models mid-session ([[Token Optimization for Claude Code]], [[Jev Engineering for Coding Agents]]). A token count tells me little, which is also what the [[State of Developer Ecosystem 2026 (JetBrains)]] managers found.
- **Hub-and-spoke is the setup to aim for.** Opus 5.5 as the hub fits the [[Fable 5.2 — Nine Rules for Using It (AI LABS)]] advice to start there and where Anthropic's own traffic sits. Spokes are the open question. Classification and tagging average \$0.10 per million tokens across all models. The gap between the extremes is about 30×: DeepSeek V4.1 Flash 1017 at \$0.02 vs Opus 5.5 at \$0.59 (blended, November). For high-volume steps in client automations ([[PLSoft]]), a Flash-class open-weight model behind a router is worth an eval per workload.
- **Client data means ZDR and provider lists, set as configuration.** This is the security-aware routing from the Jev note in product form. With 50 providers serving one model, "which provider sees the prompt" is a real choice, not a detail.
- **Treat the model as a config value.** With most traffic on models under three months old, an app tied to one model id is tied to something that will be replaced within a quarter. A gateway ([[OpenRouter]] hosted, or [[LiteLLM]] / [[OmniRoute]] self-hosted) plus my own evals is the way to rotate models safely.
- **Put a spend limit on every key.** Here they almost never trip in normal use, which is the point: they catch a runaway loop, not normal traffic.
- **Media is priced in another league.** [[Qamera AI]] is image generation, and image tokens average about \$3 per million against \$0.15 for code. Budget it per generated image, not per token.
- **Open weights as insurance.** For a product that needs a model to stay available, an open-weight model can keep running on third-party providers after its lab retires it.

## 📖 Further reading
- [[AI Trends 2026]]: the analysts' 2026 forecasts, including agentic AI and domain-specific models; this report is a year-end measurement against them
- [[AI Bubble — What Happens After the Crash]]: the Jevons paradox scenario this report measures for nine months
- [[Token Optimization for Claude Code]]: per-call tools and model choice; the cache numbers here say where the money goes
- [[Jev Engineering for Coding Agents]]: designing agents around the KV cache; security-aware routing
- [[Fable 5.2 — Nine Rules for Using It (AI LABS)]]: when the top benchmark model is worth its price
- [[State of Developer Ecosystem 2026 (JetBrains)]]: how developers and managers see AI's payoff
- [[OpenRouter]] · [[LiteLLM]] · [[OmniRoute]]: hosted and self-hosted model gateways
- [[Perplexity]]: named in the report as a specialist model maker

## 🔗 Resources
- State of AI 2026, OpenRouter, December 2026: the text I ingested is archived at `_raw/processed/2026-12-09_openrouter-state-of-ai-2026.md`
- [Chart data for every figure (JSON)](https://openrouter.ai/state-of-ai-2026.json): not read for this note
- [Reading guide for agents (llms.txt)](https://openrouter.ai/state-of-ai/2026/llms.txt)

---
Template: [[templates/knowledge_note_info]]
