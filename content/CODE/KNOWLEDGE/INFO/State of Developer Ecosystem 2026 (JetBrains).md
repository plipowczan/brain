---
title: "State of Developer Ecosystem 2026 (JetBrains)"
date: 2026-12-07
enableToc: true
openToc: true
tags: ["knowledge", "info", "research", "survey", "trends", "ai", "coding-agents", "career", "python", "typescript", "postgres"]
type: knowledge-note
sources: ["_raw/processed/2026-12-07_State of Developer Ecosystem 2026 Key Findings.md", "https://blog.jetbrains.com/research/2026/11/state-of-developer-ecosystem-2026/", "_raw/processed/2026-12-09_openrouter-state-of-ai-2026.md"]
agent-created: true
summary: "JetBrains' 10th developer survey (28,945 devs, 2026): AI agents in most work, ROI tracked by tokens few find useful, 18% see a good job market, Python passes JavaScript, TypeScript tops the Promise Index."
---

# State of Developer Ecosystem 2026 (JetBrains)

![[ddf62bfc5d8523289102a198567b6f3d_MD5.webp]]

## 🗒️ Description
JetBrains' tenth State of Developer Ecosystem survey. It began in 2017 as a survey of languages and tools; it now covers how developers work, what they use and how the industry changes. This note is built from JetBrains' blog post of key findings (Nadia Lokot, Anastassiya Sichkarenko, 2026-11-10) plus its two charts, not from the full report.

- **Sample:** 28,945 developers from 198 countries and regions, after data cleaning.
- **Fieldwork:** May–July 2026, 535 questions (each respondent saw only the sections relevant to them), nine languages.
- **Weighting:** by region, employment status and programming language use.

My one-line takeaway: AI agents are now part of ordinary developer work, companies still measure the payoff with the wrong number, and the profession feels tough but still worth choosing.

## 🚀 AI is standard practice, not a differentiator
- **More than half of employed developers** use AI agents in **over 60% of their work tasks**.
- Experimentation hasn't slowed: only **23%** don't plan to try any new AI tool in the next year.
- **Experience changes how people use agents.** Senior developers go beyond prompts: they give agents guidelines, specs and ways to verify their work.
- **Seniors are harder to impress:** 60% of developers with 1–2 years of experience say AI-generated solutions are better than their own, against 47% of those with 16+ years.

## 💰 Token counts don't tell the ROI story
What tech managers track vs what they find useful:

| Metric | Organizations that track it | Managers who find it among the most insightful |
|---|--:|--:|
| Token usage | 51% | 30% |
| Net time gain | 28% | 39% |

- Token usage is the most common way to measure AI's impact, and the least trusted of the two.
- **Satisfaction with AI's ROI falls with company size:** more than half of managers at small organizations are satisfied, 34% at large ones.
- **40%** of managers at organizations that don't measure ROI say they're satisfied anyway.
- **Tokens aren't even a good cost proxy** *(added 2026-12-09)*. OpenRouter's traffic data for 2026 ([[State of AI 2026 (OpenRouter)]]) shows paid tokens growing 52× while paid spend grew 8.4×, because price per token fell 84%. Of the enterprise accounts that sent more tokens in November than in June, 31% spent the same or less. A rising token count can mean a flat bill, so it measures neither value nor cost well.

## 👤 Job market and career
- Just **18%** of developers say job-market conditions in their area are favorable. **Japan** is the outlier at 43%.
- Still, **three in four** developers would choose the same career if they could start over — most often architects, team leads, and DevOps and infrastructure engineers.
- **47%** program for fun as a hobby.

## 🧩 A decade of languages
![[2db3db66806182a958aaec504145b0eb_MD5.webp]]

- **Python has overtaken JavaScript** as the most used language for the first time (per JetBrains), at 65%.
- **TypeScript** adoption has more than tripled since 2017.

2026 shares from the chart:

| Language | Share | Language | Share |
|---|--:|---|--:|
| Python | 65% | C# | 19% |
| JavaScript | 59% | Go | 16% |
| HTML / CSS | 52% | PHP | 16% |
| SQL | 47% | C | 15% |
| TypeScript | 43% | Kotlin | 15% |
| Java | 42% | Ruby | 3% |
| C++ | 24% | Objective-C, Scala | 2% each |

