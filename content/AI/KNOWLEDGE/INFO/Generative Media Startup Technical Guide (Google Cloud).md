---
title: "Generative Media Startup Technical Guide (Google Cloud)"
date: 2026-12-11
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "generative-media", "image-generation", "video", "music", "tts", "agents", "orchestration", "evaluation", "llm-as-judge", "cost-optimization", "provenance", "google"]
type: knowledge-note
sources: ["_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf"]
agent-created: true
summary: "Google for Startups' July 2026 guide to building generative-media apps on Google Cloud: Gemini orchestrates Nano Banana, Veo/Omni, Lyria and TTS as ADK tools, a judge-plus-rubric loop retries up to three times before a human, a preview/render split protects margins, and each asset keeps its recipe."
---

# Generative Media Startup Technical Guide (Google Cloud)

## 🗒️ Description

"Startup technical guide: Generative media" is a 35-page PDF from Google Cloud and Google for Startups (the file was created on 2026-07-03). It is written for founders building creative and multimodal apps. Its thesis: the advantage no longer comes from having the best standalone image or video generator, but from "efficient, context-aware agentic workflows" that keep media consistent at scale. In the guide's version, a Gemini model plans and judges, Google's media models (Nano Banana, Veo, Omni, Lyria, Gemini TTS) are its tools, and Google Cloud holds the state, the storage, the governance and the legal cover.

It is vendor material. Every model, product and case study in it is Google's, the superlatives ("unique", "lead the benchmarks", "breakthrough") are Google's, and none of the case-study figures were checked for this note. What carries over is the architecture, which works with other vendors' models too. Caveats are at the end.

The one-line takeaway: treat a media model as a tool behind a planner and a judge, approve cheap previews before paying for the render, and store the recipe, not just the file.

## 🔗 Links

- [[Google Gemini]]: the model family the guide is built around; the model facts from this guide are added there, dated
- [[Google Cloud]]: the infrastructure, governance and indemnity side
- [[Agent Development Kit (ADK)]]: Google's open-source agent framework, the orchestration layer in the guide
- [[Google Antigravity]]: Google's agent-first development platform, the guide's "intent as the compiler"
- [[GPT Image 2 + Seedance Workflow]]: the same order (approve the storyboard, then pay for motion) with other vendors' models; the guide's storyboarding blueprint is added there
- [[Qamera AI]]: where these patterns could apply to my own product (the agent's mapping, made while ingesting; the guide never mentions Qamera)
- [[AI UX Design Tools]] · [[DESIGN MD Spec]]: Google Stitch, the guide's design canvas, and the DESIGN.md format it uses
- [[AI Tools Map]]: where ADK and Antigravity sit among my other tools
- Related, not changed by this note:
  - [[Higgsfield]]: resells Veo and Nano Banana Pro behind one credit account
  - [[HyperFrames]]: HeyGen's open renderer (HeyGen is one of the guide's case studies)
  - [[Claude Motion Graphics in Three Levels (Samin Yasar)]]: keyframe stills on Nano Banana Pro behind a storyboard gate
  - [[Loop Engineering]]: bounded loops with a human checkpoint, the same rule as the guide's retry budget
  - [[Context Engineering]]: GEMINI.md and AGENTS.md as context files
  - [[Elephant-Goldfish Model (EGM)]]: a Google plugin that runs in Antigravity
  - [[Hackathon Hacknation]]: my own Antigravity run
  - [[TTS Engines Comparison (Polish)]]: Gemini TTS measured for Polish
  - [[Apple-style Animations with AI]]: Google Flow as the transition step
  - [[Writing Social Media Posts with AI — What Actually Drives Virality]]: what C2PA and SynthID mean for AI labels on social platforms

## 🧩 The model portfolio, as of July 2026

