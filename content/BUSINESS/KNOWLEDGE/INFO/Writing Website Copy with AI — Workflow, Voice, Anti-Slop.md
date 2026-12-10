---
title: "Writing Website Copy with AI — Workflow, Voice, Anti-Slop"
date: 2026-12-07
enableToc: true
openToc: true
tags: ["knowledge", "info", "research", "compiled", "copywriting", "website", "ai", "agent-skills", "ai-slop", "brand-voice", "polish", "evidence-based"]
type: compiled-note
sources: ["_raw/processed/2026-12-07_2026-12-07-research-website-copywriting-ai-seo.md"]
agent-created: true
summary: "9 researched items on writing website copy with AI: brief-first workflow, voice corpus, grounding, copy skills, LLM critique, de-slop, PL/EN, Google policy"
---

# Writing Website Copy with AI — Workflow, Voice, Anti-Slop

## 🗒️ Description

This note covers the AI group of the 2026-12-07 website-copywriting research: 9 of its 55 items, on how to write page copy with a model without it reading as slop, which tools do what, how to test copy, and what Google says about AI-written pages. It is cut for my situation: a solo B2B/technical consultant ([[PLSoft]]) and CTO of [[Qamera AI]], with Polish and English sites. Until now the vault said I had no skill or method for website copy; this is where that gap closes.

**Evidence discipline.** Each item carries the research's evidence badge (STRONG / MODERATE / SPLIT / ANECDOTAL / MIXED) and its AI-slop-risk rating, and most numbers come from vendors or single studies, so direction is more trustworthy than magnitude. Where an item's wording contradicts the report's corrections, I went with the correction: the Ju & Aral human-AI team label had no direct effect on CTR, and Wynter's 64% is 100 B2B SaaS marketing leaders, not buyers. The full report is archived at `_raw/processed/2026-12-07_2026-12-07-research-website-copywriting-ai-seo.md`, the workspace is `_raw/research-workspaces/website-copywriting-ai-seo/`, and the hub [[Writing Website Copy — Research Overview]] holds the open conflicts and corrections.

## 🔗 Links

