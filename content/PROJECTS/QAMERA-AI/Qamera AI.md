---
title: "Qamera AI"
date: 2026-04-09
enableToc: true
openToc: true
tags: ["project", "ai", "saas", "product", "qamera"]
type: basic-note
agent-created: true
agent-reviewed: 2026-12-11
sources: ["_raw/processed/2026-12-07_2026-12-07-research-website-copywriting-ai-seo.md", "_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf"]
summary: "AI-powered virtual photo studio for e-commerce — B2B SaaS by 200IQ Labs"
---
# Qamera AI

## 🗒️ Description
AI-powered virtual photo studio for e-commerce. Users select, compare, and approve AI-generated product photography and video — zero prompting required.

Built by **200IQ Labs PSA** where I'm CTO & Co-Founder (30% equity).

## 🧩 Key features:
- Packshot creation with automatic background removal
- AI custom models (virtual mannequins)
- AI scenery and backgrounds
- Photo sessions (batches of 10 per config)
- Video generation (HD, 5s clips)
- Reel editing (auto-montages)
- Style library (11+ pre-built visual styles)
- Teams with role-based access and credits system

## Target market
Primary niche: swimwear & lingerie brands (high sizing complexity, ad censorship requiring constant fresh variants). Secondary: broader fashion e-commerce.

## Technology

### Stack
- **Frontend/app**: [[Next.js]] 16 (App Router) + React 19, [[Tailwind CSS]] 4, [[shadcn-ui|shadcn/ui]], scaffolded on [[MakerKit]]. Monorepo via [[Turborepo]], [[pnpm]].
- **Backend/data**: [[Supabase]] (Postgres + Auth + Storage) with row-level security as the multi-tenant boundary. Airtable survives as a legacy bridge being migrated into Postgres.
- **Hosting**: [[Vercel]] for the app; a self-hosted Docker stack on [[Hetzner]] runs the worker + queue. [[Docker]] for containers, [[Git]] (OpenSpec-style change proposals) for version control.
- **AI generation**: multiple providers — [[BytePlus Seedream|BytePlus Seedream 4.0]] (primary text/image-to-image, up to 4K), [[Google Gemini]] (image analysis + idea generation), [[Replicate]] (legacy fallback), [[Topaz Labs]] (upscaling).
- **Supporting services**: [[Stripe]] (subscriptions + credit top-ups), [[Cloudflare]] Turnstile (CAPTCHA), Keystatic (blog/changelog CMS), Meta Ads Pixel + CAPI (conversion tracking), [[Sentry]] (errors), Vercel Analytics, email (dead-letter-queue alerts; the alerts to [[ClickUp]] are switched off, noted 2026-12-11).

99% of code changes are made by AI coding agents ([[Agentic Coding]]). I design the environment, agents implement.

## ⚙️ Architecture know-how
- **Async job pipeline (HTTP variant of [[RabbitMQ]]).** The web app publishes a `run_due` request to RabbitMQ; a thin Node worker on Hetzner consumes it, enforces platform + per-account provider limits, then calls back into the web app over authenticated HTTP (`/api/internal/cg/process-one`) to do the actual generation. Keeping the heavy logic in the web app avoids Vercel's infinite-loop / timeout traps while the worker stays a stateless orchestrator.
- **Coalescing + watchdog.** A 5-second bucket dedup (unique constraint on `account_id, provider, bucket_ts`) collapses bursts; a watchdog resets `dispatched_at` rows older than ~10 min to recover stuck jobs. State transitions use compare-and-swap for idempotent retries.
- **Credit system is application-first, ledger-based.** Logic lives in a TypeScript service layer, not SQL functions: a `credit_transactions` history plus `credit_reservations` holds, guarded by advisory locks. Reservations are released on failure, confirmed on success — per-job pricing tiers (3–12 credits).
- **Repository + Service pattern**, event-driven (in-memory now, designed to move onto the queue). RLS does authorization so loaders avoid manual auth checks; the admin client bypasses RLS only in rare, audited paths.

## 🎯 Go-to-market know-how
- **Platform-first pivot (2026-04)**: ~70% effort on e-commerce platform integrations (Saleor, Shoper, PrestaShop, then Shopify), ~30% founder-led direct sales in the swimwear/lingerie niche.
- **"Language of money" value selling**: every artifact anchored to a concrete profit number + proof + before/after visual. A pre-discovery sales pipeline (account scoring → contact selection → opportunity FSM → opener → drafts → response monitoring → next-step) is itself implemented as a chain of agent skills over an Airtable CRM.

## 🌐 Marketing site — what the copy research says

*Added 2026-12-07 from the website-copywriting research ([[Writing Website Copy — Research Overview]]). Item numbers refer to that research.*

