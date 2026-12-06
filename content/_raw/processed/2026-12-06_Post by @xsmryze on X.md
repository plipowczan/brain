---
title: "Post by @xsmryze on X"
source: "https://x.com/xsmryze/status/2128262159272669332"
author:
  - "[[@xsmryze]]"
published: 2026-12-02
created: 2026-12-03
description: "THIS IS ACTUAL F*CKING GOLD Anthropic just shared one of the best tricks for Claude Code. The idea: run Sonnet, Haiku and Opus 5.5 togethe"
tags:
  - "clippings"
---
THIS IS ACTUAL F\*CKING GOLD

Anthropic just shared one of the best tricks for Claude Code.

The idea: run Sonnet, Haiku and Opus 5.5 together, each one doing only the job it's best at.

Opus-level judgment on every big call, without paying Opus rates for every routine turn.

You just launch Claude Code like this:

claude --model sonnet --advisor opus

here's the split:

→ Sonnet 5.5 runs the session and writes the code

→ Haiku 5.5 explores files and docs in parallel

→ Opus 5.5 stays on call as advisor for the big calls

→ you stop spending Opus on work that doesn't need it

Opus only steps in at three moments:

→ before a plan locks

→ when the same error shows up twice

→ before calling it done

Sonnet builds. Haiku explores. Opus reviews.

JEV engineering is the same move one layer down: the forks that need no thinker (which file, which tool, retry or stop) go to JEV in milliseconds, and the big models only see the ones that split

the full tree

\> Sonnet 5.5 runs the main session and edits code

\> search maps the repo on Haiku 5.5

\> grep finds call sites on Haiku 5.5

\> docs pulls the API reference on Haiku 5.5

\> Opus 5.5 on call as advisor, reads the whole transcript when consulted

\> JEV routes micro-forks in milliseconds

paste the tree and this prompt into Claude Code ↓

"Rebuild my Claude Code setup around this tree:

1\. Run the main session on Sonnet 5.5 with Opus 5.5 as advisor.

2\. Create three read-only Haiku 5.5 subagents: search (maps the repo), grep (finds call sites), docs (pulls the API reference).

3\. Add one rule to CLAUDE.md: consult the advisor before locking a plan, after the same error twice, and before calling a task done.

4\. Route fast deterministic forks (tool choice, path selection, retries) through JEV.

Show me every change as a diff first. No edits until I say go."

↳ code.claude.com/docs/en/advisor

save it, you'll use this every single day.
https://x.com/xsmryze/status/2128262159272669332/video/1

> **NO1ennn @N01ennn** · 2026-11-11
> 
> this is pure f\*cking treasure...
> 
> Anthropic just released the most dangerous model they've ever shipped
> 
> everything you need is inside: what it built, the real costs, when it's a waste, and 5 prompts that build anything
> 
> read before you burn your limits:
> 
> ![[8910df7a0ff6406fc9cc3acf81f7f921_MD5.jpg]]

---

## Comments

> **Kristian @0xKDL** · [2026-12-03](https://x.com/0xKDL/status/2128468743017611278)
> 
> Yes but how do you cache if you split everything continuously between different LLMs?
> 
> Also, isn't it a waste of tokens to send a subagent for all greps instead of doing it from main chat?
> 
> I use subagent a lot to save context window but I don't get how you make this work

> **vexor4i @vexor4i** · [2026-12-02](https://x.com/vexor4i/status/2128267555756216594)
> 
> That advisor pattern looks clean. Does the Haiku subagent setup add much latency when you run it locally?

> **Ankit @ankitdangi22** · [2026-12-03](https://x.com/ankitdangi22/status/2128358154006397363)
> 
> finally a team where nobody asks for a raise

> **shmidt @shmidtqq** · [2026-12-02](https://x.com/shmidtqq/status/2128267068197761095)
> 
> the most dangerous thing in that graphic is the 5 to 8 days shipped stamp

> **James Malsawm @JamesMalsawm** · [2026-12-03](https://x.com/JamesMalsawm/status/2128393144115040508)
> 
> this is a dangerious workflow to have