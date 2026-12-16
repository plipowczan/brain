---
title: "GPT Image 2 + Seedance Workflow"
date: 2026-05-09
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "video", "image-generation", "workflow", "ads"]
type: knowledge-note
sources: ["_raw/processed/2026-05-09_Post LinkedIn GPT Image 2 Seedance.md", "_raw/processed/2026-11-22_How I prompt AI to build good looking demos.md", "_raw/processed/2026-11-26_Claude Motion Graphics - Guide.pdf", "_raw/processed/2026-11-26_Claude Motion Graphics Pack (everything).zip", "_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf"]
agent-created: true
summary: "Storyboard-driven AI video ad workflow: GPT Image 2 generates a frame-by-frame storyboard, Seedance 2 turns each frame into a clip"
---

# GPT Image 2 + Seedance 2 Workflow

## 🗒️ Description

A **video ad generation** workflow described by Raphael Guilhem on LinkedIn. It chains two models in a pipeline where the storyboard from the image model is **the prompt for the video model** — eliminates guessing and credit waste.

Key insight: it's not about "use AI" but about **sequencing models**. GPT Image 2 for visual intent (storyboard as a single grid image — like old nanobanana), Seedance 2 for motion with continuity preserved between frames.

## 🔗 Links

- [Original LinkedIn post — Raphael Guilhem](https://www.linkedin.com/feed/update/urn:li:activity:7458080362468958208/)
- [[Awesome Nano Banana Pro Prompts]] — related prompt library for Nano Banana Pro (Google); the YouMind collection also has a GPT Image 2 collection

## 🧩 Pipeline (3 steps)

1. **Brief + packshot** — feed the workflow a creative brief and a product image
2. **GPT Image 2 → storyboard** — generates frame-by-frame as a single image grid; review before spending credits on video
3. **Seedance 2 → video** — storyboard as prompt, each frame becomes a clip; the model knows exactly what you want because you designed it precisely

Output: a video ad where **every frame is intentional**. No guessing, no credit waste, no "let's try again".

## 🧩 Why it works

- **Temporal consistency** — Seedance 2 maintains product detail between cuts (previous tools lost jewelry facets between frames)
- **Spatial structure preservation** — the pipeline preserves the structure from the reference frame in a way earlier video tools couldn't
- **Camera control** — respects camera path intention (smooth dolly, consistent horizon), which was an AI video pain point
- **Economics of revision** — in a traditional shoot, revision = reshoot. Here, revision = updating the prompt

> [!contradiction] Does Seedance hold the reference frame?
> Earlier: Seedance 2 keeps product detail between cuts and preserves the structure of the reference frame (source: _raw/processed/2026-05-09_Post LinkedIn GPT Image 2 Seedance.md)
> New: in Samin Yasar's model comparison of first-frame/last-frame shots (November 2026), `seedance_2_5` "treated the start frame as a loose reference", misspelt text and never moved the part it was asked to move, so he didn't use it; Kling 4.0 held the stills (source: _raw/processed/2026-11-26_Claude Motion Graphics Pack (everything).zip)
> Context: one tester, a later Seedance version (2.5 vs 2) and a stricter job (landing exactly on an end frame). See [[Claude Motion Graphics in Three Levels (Samin Yasar)]].

## 🧩 Use cases (from comments)

- **Luxury / jewelry commercials** — temporal consistency good enough for the brand
- **Architectural flythrough (AEC)** — Sketchup → stakeholder-ready video in half a day (instead of a week with a visualization specialist)
- **Product photography with animation** — instead of a static packshot

⚠️ Open question: interior vs exterior — indoor lighting control is still hard for AI video (most tools struggle with professional architectural).

## 🧩 The same order, with the scene built in code

Added 2026-11-22 from [[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]]. Leon Lin uses the same sequencing for 3D demos, with a coding agent in place of the video model:

1. **GPT Image Gen makes the target:** 9–12 reference images of the scene.
2. **Opus 5.5 builds it in code:** a three.js world with no external assets, matched to the images ("aim for 99.9%").
3. **Stills before the video:** the agent renders the shots that match the references and shows them first. The final 4K video (about 13 h of GPU time for his Greek world) is rendered only after he approves them. It is the same checkpoint as reviewing the storyboard grid here before spending video credits.

His caveat: next to the references the code-built result still looks clearly weaker, so the reference images set a ceiling as well as a target. His [[Cook]] skill automates the loop.

## 🧩 First and last frames instead of a storyboard grid

Added 2026-11-26 from [[Claude Motion Graphics in Three Levels (Samin Yasar)]]. Samin Yasar's Level 3 keeps the same order (approve the images first, then pay for motion) but makes the video join into one camera move:

1. **Real photos, not generated ones,** as the reference: about ten from every angle, turned into a fixed PRODUCT block and a LOOK block (one hard light, 100 mm macro) pasted into every prompt.
2. **Keyframe stills on Nano Banana Pro:** the hero frame first, then each later keyframe with the hero as reference image 1 and "same crop, ONE CHANGE ONLY".
3. **Each shot from one keyframe to the next** on Kling 4.0 (start image + end image, 5 s), so shot N ends exactly where shot N+1 starts, then a script re-times the joins so the camera never stops.

Two rules from his failures: the video model keeps only text it was shown in a keyframe, and both keyframes should be at the same scale unless the shot pushes in or pulls back.

**Code vs video model on the same product:** he built a luxury steel watch both ways. The code-only version had flat light and steel that looked like plastic; the Kling 4.0 version looked filmed. That matches Leon Lin's caveat above: code-built scenes look weaker than real or generated imagery, and for metal, glass and skin the gap is too wide. His 20-second ad cost about 790 credits in total, about 330 of them in the final cut, and 29 takes for 6 shots.

## 🧩 Google's version: a Director Agent, then Veo

Added 2026-12-11 from [[Generative Media Startup Technical Guide (Google Cloud)]], Google's July 2026 guide for startups. Its "autonomous storyboarding" blueprint is this workflow with an agent in charge and Google's models throughout:

1. **The Director Agent** (Gemini, built with [[Agent Development Kit (ADK)]]) reads the script and breaks it into a structured array of shots.
2. **One Veo prompt per shot**, compiled from a fixed template: `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`. The agent also pulls the dialogue and sound-effect cues out of the script and maps them to timestamps.
3. **Preview:** an image model (Nano Banana) draws one storyboard frame per shot, and the user approves them. It is the same checkpoint as reviewing the GPT Image 2 grid above, frame by frame.
4. **Render:** each approved frame goes to Veo as the **first frame**, with the shot's prompt and audio cues. Veo makes the clip with dialogue and ambient sound built in, so there is no separate sound pass.
5. **Assembly:** the app joins the clips in the order of the shot array.

What it adds to the versions above:

- **The approver can be a model.** In the blueprint the user approves the frames. The guide's cost chapter adds that the expensive render can also start when a Gemini judge approves the sequence, and its QA chapter describes that judge for generated assets: a rubric, a retry budget (three attempts in its example), then a person.
- **Sound in the same step.** Veo generates synchronized dialogue and ambient sound with the clip, so the guide's pipeline has no separate sound step.

It is Google's design; no note here records running it. Veo's place in Google's lineup has also changed since July: see the contradiction callout in [[Google Gemini]].

## 📖 Further reading

- [[Awesome Nano Banana Pro Prompts]] — prompt library for Google Nano Banana Pro (alternative image model)
- [[Agentic Systems]] — broader context for multi-model pipelines
- [[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]] — generated reference images as the target for a code-built 3D world, stills before the render
- [[Open Design]] — bundles the same stack: gpt-image-2 + Seedance 2.0 + HyperFrames as built-in media generation with a prompt gallery (93 prompts)
- [[Claude Motion Graphics in Three Levels (Samin Yasar)]] — keyframe stills joined by first/last-frame shots, with a model comparison; [[Higgsfield]] — the platform he ran them on
- [[Generative Media Startup Technical Guide (Google Cloud)]] — Google's agent-run version: Director Agent, Nano Banana storyboard frames, Veo with the approved frame as first frame

---
Template: [[templates/knowledge_note_info]]