Shell, Rust, Swift, Dart and Lua appear on the chart without a 2026 value.

### Language Promise Index
![[934263ab2bc5e186327eee43912e0880_MD5.webp]]

Third year of the index. It combines five-year growth, adoption intent and user loyalty into one score for how well a language is placed for the year ahead.

| # | Language | Score | # | Language | Score |
|--:|---|--:|--:|---|--:|
| 1 | TypeScript | +212 | 6 | Dart | +82 |
| 2 | Rust | +179 | 7 | Kotlin | +80 |
| 3 | Python | +146 | 8 | Lua | +77 |
| 4 | C++ | +100 | 9 | C | +68 |
| 5 | Go | +83 | 10 | Swift | +65 |

- **Rust and Go** lead the highest-paid language skills and are the two languages developers most want to adopt next.

## 🗄️ Databases
- **PostgreSQL** pulled ahead: +9 percentage points to **59%**.
- **MySQL** held at **54%**.

## ⚠️ Caveats
- **Vendor summary, not the report.** This is JetBrains' own blog post of highlights. I haven't read the full report or its methodology page.
- **Self-reported.** "AI agents in over 60% of tasks" is the respondents' own estimate, and "AI solutions are better than mine" is an opinion, not a measure of code quality.
- **The method changed this year.** JetBrains advertised the survey with unbranded creatives to reduce the pull towards its own users, and still cut the share of JetBrains users' responses by 10%. JetBrains itself says some results may differ from previous years because of this. So the year-over-year claims (Python first for the first time, PostgreSQL +9 points, TypeScript tripled) may partly reflect the new sampling, not only a real shift.
- **Unknown sub-samples.** The clipping doesn't say how many tech managers answered the ROI questions or how many developers answered from Japan.
- **Fraud filtering got stricter:** 91 criteria, almost double last year's, which also makes year-on-year comparisons less direct.

## ☘️ What it means for me
- **Measure time, not tokens.** In [[PLSoft]] consulting, the number to bring a client is net time gain, as in the [[El Padre Case Study]] (hours saved per month), not a token bill. The survey says managers who track tokens don't trust them, which is the gap the [[AI 70-20-10 Rule]] predicts: the bill shows the tech layer, the value sits in the process layer.
- **Senior use of agents = specs plus verification.** That's how I already work: [[Specification-Driven Development]] for the spec, [[Harness Engineering]] and review loops for the verification. The survey suggests it's what experience looks like, not a personal quirk — see [[Agentic Coding]] and the quality-bar argument in [[Agentic Engineering]].
- **My stack is on the right side of the index.** I started on C# (19% here) and now work more in JavaScript and TypeScript than in .NET; TypeScript tops the Promise Index. My [[Qamera AI]] stack — [[Next.js]] on [[Supabase]], with [[Prisma]] or [[Drizzle ORM]] in other projects — sits on PostgreSQL, the database that pulled ahead.
- **The job market.** This contradicts my 2022 line that programming is an employee's market — marked in [[My career path]].

## 📖 Further reading
- [[AI Trends 2026]] — the 2026 ROI and job-market picture from analysts; this survey adds measured developer data
- [[AI 70-20-10 Rule]] — why the payoff sits in people and process, not in the tool
- [[Agentic Coding]] — designing agent environments; the senior/junior split fits its "junior on steroids" section
- [[Agentic Engineering]] — Karpathy on preserving the quality bar and verifiability
- [[Specification-Driven Development]] — specs as the agent's main input
- [[Token Optimization for Claude Code]] — cutting token use; this survey is a reminder that tokens are a cost, not a value metric
- [[My career path]] — my own view of the profession, from 2022
- [[State of AI 2026 (OpenRouter)]] — the same year from API traffic instead of a survey: agents, open-weight models, falling prices

## 🔗 Resources
- [State of Developer Ecosystem 2026: Key Findings](https://blog.jetbrains.com/research/2026/11/state-of-developer-ecosystem-2026/) — JetBrains Research blog, 2026-11-10
- [Developer Ecosystem Data Playground](https://www.jetbrains.com/lp/devecosystem-data-playground/) — explore the numbers; the anonymized raw data is free to download from the report page

---
Template: [[templates/knowledge_note_info]]
