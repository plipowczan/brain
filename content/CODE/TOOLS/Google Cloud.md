---
title: "Google Cloud"
date: 2026-04-09
enableToc: true
openToc: true
tags: ["tool", "cloud", "infrastructure"]
type: tool
sources: ["_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf"]
agent-created: true
summary: "Cloud infrastructure for Qamera AI — compute, storage, AI services"
---
# Google Cloud

Google's cloud computing platform — infrastructure for [[Qamera AI]].

## Links
### Description
Full cloud platform with compute, storage, networking, AI/ML services, and managed databases.
### Download or use
[cloud.google.com](https://cloud.google.com)

## Reasoning for
Main infrastructure provider for Qamera AI. Key services:
- Compute Engine — VM instances for AI workloads
- Cloud Storage — media file storage
- BigQuery — analytics and reporting
- Cloud Run — containerized services

## Alternatives considered
- Azure — familiar from .NET background, but Google Cloud better for AI workloads
- AWS — largest ecosystem, but team already set up on GCP

## 🎬 For generative-media apps

*Added 2026-12-11 from Google's July 2026 startup guide, [[Generative Media Startup Technical Guide (Google Cloud)]]. This is Google describing its own platform.*

- **Gemini Enterprise Agent Platform** (formerly Vertex AI): Google Cloud's platform to build, scale and govern agents on company data. It offers 200+ models ([[Google Gemini]] plus third-party and open ones), MLOps tools and the open-source [[Agent Development Kit (ADK)]].
- **Two-pronged generative-AI indemnity:** Google covers both the training data behind its models and the output users generate, provided they follow responsible-AI practices and don't infringe on purpose.
- **Provenance built in:** Google's media models embed a SynthID watermark, and Google supports C2PA metadata. Apps should keep both through the pipeline and show the content credentials.
- **Infrastructure patterns from the guide:**
  - Pass immutable Cloud Storage URIs (`gs://…`) between pipeline steps instead of the media itself; models read straight from the bucket.
  - Keep editing-session state (prompt history, seeds, settings) in Cloud Memorystore for Redis, and send clean, stateless histories back to the Gemini API.
  - Before a final render, lock the asset's state with Memorystore locks plus a Cloud Tasks queue, so a late change can't slip into the export.
  - Cloud Functions for async preview calls, with the full-resolution render waiting for the client's approval.

## Resources
[Google Cloud Documentation](https://cloud.google.com/docs)
- [[Generative Media Startup Technical Guide (Google Cloud)]] — Google Cloud as the base for a generative-media app
- [Generative AI indemnification](https://cloud.google.com/blog/products/ai-machine-learning/protecting-customers-with-generative-ai-indemnification) · [Gemini Enterprise Agent Platform docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform)

---
Template: [[templates/tool]]
