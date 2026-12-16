---
title: "Agent Development Kit (ADK)"
date: 2026-12-11
enableToc: true
openToc: true
tags: ["tool", "ai", "agents", "multi-agent", "orchestration", "framework", "python", "google", "open-source", "apache-2.0"]
type: tool
sources: ["_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf", "https://github.com/google/adk-python"]
agent-created: true
summary: "Google's open-source, code-first framework for building, evaluating and deploying agents in Python, TypeScript, Go, Java and Kotlin: a model that reasons, tools that act and an orchestration layer for planning and observability. Apache-2.0; adk-python v2.16.1 (2026-12-09)."
repo: "https://github.com/google/adk-python"
---
# Agent Development Kit (ADK)

Google's open-source framework for building agents. Google's guide calls it "the core open-source framework" for moving "from linear development to true orchestration". The repository describes it as a code-first toolkit for building, evaluating and deploying agents.

> This note comes from Google's July 2026 generative-media guide ([[Generative Media Startup Technical Guide (Google Cloud)]]) and from the `google/adk-python` repository's metadata and README, read on 2026-12-11. No note in this vault records using ADK.

## Links
### Description
- **Three parts per agent** (from the guide):
  - a multimodal model that reasons over the reference content and the outputs
  - tools that take programmatic action
  - an orchestration layer for planning and observability
- **Languages:** Python, TypeScript, Go, Java and Kotlin, each in its own repository (`adk-python`, `adk-js`, `adk-go`, `adk-java`, `adk-kotlin`). There are also sample recipes (`adk-recipes`) and a web UI (`adk-web`).
- **Models as tools.** In the guide's media setup, a Gemini model is the main agent and the media models are its tools, which it calls and chains: Veo and Gemini Omni Flash (video), Nano Banana (image), Lyria (music) and Gemini TTS (speech). The guide's example is a Director Agent that turns a script into a shot list, gets each storyboard frame approved and renders the shots with Veo.
- **Agent Starter Pack:** templates for going from prototype to production, with CI/CD, observability and infrastructure-as-code set up.
- **Where it sits at Google:** ADK is part of Gemini Enterprise Agent Platform (formerly Vertex AI), next to its 200+ models and MLOps tools ([[Google Cloud]]).
- **Repository status (read on 2026-12-11):** Apache-2.0, about 22.6k stars, not archived. Latest release v2.16.1 on 2026-12-09, after v2.16.0 (12-03) and v2.15.1 (11-25), so releases come about weekly.
- **Case study:** GamerXSociety used ADK to run parallel agents in its real-time gaming coach, GamerVision.

### Download or use
```bash
pip install google-adk                  # Python
pip install "google-adk[extensions]"    # with optional extensions
```
- Docs: [google.github.io/adk-docs](https://google.github.io/adk-docs/)
- Starter templates: [Agent Starter Pack](https://googlecloudplatform.github.io/agent-starter-pack/)

## Reasoning for
- **Where it fits:** a pipeline built on Google's models, where Gemini plans and judges and the media models are tools, as in the guide's storyboarding and soundtracking blueprints.
- **Same idea as my own agent systems, different vendor.** A planning model that calls specialist tools is the pattern my agent systems use with Claude Code skills and sub-agents ([[Agentic Systems]]). ADK packages it as a library with an evaluation side and deployment templates.
- **Open questions** the guide doesn't answer: how well it runs non-Google models, and what the evaluation tools in the repo actually do. Neither part of the repo was read for this note.

## Alternatives considered
- [[LangGraph]]: lower-level library for long-running, stateful agents as explicit graphs with checkpoints and human-approval interrupts
- [[CrewAI]]: Python framework for role-based agent teams (Crews) and event-driven pipelines (Flows)
- [[Open Hive]]: a queen agent pilots one unit of work, then fans workers out over a shared tracker
- [[Claude Code]] with skills and sub-agents: what I use today, an agent harness rather than a library

## Resources
- [google/adk-python](https://github.com/google/adk-python) · [ADK docs](https://google.github.io/adk-docs/) · [Agent Starter Pack](https://googlecloudplatform.github.io/agent-starter-pack/)
- [[Generative Media Startup Technical Guide (Google Cloud)]]: ADK as the orchestrator of Google's media models
- [[Google Antigravity]]: Google's agent-first development platform; the guide uses both in the GamerXSociety case

---
Template: [[templates/tool]]