- [[Writing Website Copy — Research Overview]] — the hub: item list, open conflicts, corrections
- [[Website Copy Foundations — Customer Words, Positioning, Proof]] — the customer language and proof bank every brief here inherits
- [[Website Copy by Site Type]] — what a consulting site and a B2B SaaS site each need before any drafting
- [[Website Copy by Page Type]] — the homepage, service, pricing and case-study pages this workflow fills
- [[SEO and GEO for Website Copy]] — search intent, E-E-A-T and AI citation; #32 here is only the policy side
- [[Writing Social Media Posts with AI — What Actually Drives Virality]] — the same craft for posts. #25 adapts its brief protocol (#34 there) to pages, #26 swaps its feed voice (#36 there) for a company voice, and both notes pick representative exemplars; website copy should sit at the lower end of its 2-3x speed-up
- [[AI UX Design Tools]] · [[Impeccable]] · [[Hallmark]] — the design layer for the same pages; #28 counts Impeccable among the installed tools, but none of them is a page-copy drafting skill
- [[Claude SEO]] — its content_humanize.py is a deterministic phrase-swap de-slop step (#28)
- [[Spec-driven SEO and GEO]] — its sitemap example uses hreflang "uk" (#31)
- [[Marketing Agent Research]] — the agent design that could run the drafting and approval steps below
- [[agentic-ai-private]] — where my brand files sit and where the copy skills' context file would go (#26, #28)
- [[Deep-Research-skills]] — the pipeline that produced the report
- [[PLSoft]] · [[Qamera AI]] — the two sites this is cut for

## 🚀 Main message

1. **The model drafts; I own the facts and the anchors.** Human-AI combinations lost to the better of either alone on average (g = -0.23 over 106 experiments), and an opinionated assistant shifted what people wrote and believed, mostly unnoticed. So a brief with what only the business has comes first, I hand-write the H1, subhead, CTA and one proof line before seeing candidates, and named gates decide what ships (#25, #50).
2. **Grounding in my own material is the main defence against generic copy, and it still leaks.** Commercial RAG legal tools still hallucinated 17-33% of the time, and citations prove the text exists, not that it supports the sentence. Extract exact spans, verify them with a substring script and run the claim check in a fresh session (#27).
3. **A model can approximate a company voice, not clone mine.** 5-shot imitation reached 87-93% top-5 attribution on Reuters news but 26-36% on Reddit, and 2 to 10 examples changed little. Structured page copy is within reach; the last mile is my edit (#26, #50).
4. **Sameness is the most robust finding, so check structure and specificity, not word lists or detectors.** 22 LLMs were far more alike than 102 people; "delve" fell once publicised; five frequent LLM users beat most detectors. A section a competitor could publish under their name fails (#30, #50).
5. **Use models to find what a page fails to say, never to pick the winner.** The best model picked the higher-engagement message 62.1% of the time against 50% chance, synthetic clicks differed from people's in 53% of tasks, and 55.4% of A/B vs B/A pairs reversed. Real readers decide (#29).
6. **Google judges value and purpose, not authorship, and real-traffic tests average out at parity.** AI use is neither a violation nor a ranking bonus; many low-value pages break the scaled content abuse policy however they were made. Plan for parity, not for an AI win (#32, #50).
7. **Polish is its own product with its own gate.** Transcreate from one shared fact sheet instead of translating; English linters pass Polish slop, and the best-documented Polish de-slop fork made 0 real improvements in 81 proposals in its own test (#28, #30, #31).

## ⚠️ What did not hold up

Circulating claims that failed the research's source checks, picked for what matters most on my two sites, duplicates merged.

| Claimed | What the sources actually say | Item |
|---|---|---|
| Humans plus AI always beat either alone | Vaccaro et al. 2024: on average combinations did worse than the best single performer; the creation-task gain was not statistically significant | #25 |
| AI makes copywriting 10x faster | Best controlled estimate: a 40% time cut on 20-30 minute tasks that needed no factual accuracy or company context (Noy & Zhang); the vault's estimate for posts is 2-3x, and website copy should be expected at the lower end | #25 |
| The EU AI Act requires labelling AI-written website copy | Art. 50(4) covers AI-generated text informing the public on matters of public interest and exempts text under human review with editorial responsibility; ordinary marketing pages are rarely in scope | #25 |
| Upload a few samples and the model writes like you | EMNLP 2025: few-shot imitation stays far from the target on informal text, more examples barely help, most imitations were flagged as AI by GPTZero; Styles and Projects are containers, not learning | #26 |
| An LLM judge can tell whether a draft is on-brand | LLM judges and embeddings measure topic, not style; the Brand Voice plugin's QA agent (Haiku) checks rule compliance, not stylistic distance | #26 |
| RAG makes AI output hallucination-free | Magesh et al.: commercial RAG legal tools still hallucinated in at least 17% of queries (17-33% in the preprint) | #27 |
| If an answer has citations, it is grounded | Anthropic's Citations API guarantees only that the cited text exists in the document, not that it supports the claim or that every claim has one | #27 |
| Humanizer keeps facts unchanged; a de-slop pass only removes AI phrasing | True up to 3.x (installed locally); upstream 4.0.0 says the skill "no longer forbids adding facts" and tells the model to add a detail it knows to be true | #28 |
| Clearer copy brings +81% conversions, a 38% shorter sales cycle, 28% lower CAC and 175% more referrals (marketingskills, citing "Founding Marketing") | No primary source found; the figures circulate only inside the skill | #28 |
| AI personas can tell you which headline will win | PersuasionBench best case 62.1% on pairs, most models 51-57%; Spotify: raw predictions recovered 39% of the effect; Wynter's own grader calls itself directional | #29 |
| Ban the slop list and the problem is solved | Token banning becomes unusable at about 2,000 patterns (Antislop); models told to avoid em dashes overuse commas and periods instead | #30 |
| AI detectors can tell whether copy is AI-written, or confirm it sounds human | Wikipedia advises against relying on them; detectors misclassify non-native English writing (Liang et al., 2023), a Polish author writing English included; five expert readers beat most detectors (Russell et al.) | #30 |
| Google will translate my English pages for Polish searchers anyway | Google's translated-results feature lists about 20 languages and Polish is not one (doc read 2026-12-07) | #31 |
| Google penalises AI-written content | Since February 2023 the test is quality and purpose, not origin: appropriate AI use is not against Google's guidelines and earns nothing special, and the rater guidelines say AI use alone does not set the rating. Content made to manipulate rankings, scaled content abuse included, is penalised however it was made. Observed ranking effects stay open (conflict "AI-written pages and rankings") | #32 |
| Add a human-reviewed label | Illyes: such a label is not a trustworthy signal; the review itself is the expectation | #32 |
| AI features need llms.txt, special schema, chunked content or AI-specific phrasing | Google's May 2026 guide says none is needed for Google's AI features, and llms.txt neither helps nor hurts in Google Search (Google's side only; llms.txt is an open conflict) | #32 |
| Ju & Aral: human-AI teams got better CTR | No significant direct CTR effect (-0.011 log-odds); the team indicator had no direct effect on cost per click or view time either. Human-AI teams wrote text rated about 0.32 points higher on a 7-point scale, and each rating point raised CTR about 3.5%; indirect effect about 1% | #50 |
| AI landing page beat human page by 44.83% (Crazy Egg) | The AI version was a full redesign with new structure, built by a conversion-tool vendor; not evidence about AI-written copy | #50 |

## 🧩 The 9 items

Format per item: what it is, Evidence, Do, For PLSoft / Qamera, Watch / measure. The heading carries the research's evidence badge and its AI-slop-risk rating; vendor and preprint numbers are marked as such.

### A. The workflow (#25–27)

#### 25. Brief-first, human-in-the-loop workflow for website copy · SPLIT · AI slop risk: High

A gated process for page copy: I write the brief with what only the business has, the model drafts, varies and critiques with facts locked, and named human gates decide what ships; every page has an owner and a review date. It adapts the social-post protocol (#34 in [[Writing Social Media Posts with AI — What Actually Drives Virality]]) to pages, which share one message site-wide and live for years.

- **Evidence:** Noy & Zhang (Science 2023, n=453): time per task down 40%, graded quality up 18%, but on 20-30 minute tasks needing no factual accuracy or company context, which website copy does need. Dell'Acqua et al. (758 BCG consultants): on the task outside the frontier, AI users were 19 percentage points less likely to be right. Vaccaro et al. (Nature Human Behaviour 2024, meta-analysis of 106 experiments): human-AI combinations lost to the better of either alone (g = -0.23). Jakesch et al. (CHI 2023, 1,506 writers): an opinionated assistant shifted what people wrote and believed, mostly unnoticed. The gates themselves are practitioner inventions, untested on conversion, rankings or AI citation.
- **Do:** once per site, a message house (positioning, 3-5 pillars, proof bank with IDs, base, period and permission, PL/EN glossary, banned claims, owner) that every brief inherits. Per page, about ten lines: the five social lines plus search intent, arrival context, top 3 objections, 3-5 answerable questions, constraints; no "only we know" line, no page. Word wireframe before design; hand-write H1, subhead, CTA and one proof line before seeing candidates; draft in a fresh context with proof IDs and [MISSING: ...]; critique elsewhere. Gates: claim ledger with zero ABSENT, substitution audit (at least 2 of hero, value and proof sections fail with a competitor's name), legal, accessibility, key copy in server-rendered HTML, a reader test with 5-20 people. Sign-off log, freeze, PR; re-gate on any claim, number, price, CTA or hero change. The research's own estimate: 6-12 h once, 3-6 h per key page.
- **For PLSoft / Qamera:** solo, the second reviewer becomes a fresh-context critique plus one client or peer and a night's pause. The three headline results on [[PLSoft]] go on a page only once each has a base and period. [[Qamera AI]]: message house next to the [[Next.js]] code, "studio-quality" treated as a claim needing substantiation, real before/after output only, use-case pages gated one by one, each with its own fact.
- **Watch / measure:** brief theatre (an LLM-filled brief), anchoring on the first AI hero, "AI polish" after sign-off, site-builder placeholders, stale logos and prices. KPI: rejection rate of finished drafts, healthy band about 20-50%. Art. 50(4) rarely reaches a service page; the sign-off log is the cheapest proof of human review.

#### 26. Voice corpus and brand-voice guides for LLMs · SPLIT · AI slop risk: High

Two artefacts: a voice guide for people and models (attributes with means / doesn't mean / a real line, a tone-by-page-type matrix, terminology, positive rules, a separate banned list) and a labelled corpus of my real writing for exemplars and checks. For my sites it is a company or founder voice across page types, not the feed voice of the social research (#36 there).

- **Evidence:** Wang et al. (Findings of EMNLP 2025, six models, 400+ authors): 5-shot imitation stayed far off on informal text (top-5 attribution Reddit 26-36%) and did better on structured genres (Reuters news 87-93%); 2 to 10 examples changed little. Good for website copy, but the last mile is a human edit. NN/g (2016, n=100, fictional brands): casual bank copy rated more trustworthy (+0.3 on 5 points), yet playful car-insurance copy about 0.3 less than the serious one. NN/g 2024 (one author, ChatGPT): a single tone word produced caricature; descriptors plus sample copy worked better. Anthropic's docs (vendor): 3-5 relevant, diverse examples; say what to do, not what not to do.
- **Do:** 20+ samples per language (2-4 h) from proposals, sales emails, transcripts, talks, working pages; label type, date, permission; drop ghost-written and unedited AI text; strip personal data. 3-5 attributes, each with a corpus line and sample ID; tone matrix per page type; decide "I" or "we" and Ty / Państwo / impersonal; map brand terms to search terms. 8-12 positive rules in the prompt; the banned list runs afterwards in Vale (inflected forms or regex stems for Polish) or humanizer in check mode. 3-5 same-genre exemplars per page type and language, rotated. Voice guide, message house and customer-language bank in separate files, one versioned copy. One blind test: someone who knows the brand picks the guide-written draft over a competitor's page.
- **For PLSoft / Qamera:** solo, the voice is the person: no LinkedIn posts as page exemplars; choose "I" or "we" honestly. My brand files in [[agentic-ai-private]] are not wired to any website-copy skill and sit in two folders, a drift risk. [[Qamera AI]]: a glossary of terms kept English or fixed Polish (packshot, on-model, lookbook, PDP), tone rows for product UI and errors, a founder voice for sales emails.
- **Watch / measure:** adjective-only guides, a model-written guide from a thin corpus, exemplar cloning (check 6-word overlaps). A rising voice-match score with falling within-batch variance means duller copy, so the score is a floor. No credible voice-to-conversion KPI at low traffic. Review every 6 months and after a model change. Exemplar choice is open (see the tensions below).

#### 27. Grounding copy in own material (RAG) · SPLIT · AI slop risk: Medium

Page copy written only from a curated pack of my own evidence (cases, transcripts, proposals, reviews, retros, numbers), every factual claim traceable to a span. A small business's corpus is usually far below 200,000 tokens (about 500 pages), where Anthropic advises skipping retrieval: this is grounding plus verification, not a vector store, and the item calls it the main way a solo consulting site stops sounding generic.

- **Evidence:** grounding reduces fabrication without removing it: commercial RAG legal tools still hallucinated 17-33% of the time (Magesh et al., preprint; more than 17% in JELS 2025); models adopted wrong retrieved content over a correct prior more than 60% of the time (ClashEval, NeurIPS 2024); long inputs are used unevenly (Lost in the Middle, TACL 2024; Chroma, vendor research, July 2025). All read at abstract or summary level. Citations prove the text exists, not that it supports the sentence (Anthropic's own docs). One LLM tool fabricated or altered 57.5% of quotes in thematic analysis (Jowsey et al., PLOS ONE 2025). No controlled test of grounded vs ungrounded website copy.
- **Do:** inventory sources with date, client, language, permission; clear NDAs and consent, strip personal data, use a commercial plan or training off. An ID per source (C-01, T-03), transcript errors fixed in the numbers and quotes I'll use, proposals tagged as promises. Per page, 3-10 sources, documents first, instructions last. Extract exact spans as JSON, verify each by a substring script (a 20-line script, "the most valuable tool"), pick the lead proof myself, draft with span IDs and [NEED: ...], no rounding, "up to" or "typically". Claim check in a fresh session (ABSENT, MISMATCH), re-run after every voice, de-slop or translation pass. The research's own estimate: 6-12 h setup, 1.5-3 h per page.
- **For PLSoft / Qamera:** the three headline results on [[PLSoft]] have no base, period or method in the vault; each needs them plus permission. The bottleneck is permission: anonymised, approved case cards and a reference clause in new contracts. [[Qamera AI]]: the strongest proof is real customer output with permission; generated samples never pass as customer results. Polish quotes stay Polish; translated quotes are marked. Polish transcription: Whisper 42% WER vs 10.6% for [[ElevenLabs]] Scribe (vault).
- **Watch / measure:** a thin pack the model fills, promise laundering, "one client" becoming "clients typically", composite stories, smoothed quotes, leftover span IDs in the HTML. Track the verified-span share (target 100%), the substring failure rate, post-publish corrections.

### B. Tools and testing (#28–29)

#### 28. Copywriting agent skills and tools · ANECDOTAL · AI slop risk: High

What the named copy tools actually do, read from their own files on 2026-12-07. They cover five jobs: context store, drafting, editing and de-slop, review, page assembly. None supplies proof, and all of them will draft without it. This is the check on the vault's "no dedicated website-copy skill" line: drafting skills for page copy exist outside the vault, and no page-copy drafting skill is installed here (the item's inventory of this machine lists humanizer 3.0.0, writing-guidelines 1.0.0, [[Claude SEO]] and [[Impeccable]]).

- **Tools, as read:**
  - coreyhaines31/marketingskills v2.14.47 (MIT, about 64.9k stars, about 50 skills, several releases a week): copywriting 2.3.6 diagnoses the input first (A blank, B real voice present, C point edit), drafts 2-3 candidates per unit, rules out "invented stats, customers, or results", declines unsupported claims, names the evidence needed and marks gaps [NEED: ...]. Also copy-editing 2.2.4, cro 2.0.6 (renamed from page-cro in v2.0), product-marketing 2.2.3 (writes a shared .agents/product-marketing.md with verbatim Customer Language and Proof Points), customer-research 2.0.9, ai-seo, programmatic-seo. Installs with `npx skills add` ([[Vercel Skills]]); runs in [[Claude Code]], Codex, [[Grok Build|Cursor]]. The author runs a conversion agency and the README carries sponsored integrations. The research's recommended drafting skill.
  - Anthropic Marketing plugin 1.2.0 (knowledge-work-plugins, Apache-2.0, about 37.7k stars; Cowork and Claude Code): draft-content writes landing-page copy from a generic template with a "Social proof placeholder" and asks for metrics but does not refuse without them; content-creation has one five-bullet web section, nothing for homepages, service or about pages; brand-review always flags unsubstantiated superlatives, comparative claims, missing disclaimers and unattributed testimonials, the part worth keeping.
  - Brand Voice plugin 1.1.0 by Tribe AI (MIT; partner-built, hosted in Anthropic's repo, not an Anthropic plugin): discover-brand, generate-guidelines (We Are / We Are Not, tone matrix, confidence scores), enforce-voice; a Haiku QA agent with a PII check; Gong and Granola transcript analysis. Individual users only; team enforcement announced. It checks voice, not claims.
  - blader/humanizer (MIT, about 77.8k stars; 25-26 patterns from Wikipedia's "Signs of AI writing"): upstream 4.0.0 says "Where the text is generic, add a specific detail you know to be true"; the installed 3.0.0 forbids making things up.
  - Polish de-slop: no canonical humanizer-pl; GitHub has at least eight unrelated repos (0-14 stars). The best documented, pielas-activy/humanizer-pl, ran its own test with Bielik-11B as reviewer: 8 texts, 81 proposals, 0 real improvements, 40-50% harmful. Unvetted; check each licence.
  - [[Claude SEO]]'s content_humanize.py: deterministic 1:1 phrase swaps plus invisible-Unicode stripping; adds no content.
  - vercel-labs writing-guidelines 1.0.0 (installed): a docs reviewer that fetches its rules from GitHub on every run; not built for marketing copy.
  - Claude Projects: context store that switches to retrieval mode near the context limit, per Anthropic's Help Center; one user report says earlier.
  - Jasper IQ and WRITER: paid per-seat enterprise brand-voice platforms. WRITER's 85% less subject-matter review time comes from a Forrester study WRITER commissioned.
  - Relume, Framer AI, Webflow AI: site builders that write copy; none marks generated lines as drafts (Webflow read via search snippets only).
  - This vault's local brand-voice-generator skill (.agents/skills/) builds tone files for a slide generator; it is not Tribe's plugin and not for website copy.
- **Evidence:** behaviour verified from primary files; no controlled test of any tool on conversion, trust or genericness. The only numbers are vendor-commissioned (WRITER), unsourced (a +81% conversions figure inside the copywriting skill) or self-run (the Bielik test). Worked example, one DEV Community self-report: an AI-generated landing page for Mayasura carried fake avatars, invented logos, six invented testimonials, four invented stats and pricing tiers for a product with no paid plan; the author deleted half of it ("No fake data, anywhere.").
- **Do:** context file first; one drafting skill per page; claim check by a person plus a script; copy-editing, then one de-slop pass per language with an "add no facts" override; claim check again; /brand-review as a second opinion; a site builder for structure only. Publish gate: grep the rendered HTML for '[', 'Lorem', 'Jane Doe', 'Client Name', 'XX%', '4.9/5', 'industry leaders', 'Imię Nazwisko', 'Twoja firma', 'liderzy branży'. Pin versions and read each SKILL.md diff before upgrading. The research's own estimate: 3-5 h setup, then 1-2 h per page plus 30-60 min for claim check and Polish read-through, and 15-30 min a month on skill diffs.
- **For PLSoft / Qamera:** PLSoft: marketingskills product-marketing, copywriting and copy-editing in Claude Code, with the context file in my private agent repo ([[agentic-ai-private]]) next to the brand files; humanizer pinned at 3.x for English plus a vetted Polish fork or a manual checklist; Marketing /brand-review as a second opinion; skip Jasper and WRITER. [[Qamera AI]]: product-marketing.md as the single source for homepage, feature, pricing and comparison pages, cro for sign-up and demo pages; site builders add little on Next.js; no tool may generate "customer results" images. No tool asks about Ty vs Pan/Pani vs impersonal forms, so the decision goes in the context file.
- **Watch / measure:** silent behaviour changes on upgrade (humanizer 4.0.0, the page-cro rename), stacked tools imposing conflicting templates, English gates approving Polish slop, skills that fetch remote instructions. Targets: 0 placeholder hits at publish, 100% of factual lines with a proof ID. A high share of AI draft surviving on thin input is a warning sign, not a success.

#### 29. LLM critique and message testing · MODERATE · AI slop risk: High

A model as reviewer of page copy: a rubric judge, a fresh reader that restates the page (comprehension probe), or a simulated buyer panel, measured against tests with real people. The research's verdict: use it to find what a page fails to say and which claims lack proof, never to predict which version buyers prefer, and never let the drafting model grade.

- **Evidence:** predicting winners is weak, each figure from one study: in PersuasionBench (Singh et al., preprint) the best model (GPT-4o, 10-shot) picked the higher-engagement message 62.1% of the time against 50% chance; at Spotify Engineering (2026), raw gpt-4o-mini predictions recovered 39% of the human effect on the Upworthy archive. Synthetic respondents diverge: negative predictive validity (mean R2 -0.14) across 37 LLMs vs 263 employees (Plausible but Not Valid, preprint); NIM's 500 GPT-4 twins vs 500 consumers differed on 75-80% of brand questions; synthetic clicks differed from 3,431 people's in 53% of tasks, and personas or chain-of-thought did not help (Kuric et al. 2026, preprint). Twins built from interviews matched people at 0.85 vs 0.71 for demographic twins (Stanford-Google, 1,052 adults, via NN/g). 55.4% of A/B vs B/A pairs reversed over 9,312 judgments (Awuni et al. 2026, preprint). No study measured conversion.
- **Do:** answer sheet first (15 min): what it is, for whom, why over alternatives, what happens after the CTA, pricing. Run on server-rendered text. Comprehension probe in a fresh chat on another model family, hero then full page, quoting the line, NOT STATED when absent. Blind rubric, one criterion per call, PASS/FAIL with a quote, no rewrites, no overall score. Persona cards only from real customer quotes, plus two sceptical ones from lost deals; collect questions, not scores. Pairwise only for two heroes: Text A / Text B, both orders, three samples each; the survivor goes to humans. Calibrate on 30+ of my own labelled examples. Then five real target readers decide.
- **For PLSoft / Qamera:** PLSoft: probe and claim rubric yes, persona panels no; CTOs and operations heads at mid-size firms are a niche models represent poorly. Wynter's paid panel (from USD 899 pay-as-you-go, per its pricing page) is hard to justify solo except for a major repositioning (the research's judgement), and its coverage does not name Poland. [[Qamera AI]]: cut 20 headline variants to 3 and check every feature claim has proof; real A/B tests win on sign-up and pricing pages. Probe the Polish page in Polish.
- **Watch / measure:** panel agreement above 80% means collapse. Discard generic tips ("add social proof", "dodaj dowód społeczny") with no named claim. Scores rising while numbers vanish signal a self-grading loop. Never claim "tested with buyers" for a synthetic panel. Wynter's free grader keeps reports public by link for 60 days.

### C. Quality and policy (#30–32, #50)

#### 30. AI slop detection and de-genericising website copy · MODERATE · AI slop risk: Very high

Finding default model output in my page copy (stock words, contrast-and-triad structures, uniform rhythm, claims nobody owns) and replacing it with what only my business could write. AI and automation consulting sites are among the most generic, so this is the main way to differ. Word lists catch yesterday's models: check structure and specificity, run Polish separately, never chase a detector score.

- **Evidence:** "moderate" covers English tells only; Polish tells are anecdotal and no conversion test exists. Kobak et al. (Science Advances 2025): at least 13.5% of 2024 PubMed abstracts were LLM-processed. "Delve" fell from April 2024 once publicised (Geng & Trotta, Findings of ACL 2025), so lists go stale. Five frequent LLM users, by majority vote, misclassified 1 of 300 articles, beat most detectors and stayed accurate under paraphrasing and humanization (Russell et al., ACL 2025, single study). Raptive's "48% less trustworthy" is vendor data (n=3,000), design undisclosed.
- **Do:** scan everything shipped (title, meta, alt text, JSON-LD), PL and EN apart. Substitution test, 10 min per page: a section a competitor could publish under their name fails, and so does one with zero checkable specifics (number with source, case, date, price, a "we don't do X"); get the input or cut the section. Structure first (negative parallelism, triads, "rather than", summary closers, uniform paragraphs), words second, from a dated, advisory list. Rewrite from supplied facts only, [GAP] where missing; re-scan with a different model; get a blind read by a daily chat-model user. Polish tells: "to nie X, to Y", "nie tylko…, ale też…", "odgrywa kluczową rolę", -ąc participle chains, Title Case headings.
- **For PLSoft / Qamera:** [[PLSoft]]: hero and services pages first, with specifics from 3-5 past engagements. [[Qamera AI]]: replace each feature card ("Stunning visuals. Seamless workflow.") with one measured fact; accurate copy on Merchant Center's rules for AI images is useful and non-generic.
- **Watch / measure:** word-list whack-a-mole, detector chasing, anti-AI mannerisms, invented specifics, English linters that pass Polish slop. Track substitution fails (target 0), specifics per section (at least 1, sourced), tell density per 1,000 words per language. Fewer tells with no more specifics means paraphrase, not improvement.

#### 31. Multilingual PL/EN transcreation for websites · MODERATE · AI slop risk: High

Re-authoring each page for the second market from one shared fact sheet and a per-market brief, instead of translating the finished page. Facts, offer and prices stay identical, which makes the pair a true hreflang equivalent; headline, search phrase, proof, objections and CTA are chosen per market. Machine translation is only a draft or a cross-check.

- **Evidence:** strong for Google's mechanics, moderate for LLM cultural gaps (preprints), stated preference or vendor data for business impact; no test compares transcreated with translated pages. CSA Research 2020 (n=8,709): 76% prefer product information in their own language, 40% never buy from sites in other languages, all self-reported. Native raters scored LLM translations of cultural content 1.68 of 3, idioms 1.65, puns 1.45 (Van Doren et al., preprint, Polish inclusion not confirmed). Peec AI (vendor, unreplicated): ChatGPT ran at least one English background search in 88.2% of Polish conversations. Ahrefs (vendor, 2023): 67% of 374,756 domains using hreflang had an issue.
- **Do:** parity matrix first (twin, market-only, not needed); only twins get hreflang. Both versions use only values from a fact sheet I confirm. Glossary, register (Ty or Państwo) and Polish conventions (16 700, 7,5%, „…”, sentence-case headings) fixed before drafting. Draft Polish from a Polish brief, customer language and exemplars; the English page is a fact reference only. Keyword research per language. Then an MQM-style critique in a separate call, native read-aloud, a parity diff, metadata per language; publish the pair together.
- **For PLSoft / Qamera:** [[PLSoft]]: about 8 twins, and I am the native reviewer. Keep the English page complete: it carries the facts AI assistants read. [[Qamera AI]]: transcreate the 8-12 decision pages; never machine-translate long-tail use-case pages. hreflang codes name the page's language: "uk" is Ukrainian, and a UK English page would be "en-GB" ([[Spec-driven SEO and GEO]] has the sitemap pattern).
- **Watch / measure:** parity drift, false twins, global logos on the Polish page, register drift, calques ("dedykowane rozwiązanie", "dostarczamy wartość"), auto-redirects by IP. Measure parity mismatches and hreflang errors (target 0), wrong-language landings, inquiries per language; at my volume, mostly by asking buyers which version they read.

#### 32. Google's stance on AI-generated content · STRONG · AI slop risk: High

Google judges content by value and purpose, not by who wrote it: AI use is neither a violation nor a ranking bonus. The line is content made primarily to manipulate rankings (since May 2026, also generative AI answers); many low-value pages break the scaled content abuse policy however they were made. PLSoft, with few pages and real projects, is low risk; Qamera's larger site is tempted into programmatic pages.

- **Evidence:** "strong" covers the policy text; performance evidence is split, enforcement evidence anecdotal. Raters give Lowest to main content that is all or almost all AI-generated with little effort or added value (rater guidelines, version 2025-09-11). Ahrefs 2025 (vendor, 600,000 URLs, own detector): AI share and position correlate at 0.011 (none detectable). Ahrefs 2026 (vendor): 40.35% of very-high-AI pages indexed vs 49.28% of low-AI ones; low and moderate AI pages got 2-3x the impressions of high and very-high AI ones; site age not controlled. Graphite (vendor, seen via press): 86% of ranking articles human-written. Gabe's August 2026 spam-update cases (tool estimates): a programmatic-plus-AI site lost over 200,000 queries.
- **Do:** one purpose sentence per page (a reader need, not a keyword); merge pages serving one need. At least one first-hand element per page before drafting; AI drafts only from it ([NEEDS FACT] where missing). A named person fact-checks body, title, meta description, structured data and alt text, and logs it. Real byline, no invented persona; keep the review, drop any "human reviewed" badge (Illyes: not a signal). Per Google's May 2026 guide, its AI features need no llms.txt, special schema or chunking.
- **For PLSoft / Qamera:** [[PLSoft]]: a blog of AI explainers ("what is RAG") is commodity content, and template "AI for [industry]" pages are the scaled pattern. [[Qamera AI]]: Merchant Center requires AI-generated product images to carry IPTC DigitalSourceType trainedAlgorithmicMedia, so writing the tag by default turns a customer duty into a selling point (Qamera's practice and optimizer stripping unchecked). Whether Qamera is an Art. 50(2) "provider" is for counsel.
- **Watch / measure:** page-count inflation, AI padding on programmatic pages, scaled AI translation, hidden text aimed at AI. After each core or spam update, check manual actions, AI-heavy vs other sections, indexation of new pages, and AI Overview and AI Mode impressions per page (Search Console's generative AI report; clicks and CTR since 2026-12-01).

#### 50. Evidence on AI-written copy: performance, sameness, style imitation, disclosure · SPLIT · AI slop risk: High

Does AI copy perform, does it make everyone sound alike, can it imitate one person's voice, and what happens to trust when readers know or suspect? Studies: 2023-2026, about half preprints, none on a B2B service or SaaS marketing page.

- **Evidence:** real-traffic text tests average out at parity: no significant CTR difference for AI captions on Taboola (Exner et al., Marketing Science) or for human-AI teams' ads on X (Ju & Aral, preprint, 4,932,373 impressions), though those teams' text rated about 0.32 points higher on a 7-point scale and each point raised CTR about 3.5%. AI product descriptions lifted conversion 1.3% (Fang et al., 4.77M consumers). The side contesting "AI ads win" was removed as unverified. Disclosing AI cut CTR by up to 31.5% on visual ads (Ghose et al., working paper). Sameness is the most robust result: 22 LLMs were far more alike than 102 people (Wenger & Kenett, preprint); meta-analysis g = -0.86 on idea diversity (Holzner et al., preprint). 5-shot GPT-4o imitations were attributed to the right author 86.6% of the time for news, 39.4% for blogs, 27.1% for forum posts (Wang et al., Findings of EMNLP 2025). AI labels did not reduce persuasion (Gallegos et al., n=1,601, preprint); a role-by-stage statement helped only indirectly, through process credibility (Le et al., Psychology & Marketing 2026).
- **Do:** I write the voice-heavy sections (hero, about intro, point of view, CTAs); AI drafts the structured ones (FAQ, specs, alt text, meta) from a claim ledger. A marker brief per section (my metaphor, my number, a customer quote); variants from real buyer angles, not "be creative"; an embedding sameness check against 3-5 competitor pages; I select and rewrite. Disclosure: once per site, none or a role-by-stage process note. Lead with outcomes, not "AI-powered": the word lowered emotional trust in Cicek et al. 2024.
- **For PLSoft / Qamera:** [[PLSoft]] is voice- and trust-led, where AI copy is weakest. [[Qamera AI]]: lead with catalogue coverage, time to publish and cost per image; AI ad images beat human ones only when they did not look AI-made (Exner et al.); synthetic images resembling real people fall under Art. 50 deepfake disclosure.
- **Watch / measure:** misciting the wins ("AI copy gets more clicks"), voice drift, per-page badges, stale preprint versions. Track sameness score, verbatim share, tells per 1,000 words, and a blind "which one is ours" test with 5-8 peers.

## 📒 How I'd wire it together

The items compose into one pipeline per page. This is the order I'd run it in:

1. **Once per site: message house, voice guide, proof pack** (#25, #26, #27). Positioning, 3-5 pillars, a proof bank with IDs (base, period, permission), a PL/EN glossary, banned claims, an owner; a voice guide built from 20+ samples per language. Tool: marketingskills product-marketing writes the shared .agents/product-marketing.md, which I check line by line. The Ty / Państwo / impersonal decision goes into that file, because no tool asks (#28).
2. **Brief** (#25, #31, #32). About ten lines: the five social lines plus search intent, arrival context, top 3 objections, 3-5 answerable questions, constraints, and one purpose sentence. No "only we know" line, no page. A twin page gets a per-market brief from one shared fact sheet.
3. **Anchors by hand** (#25, #50). Word wireframe first, then H1, subhead, CTA and one proof line before I see any candidate. The voice-heavy sections (hero, about intro, point of view, CTAs) stay mine.
4. **Grounded draft** (#27, #28, #50). 3-10 sources per page, spans extracted and verified by the substring script. marketingskills copywriting drafts 2-3 candidates per unit in a fresh context with proof IDs and [NEED: ...]; the model takes the structured sections (FAQ, specs, alt text, meta).
5. **Gates** (#25, #27, #28, #30). Claim check in a fresh session (zero ABSENT), copy-editing, substitution test, one de-slop pass per language (humanizer pinned at 3.x with an "add no facts" override; a vetted Polish fork or a manual checklist), claim check again, Marketing /brand-review as a second opinion, the placeholder grep on the rendered HTML, legal and accessibility.
6. **Polish as its own product** (#31). Draft from the Polish brief, MQM-style critique in a separate call, native read-aloud, parity diff; publish the pair together.
7. **Reader test** (#29, #25). Comprehension probe on the server-rendered text in another model family, a blind one-criterion-per-call rubric, then 5-20 real readers decide.
8. **Freeze** (#25, #32). A named person fact-checks body, title, meta description, structured data and alt text and logs it; sign-off log, PR, owner and review date; re-gate on any claim, number, price, CTA or hero change.

The agent that could automate the drafting and approval steps is designed in [[Marketing Agent Research]].

## ☘️ What I'll do on my sites

**[[PLSoft]]**

- The second reviewer becomes a fresh-context critique plus one client or peer and a night's pause (#25)
- The three headline results stay off the pages until each has a base, period, method and permission; anonymised, approved case cards and a reference clause in new contracts unblock the rest (#27)
- marketingskills product-marketing, copywriting and copy-editing in Claude Code, the context file next to the brand files, humanizer pinned at 3.x for English, Marketing /brand-review as a second opinion; skip Jasper and WRITER (#28)
- The voice is the person: decide "I" or "we" honestly, no LinkedIn posts as page exemplars (#26)
- Hero and services pages first, with specifics from 3-5 past engagements, each section through the substitution test (#30)
- I write hero, about intro, point of view and CTAs myself; PLSoft is voice- and trust-led, where AI copy is weakest (#50)
- About 8 twin pages with me as the native reviewer, and a complete English page, since it carries the facts AI assistants read (#31)
- No blog of AI explainers ("what is RAG") and no template "AI for [industry]" pages (#32)

**[[Qamera AI]]**

- Message house next to the Next.js code, "studio-quality" treated as a claim needing substantiation, use-case pages gated one by one, each with its own fact (#25)
- product-marketing.md as the single source for homepage, feature, pricing and comparison pages; cro for sign-up and demo pages; no tool may generate "customer results" images (#28)
- Real customer output with permission is the strongest proof; generated samples never pass as customer results (#27)
- Replace each feature card ("Stunning visuals. Seamless workflow.") with one measured fact (#30)
- Lead with catalogue coverage, time to publish and cost per image, not "AI-powered" (#50)
- Transcreate the 8-12 decision pages; never machine-translate long-tail use-case pages (#31)
- Write IPTC DigitalSourceType trainedAlgorithmicMedia by default, turning a customer duty into a selling point (whether Qamera already does it, and whether an image optimizer strips it, is unchecked); keep programmatic pages from inflating the page count (#32)
- Cut 20 headline variants to 3 with the model, then let real A/B tests decide on sign-up and pricing pages (#29)

## ⚔️ Tensions the research leaves open

- **Which samples to feed a model as exemplars** (open conflict "Voice corpus: which examples to feed a model"). marketingskills picks top performers; the social-post research picks representative ones, and Anthropic advises relevant, diverse examples. #26 suggests representative, same-genre samples, with a page that has conversion data earning exemplar status. A suggestion, not a settlement.
- **LLM judges preferring their own text** (open conflict). Chae et al.: self-preference disappears under blind evaluation; Bruckner et al.: odds ratio 1.26 overall, strongly model-specific. A blind judge from a different model family is the safe procedure either way (#25, #29, #30).
- **humanizer versions** (open conflict). Upstream 4.0.0 tells the model to add "a specific detail you know to be true"; the installed 3.0.0 forbids invention. For client and company copy: pin 3.x or prepend an "add no facts" override (#27, #28, #30).
- **AI-written pages and rankings** (open conflict). Ahrefs 2025 (correlation 0.011) vs Graphite (86% of ranking articles human-written) vs Ahrefs 2026 (heavy-AI pages: lower indexation, fewer impressions). Different detectors and samples, all vendor, all correlational (#32).
- **AI Act Art. 50(2) dates** (open conflict). Law-firm summaries report marking duties from 2026-08-02, and from 2026-12-02 for systems already on the market; the Commission's proposal said 2027-02-02, and the Omnibus's legal status is unconfirmed. Whether Qamera is a "provider" is for counsel. Art. 50(4) rarely reaches a human-reviewed marketing page (#25, #32).
- **Self-contained answer blocks and llms.txt** (open conflicts). Google's May 2026 guide needs no special chunking, schema or llms.txt for its AI features; Bing recommends self-contained answers, GEO vendors still advise them, and #27 itself puts each key result in a plain sentence that stands alone. On llms.txt these items give only Google's side, nothing on ChatGPT or Perplexity.
- **Disclosing AI involvement.** AI labels did not reduce persuasion (Gallegos et al.) and role statements helped indirectly (Le et al.), against a CTR cut of up to 31.5% on disclosed AI visual ads (Ghose et al., working paper). The report's resolution: the content of the disclosure decides. My default is one process note per site, none on heroes (#25, #50).
- **AI vs human performance, one side missing.** #50's conflict lost its counter-side when unverified text was removed, so "plan for parity" reads less contested than the research found it. Vaccaro et al. (no synergy on average) sit against productivity and text-quality gains (Noy & Zhang; Ju & Aral).
- **Polish or English for B2B tech.** CSA's B2B panel preferred its own language; ChatGPT ran English background searches in 88.2% of Polish conversations (Peec AI, vendor). Working resolution: Polish for decision pages, English as the factual base AI assistants read (#31).
- **Can a model learn my voice, and do machines prefer AI style.** Vendor launches say yes; EMNLP 2025 and PersonalBench say few-shot stays short of an individual's style. LLM selectors preferred LLM-written product descriptions (Laurito et al., PNAS 2025), so AI style might gain with machine readers while losing people; untested on website copy (#26, #28).

## 📖 Resources

- Full report (archived): `_raw/processed/2026-12-07_2026-12-07-research-website-copywriting-ai-seo.md`
- Research workspace: `_raw/research-workspaces/website-copywriting-ai-seo/` (one JSON file per item in `results/`, every removal listed in `removed-passages.md`)
- Hub: [[Writing Website Copy — Research Overview]]