| Modality | Model | What the guide says |
|---|---|---|
| Image | **Gemini Image** (also known as Nano Banana) | Built on Gemini and uses its reasoning. Renders accurate, multilingual text inside the image, keeps characters and objects consistent across scenes and can ground images in Google Search. Takes **up to 14 reference images** and combines or edits them while keeping their characteristics. Case study: toongether (webcomics), consistent characters and style across panels through multi-turn generation. |
| Video | **Gemini Omni** | Built to accept any input modality and create any output, starting with video. Takes text, images, audio and video and makes video. Strongest at **conversational video editing**, where each instruction builds on the last while context, characters and physics stay put. More output modalities "in time". |
| Video | **Veo** | A dedicated video model: **4, 6 or 8-second clips up to 4K**, at several speed and cost tiers. Generates **synchronized audio** (dialogue, effects, ambience) with the picture, takes reference images for character, object and style consistency, and accepts an exact **first and last frame**. Case study: Synthesia, video backgrounds for its avatars. |
| Music | **Lyria** | Structure set in natural language with timestamps (intro, verse, chorus, bridge). Vocals in eight languages. **30-second clips or full songs up to about 3 minutes.** Case study: Toonsutra, background music for serialized comics. |
| Speech | **Gemini Audio** | Gemini TTS: one or several speakers, style, accent and pace set by prompt; speech translation across 70+ languages that keeps the speaker's intonation. Gemini Live: low-latency voice and vision agents over continuous audio, video and text, with noise filtering, function calls and a Live Avatar feature. Audio understanding: transcripts with speaker separation. Case study: Doist's "Ramble", rambling voice input turned into tasks over the Flash Live API. |
| Reasoning | **Gemini** | The orchestrator and the QA engine: plans, drives the media models in parallel loops and checks their output. Google says it leads the benchmarks for image, video and audio understanding. Case study: Wotter (employee feedback). |
| World model | **Genie** | Explorable photorealistic worlds from text and image prompts, 20–24 fps at 720p, grounded in Google Maps Street View data. Only through Google's own app (Project Genie); the guide names no API. |

The ADK diagram on page 20 lists the media tools as **Veo and Gemini Omni Flash** (video), **Nano Banana** (image), **Lyria** (music) and **Gemini TTS** (speech).

> [!info] What changed after the guide
> My [[Google Gemini]] note (status check 2026-11-13) says Imagen 4 shut down on 2026-08-17, Nano Banana 2.1 is the newest image model and "video now comes from Gemini Omni Flash". Whether Veo is still offered as a separate model is open: the contradiction callout in that note holds both claims.

## 🧩 Tooling, from prototype to production

**Prototyping:**

