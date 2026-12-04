---
title: "Higgs Audio"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["tool", "ai", "tts", "text-to-speech", "voice-cloning", "voice", "open-weights", "non-commercial"]
type: tool
sources: ["_raw/processed/2026-12-04_higgs-audio.md"]
agent-created: true
summary: "Boson AI's v3 TTS: 102 languages with Polish in the vendor's top tier, zero-shot cloning, open weights under a research and non-commercial licence with a creator grant"
repo: "https://github.com/boson-ai/higgs-audio"
homepage: "https://huggingface.co/bosonai/higgs-audio-v3-tts-4b"
---

# Higgs Audio

🗒️ [Higgs Audio](https://github.com/boson-ai/higgs-audio) is Boson AI's text-to-speech model family. The current v3 (`higgs-audio-v3-tts-4b`) does conversational speech in 100+ languages, zero-shot voice cloning and inline control of emotion, style and prosody. Unrelated to [[Higgsfield]].

> [!warning] Licence
> The v3 model is under the **Boson Higgs TTS 3 Research and Non-Commercial License**, although the GitHub repository shows Apache-2.0. Production use, a hosted API, embedding in a product or resale need a commercial licence. A **Creator Use Grant** lets creators make and monetize podcasts, videos and social posts for free with credit to Boson AI's Higgs Audio.

## Links

### Description

**Quality, as Boson AI measures it:**

- 102 languages with single-digit WER/CER; 85 of them under 5, **Polish among them**
- WER/CER against its v2: SeedTTS 1.11 vs 2.10, CV3 4.41 vs 21.19
- Emergent TTS win-rate: 53.65%, against 43.89% for MOSS-TTS-v1.5 and 43.80% for Fish Audio S2 Pro

WER/CER says whether the words come out right. It does not say whether Polish sounds native. I have not listened to it.

**Speed:** about 1.62 requests per second at concurrency 1 and 14.74 at 16 on one H100. No minimum hardware is stated.

### Download or use

- Hosted: an OpenAI-compatible API at `https://api.boson.ai/v1/audio/speech` with `BOSON_API_KEY`, a free rate-limited public preview
- Self-hosted:

```bash
hf download bosonai/higgs-audio-v3-tts-4b
sgl-omni serve --model-path bosonai/higgs-audio-v3-tts-4b --port 8000
```

## Reasoning for

A candidate for Polish speech with open weights, worth a listening test next to the engines in [[TTS Engines Comparison (Polish)]]. The licence limits it to research and creator content unless I buy a commercial one.

## Alternatives considered

- [[ElevenLabs]] — paid cloud voices
- [[Voicebox]] — local voice studio with several engines
- [[Pocket TTS]] — small CPU model, no Polish

## Resources

- [boson-ai/higgs-audio](https://github.com/boson-ai/higgs-audio)
- [v3 model card](https://huggingface.co/bosonai/higgs-audio-v3-tts-4b)

---
Template: [[templates/tool]]
