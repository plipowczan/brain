# Higgs Audio (Boson AI)

- URL: https://github.com/boson-ai/higgs-audio/tree/main
- Fetched: 2026-12-04
- Capture: condensed from the repo README via WebFetch, plus the v3 model card and GitHub metadata, each listed under its own URL. All quality figures are Boson AI's own.

## Repo README

- Current release: Higgs Audio v3, model `bosonai/higgs-audio-v3-tts-4b`; the README says it is standalone and does not depend on the code in the repo. v2 / v2.5 documentation is in README_V2.md.
- Conversational TTS, 100+ languages, zero-shot voice cloning, inline emotion, style and prosody control.
- Hosted OpenAI-compatible API (`https://api.boson.ai/v1/audio/speech`, model `higgs-audio-v3-tts`, `BOSON_API_KEY`), free rate-limited public preview.
- Self-host: `hf download bosonai/higgs-audio-v3-tts-4b`, then `sgl-omni serve --model-path bosonai/higgs-audio-v3-tts-4b --port 8000` (SGLang-Omni recommended, `HF_TOKEN` needed).
- v3 is under a research and non-commercial licence; production or revenue-generating use needs a commercial licence. The repo sidebar shows Apache-2.0. Code in `boson_multimodal/audio_processing/` is derived from xcodec with its own licence.

## Model card

Source: https://huggingface.co/bosonai/higgs-audio-v3-tts-4b (raw README.md), fetched 2026-12-04.

- Licence: Boson Higgs TTS 3 Research and Non-Commercial License. Production, hosted APIs, embedding in a product or service, or reselling need a separate commercial licence.
- Creator Use Grant: digital creators may make and monetize podcasts, videos and social posts for free, with attribution to Boson AI's Higgs Audio. It does not cover hosting the model as a service or reselling it. AI audio must be disclosed where required; no non-consensual cloning.
- 102 languages with single-digit WER/CER: 85 in the "under 5, production-quality" tier, 17 in the 5 to 10 tier. Polish is listed in the top tier.
- WER/CER (lower is better), Higgs TTS 3 vs v2: SeedTTS 1.11 vs 2.10; CV3 4.41 vs 21.19; MiniMax-Multilingual 2.74 vs 49.86; Higgs-Multilingual 3.61 vs 52.24.
- Emergent TTS win-rate: Higgs TTS 3 53.65%, MOSS-TTS-v1.5 43.89%, Fish Audio S2 Pro 43.80%.
- Throughput on one H100 (bf16): about 1.62 req/s at concurrency 1, 14.74 at 16. No minimum hardware stated.
- About 4B autoregressive decoder backbone.

## Repo metadata

Source: https://api.github.com/repos/boson-ai/higgs-audio, fetched 2026-12-04.

- 8399 stars, not archived, last commit 2026-06-05, GitHub reports Apache-2.0.