- **Google AI Studio:** a web and mobile playground for the Gemini API. You test prompts, safety settings and parameters with multimodal input at no upfront cost. "Get Code" exports a working configuration as Python, Node.js or Go on the `google-genai` SDK. Its Build tab ([ai.dev/apps](https://ai.dev/apps)) is an agentic coding environment "powered by Antigravity" for building, sharing, remixing and deploying AI apps.
- **Google Flow:** an AI studio for video and images. Flow Agent brainstorms, edits, batch-processes and organizes assets. Flow Tools lets you build small tools of your own in plain language, such as a shader or a video resizer, without code.
- **Google Stitch:** a UI/UX design canvas that turns plain language into interactive, high-fidelity prototypes ("vibe design": you describe the business goal). It has an infinite canvas, real-time voice critique, an agent manager for exploring several ideas in parallel, DESIGN.md for extracting a design system ([[DESIGN MD Spec]]) and a Stitch MCP server for developer workflows.

**Production:**

- **[[Google Antigravity]]:** the agent-first development platform (desktop mission control, IDE, CLI, SDK).
- **Gemini Enterprise Agent Platform** (formerly Vertex AI): Google Cloud's platform to build, scale and govern agents on company data. It offers 200+ models, Gemini and third-party and open ones, plus MLOps tools and [[Agent Development Kit (ADK)|ADK]]. Case study: GamerXSociety built its real-time gaming coach GamerVision with Antigravity, using ADK to run agents in parallel.

## 🧩 Prompting for precision and consistency

- **Prompts are compiled, not typed.** For business clients a pipeline builds each prompt from company systems: the brand style guide, reference assets from the DAM, targeting data from the CDP, structured inventory from BigQuery.
- **Let Gemini write the media prompt.** Ask Gemini to write the prompt for Omni, Veo or Nano Banana, describing lighting, camera movement and action in order. Google says adherence to complex instructions goes up.
- **Consistency comes from references, not words.** Inject reference images and apply style transfer in the pipeline. A logo has to be passed as a reference image to appear as it is.
- **Templates from the technique library:**
  - images: `[Subject] + [Context] + [Style]`
  - Veo: `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`

## 🧩 Language-first workflows: four concepts

1. **Intent as the compiler.** In Antigravity a plain-text instruction (the guide's example: analyze a script for visual cues, anchor the characters with Nano Banana Pro, animate the scene with Veo) becomes an execution graph, with persona-based specialist agents doing the parts.
2. **Artifacts instead of logs.** People check task lists, implementation plans or visual walkthroughs, and approve or adjust them before heavy rendering starts.
3. **Feedback by talking.** With the Gemini Live API a creator narrates a change ("make the lighting more moody") and the system turns it into a media update, instead of a form.
4. **Markdown knowledge items.** GEMINI.md, AGENTS.md or SKILL.md files in the project hold the brand guide, the tone of voice and the creative constraints, so the agent is "a media-aware colleague rather than a blank slate". It is the same idea as CLAUDE.md and AGENTS.md in this repo ([[Context Engineering]]).

## 🧩 Choosing an architecture

The guide (page 19) gives three tiers, from fastest to build to most capable:

| Pattern | How it works |
|---|---|
| **Prompt-to-asset** (wrapper) | A thin app around model APIs that turns user input into media files with little backend. Fastest to market. |
| **Custom human-in-the-loop** | A decoupled architecture that keeps compute costs down: low-resolution previews come from a separate path (for example Cloud Functions making async model calls and returning drafts), and the expensive high-definition render waits until the client approves it. |
| **Autonomous agentic** (ADK) | A Director Agent analyzes the inputs, builds a multi-shot storyboard, critiques its own output against a style guide and corrects errors before rendering. Case study: HeyGen's AI Video Agent, script to pacing and cuts, "from days to minutes" (HeyGen's figure as Google reports it). |

**ADK as the orchestrator.** An ADK agent has three parts: a multimodal model that reasons over the references and outputs, tools that act, and an orchestration layer for planning and observability. Gemini is the main agent, and the media models are its tools, which it calls and chains. Details in [[Agent Development Kit (ADK)]].

**Two rules for agentic systems:**

- **Pass references, not media.** Nodes pass immutable Cloud Storage URIs (`gs://bucket/asset.mp4`) as light JSON, and models read from the bucket themselves. No raw buffers or image arrays cross service boundaries, which cuts transfer overhead and cost.
- **Keep session state on the server.** Prompt history, asset seeds and configuration live in a low-latency cache (Cloud Memorystore for Redis), and the app sends clean, stateless histories back to the Gemini API. This is what keeps long editing loops from losing context.

## 🧩 Quality assurance with an automated evaluation loop

Google calls validation the main bottleneck. Ten assets a week can be checked by hand; 10,000 localized variants a day cannot. The goal is a closed loop in which people step in only for ambiguity, arbitration or adjustment. Two pipelines work together:

- **Gemini as a judge.** A reasoning model looks at the original prompt, the brand guidelines (injected from GEMINI.md) and the generated asset, and checks tone, style and physical constraints semantically instead of with brittle code heuristics.
- **A Gecko-based autorater.** Google's Gen AI evaluation service uses techniques from Gecko, Google DeepMind's rubric-based autorater for text-to-image and text-to-video alignment:
  1. **Semantic deconstruction:** a Gemini model splits the prompt into entities, their attributes and their spatial relations.
  2. **Rubric generation:** it writes strict yes/no questions for each element ("Is the background clear of text?", "Is the car driving on cobblestone?").
  3. **Visual probing:** the autorater checks the media against each question and combines the answers into a granular score instead of a pass/fail.

**How the loop runs** (diagram on page 24: generation model → asset → Gecko autorater → fail/score critique → rewritten prompt → Optimizer Agent → back to generation):

- A failed check is not shown to the user. The critique goes to an **Optimizer Agent**, which rewrites the prompt and starts a new generation, silently, until the asset passes the rubric.
- **Video:** the loop samples keyframes and checks them again, so a character or object doesn't change by the end of the clip ("brand drift").
- **Add hard metrics:** a no-reference score such as NIQE (Natural Image Quality Evaluator) for naturalness, next to Gemini's rubric decisions.
- **Bound the loop:** a strict budget, such as **three retries**. If the asset still fails, stop, log the fault and send the asset to a **human QA queue** to review and override.
- **Build trust gradually:** set the initial threshold low, include frequent human reviews as the volume grows, and adjust the criteria over time.

## 🧩 Economics

- **Cost Per Interaction (CPI).** Measure agentic workflows by cost per interaction, not only by acquisition metrics. When a pipeline produces thousands of localized variants, content moves from an upfront capital cost to an elastic, variable one, and multivariate tests at scale become possible.
- **Explicit context caching.** When every shot reuses a large GEMINI.md brand book, a hundred-page script or a library of reference images, cache them once ([explicit caching](https://ai.google.dev/gemini-api/docs/caching#explicit-caching)). Later calls pay full price only for the new instructions, and cached tokens are billed at a **90% discount**, plus storage fees.
- **A Preview/Render split.** Keep the feedback loop apart from the final render:

  | Phase | Model tier | Output | Compute cost |
  |---|---|---|---|
  | Iterative drafting loop | Lean, fast models (Gemini Flash, low-resolution drafts) | Low-resolution, low-latency thumbnails | Low latency, small token profile |
  | Production export | High-fidelity media models (Veo, Nano Banana Pro) | Native 4K master assets | High, behind an authorization gateway |

  The expensive render starts only when the user, or a Gemini judge, approves the sequence.
- **Lock state before the final render.** With drafting and export decoupled, a change made during export can leave them out of sync. The guide's fix: atomic state transactions, using distributed locks in Cloud Memorystore (Redis) and an event queue on Cloud Tasks, and a check of the asset's configuration before any production render call.

## 🧩 Trust and governance

- **Watermarks and provenance.** Google's media models embed a [SynthID](https://deepmind.google/models/synthid/) watermark, and Google supports the C2PA standard for cryptographic metadata. Apps should keep that metadata intact and show the content credentials in the UI.
- **Indemnity.** Google Cloud's generative-AI indemnity covers both the training data and the output users generate, provided they follow responsible-AI practices and don't infringe on purpose.
- **Version the recipe, not just the render.** A "media-aware" store keeps the final MP4 next to the prompt template, the exact model version, the reference-image hashes and the GEMINI.md files. Then a brand look or a character's likeness can be recalled and regenerated months later without drifting.
- **Safety filters.** Several layers block sexually explicit, dangerous, violent, hateful and toxic content.

## 🧩 Technique library: three blueprints

1. **Brand arcade** (Gemini + Nano Banana Pro). Hundreds of localized marketing images with the same mascot or human talent in different outfits and places, with no retraining or fine-tuning.
   1. Brand style constraints go into a GEMINI.md that is loaded into Gemini's context (and cached).
   2. The app loads 3–5 reference images of the character.
   3. For each location it builds a prompt from the `[Subject] + [Context] + [Style]` template. The guide's example puts the referenced character in a yellow raincoat on a wet London cobblestone street, 35 mm lens, cinematic light.
   4. The `google-genai` SDK sends the prompt and the reference images together, and the model fuses the character's identity with the new scene and clothes.
2. **Autonomous storyboarding** (ADK + Gemini as Director Agent + Veo). A script in, a timed video with synchronized dialogue and effects out.
   1. The Director Agent breaks the script into a structured array of shots.
   2. For each shot it compiles a Veo prompt from the five-part template, and maps the dialogue and sound-effect cues to timestamps.
   3. **Preview:** an image model (Nano Banana) makes one storyboard frame per shot for the user to approve. **Render:** after approval, Veo gets the approved frame as the first frame, the prompt and the audio cues.
   4. Veo renders the clips with native audio, and the app joins them in the order of the shot array.
3. **Reactive soundtracking** (Gemini vision + Lyria).
   1. A rendered Veo clip goes back to Gemini, which describes its pacing, palette and emotional tone.
   2. Gemini turns that into a structured music prompt (the guide's example: 120 BPM, tense cinematic synth, building to a crescendo, cyberpunk).
   3. Lyria makes a 30-second or 3-minute track to match.
   4. The track, carrying a SynthID watermark, is muxed with the video and stored.

The guide closes with ideas founders are working on: one character across endless virtual spaces (Antigravity + Nano Banana), music steered live by heart rate or motion over WebSockets (Lyria through the Python SDK), and mass 4K ad batches grounded in live web search (Gemini CLI + Google Search).

## 🎨 What carries over beyond Google

- **The design is vendor-neutral.** Planner, judge and media tools could be Claude, Gemini or another vendor's models; the patterns don't depend on Google. The same order (approve the stills, then pay for motion) already appears in three of my notes ([[GPT Image 2 + Seedance Workflow]], Leon Lin's and Samin Yasar's methods).
- **The judge loop is the most transferable piece.** Rubric questions per prompt give a score a person can read and argue with, which a single quality number doesn't. The retry budget and the human queue are what keep it from looping forever.
- **For [[Qamera AI]]** four patterns fit: the judge loop with a retry budget, the preview/render split against credits, recipe versioning and provenance next to the IPTC tag. They are in that note, marked as the agent's mapping.

## ⚠️ Caveats

- **Vendor guide.** It covers only Google's models and products, compares nothing with other vendors and gives no prices apart from the caching discount.
- **Case studies are Google's.** Each is a link to a Google customer story; figures such as HeyGen's "days to minutes" are the companies' own, as Google reports them.
- **Dated July 2026.** Models have moved since (see the box above).
- **"Deterministic" evaluation.** The guide calls the Gecko breakdown deterministic, but its steps run on a Gemini model. It is better read as structured and explainable than as deterministic.
- **Not ingested:** the podcast version of the guide (made with NotebookLM) and the "Future of AI: Perspectives on generative media for startups" report it builds on.

## 📖 Further reading/watching

- [Google DeepMind models](https://deepmind.google/models/) · prompt guides: [Gemini Image](https://deepmind.google/models/gemini-image/prompt-guide/), [Gemini Omni](https://deepmind.google/models/gemini-omni/prompt-guide/), [Veo](https://deepmind.google/models/veo/prompt-guide/), [Lyria](https://deepmind.google/models/lyria/prompt-guide/?tab=2-instruments), [Genie](https://deepmind.google/models/genie/prompt-guide/)
- [Gemini API explicit context caching](https://ai.google.dev/gemini-api/docs/caching#explicit-caching)
- [SynthID](https://deepmind.google/models/synthid/) · [Content credentials on Gemini Enterprise Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/content-credentials) · [Configure safety filters](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/configure-safety-filters) · [Generative AI indemnification](https://cloud.google.com/blog/products/ai-machine-learning/protecting-customers-with-generative-ai-indemnification)
- [Agent Starter Pack](https://googlecloudplatform.github.io/agent-starter-pack/) · [Gemini Enterprise Agent Platform docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform)
- Tools: [Google AI Studio](https://aistudio.google.com/) · [Flow](https://labs.google/fx/tools/flow) · [Stitch](https://stitch.withgoogle.com/) · [Antigravity](https://antigravity.google/) · [Project Genie](https://labs.google/projectgenie)
- Case studies: [toongether](https://aistudio.google.com/case-studies/toongether) · [Synthesia](https://aistudio.google.com/case-studies/synthesia) · [Toonsutra](https://aistudio.google.com/case-studies/toonsutra-2) · [Doist](https://cloud.google.com/blog/topics/startups/the-blueprint-doist-stream-of-consciousness-ai-task-list-creation) · [HeyGen](https://cloud.google.com/customers/heygen) · [GamerXSociety](https://discuss.google.dev/t/building-a-real-time-ai-powered-gaming-coach-with-google-gemini-s-multimodal-capabilities/365014)
- [Future of AI: Perspectives on generative media for startups](https://cloud.google.com/resources/content/future-of-ai-genmedia) · [podcast version of the guide](https://youtu.be/Wjy39wgEzdA)
- Source: `_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf`

---
Template: [[templates/knowledge_note_info]]
