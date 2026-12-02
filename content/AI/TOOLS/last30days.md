---
title: "last30days"
date: 2026-12-02
enableToc: true
openToc: true
tags: ["tool", "ai", "research", "agent-skills", "skills", "claude-code", "social-media", "trends", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-02_mvanhornlast30days-skill AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary.md"]
agent-created: true
summary: "mvanhorn/last30days-skill (MIT) — v4 of the /last30days research skill: searches 20+ sources (Reddit, HN, Polymarket, GitHub free; X, YouTube, TikTok and more with keys or browser cookies) for the last 30 days, ranks by engagement and writes one brief; v4 adds patent and careers-page signals for companies"
repo: "https://github.com/mvanhorn/last30days-skill"
---

# last30days

🗒️ [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) is an agent skill by Matt Van Horn that researches a topic across social platforms, forums, prediction markets and the web for the last 30 days, scores what it finds by how much people engaged with it (upvotes, likes, views, money on Polymarket), and writes one cited brief. The README's line: "Google aggregates editors. /last30days searches people."

I first met it in [[Open-Source AI Projects Roundup (Matthew Berman)]] in June 2026, at v3 and about 40k stars. The clipping of 2026-12-01 describes v4, and its star chart shows about 78k.

## Links

### Description

🧩 **How a run works:**

1. You give a topic: a person, company, product, technology, or "X vs Y".
2. The agent resolves who matters: X handles, GitHub repos, subreddits, hashtags, YouTube channels. "Apple" resolves to the company, its site and its ticker.
3. All sources are searched in parallel with several query variants, and results are scored by engagement, relevance and freshness.
4. It goes past titles: full YouTube transcripts, top Reddit comments with their scores, TikTok captions, Polymarket odds.
5. The same story from several platforms is merged into one cluster.
6. One brief comes out, cited by source. After that the session "knows" the topic, so you can ask follow-ups or have it write prompts or emails from it.

**Sources by what they need:**

| What you need | Sources |
|---|---|
| Nothing | Reddit (with comments), Hacker News, Polymarket, GitHub, StockTwits, a company's US patent filings and careers page |
| Free CLIs installed by first-run setup | arXiv, Techmeme, Yahoo Finance |
| A key or a logged-in browser | X (official API, browser cookies, or xAI / Xquik keys), YouTube (`yt-dlp`), Bluesky (app password), TikTok, Instagram, Threads, Pinterest and LinkedIn (ScrapeCreators key: 10,000 free calls), Perplexity, Brave Search |
| Opt-in | Digg, Juejin, V2EX, Xiaohongshu, dev.to, Telegram channels, Trustpilot, Amazon (Bright Data credits), DripStack, Truth Social, Meta Ads, your local Markdown and PDF files |

**New in v4:**

- **Patent and Jobs Page "Secret Signals"** — a company run reads that month's US patent filings and the company's own careers page, and flags only what is out of character or describes something unannounced.
- **Quote lines** — the best Reddit, X, YouTube, TikTok and Instagram comments sit on their own line under the story they back up, translated when needed.
- **Polymarket and Yahoo Finance lines** — the odds and how much they moved; a listed company's share price over 30 days next to the S&P 500.
- **Reddit as you** — with your OK it searches as your own logged-in Reddit account.

**Other modes:** topic-less discovery ("what's exploding in AI agents?") that ranks 5–10 rising topics with a ready follow-up command; `--emit=json` for agents and scripts; `--store` into SQLite plus `watchlist.py` and `briefing.py` for scheduled runs and digests; a local library of saved briefs with offline search and an optional Atom feed (publishing is opt-in and public).

### Download or use

[[Claude Code]] (the README's recommended path; updates through the marketplace):

```
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

Other agents: `npx skills add mvanhorn/last30days-skill -g` ([[Vercel Skills]]). There are also a `.skill` upload for claude.ai and `.mcpb` bundles for Claude Desktop (macOS and Linux only; Windows is deferred). Needs Python 3.12+. Briefs are saved to `~/Documents/Last30Days/` (`LAST30DAYS_MEMORY_DIR`). `python3 skills/last30days/scripts/last30days.py --preflight` shows the config, the browser-cookie plan and the planned writes without running anything.

## Reasoning for

It fills a gap my other research tools leave: **recency and what people actually say.** [[Deep-Research-skills]] builds comparison matrices from the web, [[Perplexity]] answers with editorial sources, [[Firecrawl]] fetches pages. None of them reads Reddit comments, X threads or YouTube transcripts from last week. The uses in the README match mine: before a client meeting (what the person or company did this month), before building something (what problems people hit), and for checking a tool's reputation before I write a note about it.

Caveats before I run it:

- **"Runs on your machine" has an exception.** The README says research stays local except for the search APIs. But in the default `auto` mode, reranking picks a reasoning provider from whatever key is in your shell (`OPENAI_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`, `GEMINI_API_KEY`…), including a key you set for another tool, and sends your topic and the shortlisted snippets there. Set the provider explicitly or keep reranking local for anything sensitive, such as client names.
- **It can use your logged-in sessions.** X through browser cookies, Reddit as your account. Fine for my own accounts, but worth knowing before a run on a work machine.
- **A Stop hook in the Claude Code plugin** saves each finished brief to the memory folder after a turn (`LAST30DAYS_AUTO_CAPTURE=off` turns it off).
- Engagement is not truth. A 1,500-upvote thread is a strong signal of what people believe, not of what is correct.

## Alternatives considered

- [[Deep-Research-skills]] — schema-first, matrix-shaped research over the web; the vault's own `/research*` suite
- [[Perplexity]] — cited answers from editorial and web sources; last30days can call it as one source
- [[NotebookLM-py]] — grounded synthesis over sources you choose
- [[Firecrawl]] · [[Bright Data]] — fetch and scrape the pages yourself

## Resources

- 🔗 Repo: https://github.com/mvanhorn/last30days-skill · [CONFIGURATION.md](https://github.com/mvanhorn/last30days-skill/blob/main/CONFIGURATION.md) (keys per source, provider priority)
- 📖 Related: [[Open-Source AI Projects Roundup (Matthew Berman)]] · [[Extending Claude Code — Tools for Its Blind Spots]] · [[Agent Skills]] · [[AI Tools Map]]

---
Template: [[templates/tool]]