- **A page per platform integration.** The platform-first pivot makes integration pages core: one per platform (Saleor, Shoper, PrestaShop, then Shopify), each describing real behaviour (images back to product media, variants, alt text, draft vs live) from a verified fact sheet, with a matching marketplace listing. Use-case pages go by job (flat lay to on-model, packshots, reels, ad variants); a swimwear and lingerie page once a case exists (#47).
- **A credit table with a worked cost per image.** The 3–12-credit tiers need a per-action credit table, images per plan and a cost per image to set against a photoshoot, with the credit formula in plain text. Prices stay identical across language versions and platform listings, and plans, per-image prices, limits and image rights are server-rendered text on /pricing (Server Components or static on [[Next.js]]), because AI fetchers don't run JavaScript (#20, #52).
- **A trust page with an AI section.** Training stance per image provider and for Qamera, retention, image rights, and Art. 50(2) output marking with its dates left open; whether Qamera counts as an Art. 50(2) "provider" is a question for counsel. Controls: row-level security as the tenant boundary, [[Stripe]] payments (verify no card data is stored), what [[Sentry]] receives. The sub-processor list starts from the providers above; every integration page links to it (#32, #48).
- **Compare against a studio shoot, not a self-ranked list.** Comparison pages set Qamera against a studio shoot, an in-house photographer, freelance retouchers, generic AI image tools and named competitors, with sample images and real cost per image. No "best AI product photography tools" list with Qamera first (#46).
- **One category label.** "AI product photography", not alternating with "virtual photo studio" and "AI fashion models" unless a fact sheet defines how they relate; reviews on app stores and directories that name the use case (swimwear sizing, ad-policy variants) (#53).
- **The IPTC AI tag survives exports.** Merchant Center requires AI-generated product images to carry IPTC DigitalSourceType trainedAlgorithmicMedia. Writing the tag by default, and keeping it through optimisers that strip metadata, turns a customer duty into a selling point; the site should say so (#13, #32).
- **A limit on "language of money".** The value-selling rule above anchors every artifact to a profit number. The research adds where that number may come from: time-to-publish or cost-per-image figures only where a customer measured them; conversion or return-rate claims need the customer's data, a period and a named or described store, or they are labelled customer-reported. The research found no independent study of AI product photography and conversion, so no conversion-lift promises (#7, #13, #41).
- **Proof and tests.** Real before/after pairs from named brands, with permission and labelled as AI-generated; a free sample on the buyer's own product is proof and risk reversal in one (#7). First-party test data with method and date (quality across garment types, turnaround, cost per image vs a studio shoot) is what AI answers can cite (#36). Tests go on value proposition, offer, proof and pricing presentation, measured on activation (first successful generation), not sign-up clicks (#10).

## 🎬 Generation pipeline — patterns from Google's generative-media guide

*Added 2026-12-11 from [[Generative Media Startup Technical Guide (Google Cloud)]] (July 2026). The guide never mentions Qamera: the agent drew this mapping while ingesting the guide, and none of it is decided or built.*

- **Automated QA before the customer sees an image.** A judge model checks each output against the prompt and the style rules. A rubric autorater turns the prompt into yes/no questions (for example: is the garment there, is the background clean, is there no stray text?) and scores each one. A failure goes to an optimizer step that rewrites the prompt and generates again. After **at most three retries** the job stops, logs the fault and lands in a human review queue. It would fit the async job pipeline above as a "needs review" state next to the compare-and-swap transitions. Open question for the credit ledger: does a reservation cover the retries, or only one generation?
- **Cheap previews, paid renders.** Users already select, compare and approve. The guide's point is to make the preview cheap (low resolution, a faster model) and run the 4K render or the video only after approval. That maps onto the 3–12-credit tiers: previews at the bottom of the scale, the full render as the charged step.
- **The same model across shots without fine-tuning.** The guide's "brand arcade" blueprint puts one character into many outfits and locations from 3–5 reference images on Nano Banana Pro, and the guide says Gemini Image (the Nano Banana family) takes up to 14 reference images per request. That is the virtual-mannequin and scenery job. Gemini is already in the stack for analysis, so Nano Banana Pro is a candidate to test next to [[BytePlus Seedream]] for it.
- **Store the recipe, not just the image.** Keep the prompt template, the exact model version, hashes of the reference images and the style settings with every output, so a customer's session can be regenerated later without drift. That also helps when a provider re-routes a retired model ID to a newer model, as [[Google Gemini]] now does.
- **Provenance next to the IPTC tag.** Google's models embed SynthID and Google supports C2PA. The marketing-site section above already plans the IPTC DigitalSourceType tag; all three marks should survive the pipeline and the platform exports.

## 🔗 Links
- [[About]] — my role
- [[PLSoft]] — my consulting practice (separate entity)
- [[Agentic Systems]] — agent architecture used in development
- [[agentic-ai-system]] — 200IQ LABS multi-agent advisory repo (orchestrator + context)
- [[Agentic AI Repos]] — full 3-repo architecture
- [[Open Hive Playbooks — Fit for My Agent Systems]] — which Open Hive sales playbooks fit the 200IQ LABS agent repo
- [[Spec-driven SEO and GEO]] — SEO foundation case study (2026-04, 9 spec-driven changes in 5 days)
- [[Dev Libraries & Build Tools]] (Zod, Playwright, Vitest, Pino) · [[Marketing, Sales & Publishing SaaS]] (Keystatic, Meta Ads)
- [[AI UX Design Tools]] — design skills for the product and marketing site; UI UX Pro Max's SaaS patterns plus Impeccable fit this Next.js + shadcn stack
- [[Writing Website Copy — Research Overview]] — the 2026-12-07 website-copy research; for this product see [[Website Copy by Site Type]] (#12–14), [[Website Copy by Page Type]] (#20, #46–48) and [[SEO and GEO for Website Copy]]
- [[Generative Media Startup Technical Guide (Google Cloud)]] — Google's architecture for media apps: judge loop with a retry budget, preview/render split, recipe versioning, SynthID/C2PA
