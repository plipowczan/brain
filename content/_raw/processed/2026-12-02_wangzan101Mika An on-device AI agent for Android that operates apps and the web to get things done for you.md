---
title: "wangzan101/Mika: An on-device AI agent for Android that operates apps and the web to get things done for you."
source: "https://github.com/wangzan101/mika"
author:
published:
created: 2026-12-01
description:
tags:
  - "clippings"
---
[![[2c4fc30d3de143dcadaeb5ca445623e7_MD5.png]]](https://github.com/wangzan101/Mika/blob/main/docs/media/logo.png)

## Mika

**The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background.**

It operates apps, browses the web, runs code, makes images and videos, answers and places calls, and reads and writes your phone's data. It works on a hidden background screen, so you keep using your phone as usual.

<sub>Open source and free · No server · No root</sub>

[![[8e7d200c8d9146b85c3c11fd68b8a4c5_MD5.webp]]](https://github.com/wangzan101/Mika/blob/main/docs/media/readme/hero.webp)

English · [简体中文](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.zh-CN.md) · [繁體中文](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.zh-Hant.md) · [日本語](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.ja.md) · [한국어](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.ko.md) · [Español](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.es.md) · [Türkçe](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.tr.md) · [Tiếng Việt](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.vi.md) · [Português](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.pt.md) · [Русский](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.ru.md) · [Bahasa Indonesia](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.id.md) · [العربية](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.ar.md) · [فارسی](https://github.com/wangzan101/Mika/blob/main/docs/readme/README.fa.md)

| 📱<br>**Leaves your screen alone**<br><sub>Works on a separate background screen while you use your phone</sub> | 🧩<br>**Works with any app**<br><sub>Reads the screen and finds buttons like a person, no per-app integration</sub> | 📲<br>**Install and go**<br><sub>One APK: no root, no computer kept plugged in</sub> | 🔒<br>**Your data stays on your phone**<br><sub>No Mika server; it talks only to the model you pick</sub> | 🧠<br>**Gets better with use**<br><sub>Remembers your preferences and turns finished tasks into skills</sub> |
| --- | --- | --- | --- | --- |

## What it can do for you

Just say it. Everything below is a real screen recording or screenshot from a test phone.

<sub>Several demos use apps popular in China: WeChat is the main messaging app there, Meituan is for food delivery, and Xiaohongshu (RED) and Dianping are for finding places to go. Mika isn&#39;t tied to them; it works with any app or website on your phone.</sub>

<table><tbody><tr><th colspan="2" align="center">📱 Operate any app</th><th align="center">🌐 Browse the web</th></tr><tr><td align="center" width="33%"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/app-capsule-order.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/app-capsule-order.webp" width="220"></a><br><b>&#34;Order the same takeout as last time on Meituan&#34;</b><br><sub>Said from the capsule while a video plays; it stops before checkout for your OK</sub></td><td align="center" width="33%"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/app-ask-screen-save.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/app-ask-screen-save.webp" width="220"></a><br><b>&#34;Save the top three on Dianping&#34;</b><br><sub>&#34;Ask about this screen&#34; on a Xiaohongshu list; it finds and saves each one</sub></td><td align="center" width="33%"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/web-compare-phones.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/web-compare-phones.webp" width="220"></a><br><b>&#34;Compare the iPhone 17 Pro and Xiaomi 17 Pro in a table&#34;</b><br><sub>Reads official sites and reviews in the background browser; sources included</sub></td></tr><tr><th colspan="2" align="center">🧮 Files and computing</th><th align="center">🎨 Images and videos</th></tr><tr><td align="center"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/files-bill-chart.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/files-bill-chart.webp" width="220"></a><br><b>&#34;Where did my money go last month? Draw a chart&#34;</b><br><sub>Runs Python on the phone and replies with a chart and takeaways</sub></td><td align="center"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/files-receipts-pdf.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/files-receipts-pdf.webp" width="220"></a><br><b>&#34;Put this month&#39;s receipt photos into one PDF&#34;</b><br><sub>Picks the receipts from the gallery and sends the PDF to the chat</sub></td><td align="center"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/gen-poster.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/gen-poster.webp" width="220"></a><br><b>&#34;Make a poster for this weekend&#39;s book club&#34;</b><br><sub>Plus an A4 PDF ready to print</sub></td></tr><tr><th align="center">📞 Answer and place calls</th><th align="center">🗂️ Phone data</th><th align="center">⏰ Automation</th></tr><tr><td align="center"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/phone-auto-answer.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/phone-auto-answer.webp" width="220"></a><br><b>It answers calls for you and makes calls to get things done</b><br><sub>You get a summary and to-dos after hang-up</sub></td><td align="center"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/data-app-usage.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/data-app-usage.webp" width="220"></a><br><b>&#34;Which apps did I use most in the last 7 days?&#34;</b><br><sub>No app opened, ranked in seconds</sub></td><td align="center"><a href="https://github.com/wangzan101/Mika/blob/main/docs/media/readme/auto-daily-issues.webp"><img src="https://github.com/wangzan101/Mika/raw/main/docs/media/readme/auto-daily-issues.webp" width="220"></a><br><b>&#34;Every day at 8, check new issues and rank the bugs&#34;</b><br><sub>Sets up a scheduled task that runs on time</sub></td></tr></tbody></table>

You can also say:

- **Apps**: "Sum up what the group chatted about today"; set Mika as the default digital assistant and long-press the power button to call it with the current screen <sub>(works with any app, no root, no per-app integration; logins, verification codes and payments are handed to you)</sub>
- **Web**: "See what people say about these earbuds and sum up the pros and cons", "Download this paper's PDF and translate it into Chinese" <sub>(a built-in desktop-class browser that stays signed in, downloads and uploads)</sub>
- **Files**: "Transcribe this recording and turn it into meeting notes", "Combine the tables in these screenshots into one Excel sheet" <sub>(each conversation has a Linux sandbox that runs Python, Node and shell)</sub>
- **Create**: send a photo, "change the background to a beach"; "make a 5-second video from this photo" <sub>(images with OpenAI or Gemini, videos with Volcengine Ark Seedance, all on your own key)</sub>
- **Calls**: "Call the repairman and ask what time he can come fix the AC tomorrow"; after a call, draft a follow-up message <sub>(real-time voice with OpenAI Realtime or Volcengine Ark Doubao)</sub>
- **Phone data**: "Move tomorrow's meeting to 4 and text everyone invited", "What was that verification code just now?", "Turn on Do Not Disturb and turn it off at 7 tomorrow" <sub>(asks you before deleting or texting)</sub>
- **Automation**: "Do my daily check-ins in these shopping apps, and every day at 8 from now on", "Tell me when this drops by more than $50"

## Call it from anywhere

| [![[07293ab81a2aa267224f327e273b5395_MD5.webp]]](https://github.com/wangzan101/Mika/blob/main/docs/media/readme/remote-wechat.webp)<br>**Out and about? Send one line in WeChat**<br><sub>Results come back to WeChat; Feishu works too</sub> | [![[5ebbe3edb25e5a69d54140ec0f4ee9d5_MD5.webp]]](https://github.com/wangzan101/Mika/blob/main/docs/media/readme/remote-computer.webp)<br>**AI agents on your computer can hand it tasks**<br><sub>One sentence in Claude Code or Codex and it gets done on the phone (<a href="https://github.com/wangzan101/Mika/blob/main/docs/computer.en.md">use Mika from a computer</a>)</sub> |
| --- | --- |

| From | How |
| --- | --- |
| **Floating capsule** | In any app, tap the capsule and pick **Ask about this screen** to send it what you're looking at: "how should I reply?", "save these places"; you can also type or speak |
| **Long-press power** | Once Mika is the default digital assistant, long-press to call it with the current screen attached |
| **Phone calls** | Answers and places calls for you, then writes up a summary and follow-up messages |

## Get started in three steps

1. **Install**: download the APK from [Releases](https://github.com/wangzan101/Mika/releases/latest).
2. **Connect a model**: in Settings › Model, enter an API key, or just sign in with a ChatGPT, xAI or OpenRouter account ([models and sign-in](https://github.com/wangzan101/Mika/blob/main/docs/models.en.md)). Models are billed at the provider's prices; Mika itself is free.
3. **To operate phone apps**: follow the "Set up phone control" wizard in Settings and pair wireless debugging on the phone once ([setup guide](https://github.com/wangzan101/Mika/blob/main/docs/setup-guide.en.md)). Skip this if you only want chat, web and files.

Then try saying: "Set alarms for 9:40 and 10:00 tomorrow morning".

> 💡 Have a computer handy? Send this to the AI agent on it and it will set everything up for you:  
> `Follow https://github.com/wangzan101/Mika/blob/main/docs/install-with-agent.en.md to install Mika on the Android phone connected over USB.`

## And more

| [![[19b279b4decfadf9262a2289ff46c46c_MD5.webp]]](https://github.com/wangzan101/Mika/blob/main/docs/media/readme/skip-splash-ad.webp)<br><sub>Splash ads, skipped in a blink</sub> | [![[04f9045ae0a4bb863b490d9b8e5911dd_MD5.webp]]](https://github.com/wangzan101/Mika/blob/main/docs/media/readme/ask-screen-reply.webp)<br><sub>Ask about this screen: &#34;how should I reply?&#34;</sub> | [![[e2832bcd1081cc30136ed35a5437f271_MD5.webp]]](https://github.com/wangzan101/Mika/blob/main/docs/media/readme/teach-skill.webp)<br><sub>Show it once and it learns</sub> | [![[51196564f5489b4575e07b5ce67e7a39_MD5.webp]]](https://github.com/wangzan101/Mika/blob/main/docs/media/readme/memory-preference.webp)<br><sub>Say it once, remembered for good</sub> |
| --- | --- | --- | --- |

- **Talk while it works**: add, correct or stop at any time while a task runs; after a stop, say "continue" and it picks up where it left off.
- **Saved and multi-step tasks**: save things you say often as templates with blanks; chain several steps and it does them in order.
- **Hold to talk**: the phone's built-in recognition, a dozen-plus speech providers, or an offline voice pack.
- **Extensions**: MCP servers (Notion, GitHub and more, with guided setup) and plugins; a Feishu bot ([Feishu](https://github.com/wangzan101/Mika/blob/main/docs/feishu.en.md)).
- **See every step**: replay what it tapped and typed at each step; token usage by day and by provider.

By default Mika runs in **Ask mode**: it checks with you only before spending money (placing orders, paying) and just does everything else. You can switch to **Autonomous mode** instead ([Ask and Autonomous](https://github.com/wangzan101/Mika/blob/main/docs/modes.en.md)). For the details of each feature, see [features in detail](https://github.com/wangzan101/Mika/blob/main/docs/features.en.md).

Apps and websites with built-in usage knowledge (anything not listed still works)

The names are shown as they appear in the knowledge files.

| Category | Built in |
| --- | --- |
| **Apps** | 阿里巴巴, 支付宝, Amazon, Android 设置, 百度, 百家号, 哔哩哔哩, BOSS直聘, ChatGPT, Chrome, 得到, 大众点评, Discord, 抖音, 飞书, GitHub, Gmail, Google Calendar, Google Maps, Instagram, 京东, 即刻, 快手, 领英, 美团, 美团外卖, Netflix, 拼多多, QQ, QQ邮箱, QQ音乐, Reddit, Slack, Spotify, 淘宝, Telegram, TikTok, 今日头条, Uber, Uber Eats, 微信, 微博, WhatsApp, X, 闲鱼, 小黑盒, 小红书, YouTube, 知乎 |
| **Websites** | 铁路12306, 1688, Amazon, 百度搜索, 哔哩哔哩, Google Calendar, 携程旅行, 大众点评, 豆瓣, 抖音, GitHub, Instagram, 京东, Gmail, Google Maps, 美团, 淘宝网, Telegram, 百度贴吧, 百度热搜, 微博, 搜狗微信, WhatsApp, 小红书, 小宇宙, QQ音乐, YouTube, 知乎, BOSS直聘 |
| **How-to skills** | App 自带函数, 改 Mika 自己的设置, 把内容整理成文字, 处理 PDF 文档, 查清一件事, 消息与邮件, 写技能 |

Supported model providers

Presets for DeepSeek, 通义千问, Kimi, 智谱, 智谱 Coding Plan, 硅基流动, 火山方舟, MiniMax, 阶跃星辰, 腾讯混元, 百度千帆, OpenRouter, OpenDesign Go, OpenCode Go, Anthropic, Gemini, OpenAI, xAI, Mistral, Groq, Cloudflare Workers AI, Ollama, LM Studio and more; for any other provider pick Custom (自定义), which takes any OpenAI-compatible, Anthropic, Gemini or OpenAI Responses endpoint.

You can also skip the key and sign in with a ChatGPT (Plus / Pro), xAI / Grok or OpenRouter account. Steps for adding a model, and what to know about each sign-in, are in [models and sign-in](https://github.com/wangzan101/Mika/blob/main/docs/models.en.md).

## Which phones

Chat, web and files work from Android 10; operating apps needs Android 12, and **Android 14+ is recommended**. Not sure your phone is up to it? Run Settings › Recovery & repair › **Compatibility self-check**: it takes about a minute, and you can [send us the results](https://github.com/wangzan101/Mika/issues/new?template=device-report.yml) in one tap.

Detailed requirements

|  | Requirement |
| --- | --- |
| Chat, web, files | Android 10 or later |
| Operating phone apps | Android 12 or later; **Android 14+ recommended** (the background screen has its own focus, so it doesn't get in the way of your typing on the main screen, and tasks from different conversations can run at the same time) |
| Linux sandbox | arm64 devices |
| AI calls | Depends on the phone's call audio; on a few models the other side can't hear the AI |

- **There is no Mika server**: what you say and what's on your screen go only to the model provider you set up; API keys and memories are stored encrypted on the phone, conversations and run records stay on the device, and update checks only contact GitHub.
- Memory keeps only preferences and ways of doing things you've clearly told it, and you can view, edit or delete them; passwords, verification codes and card numbers are never kept.
- Operating third-party apps and websites automatically may break their terms of service, so use your own judgment. For anything important, use Ask mode and check the results ([disclaimer](https://github.com/wangzan101/Mika/blob/main/docs/disclaimer.en.md)).
**FAQ**

**Wireless debugging turned itself off?** Android turns it off when you change Wi-Fi or restart. With your permission, Mika turns it back on by itself; if it still can't connect, go back to "Set up phone control" and pair again.

**Can't find wireless debugging on my phone?** Some phone systems leave it out. You can start the phone helper from a computer over USB instead; see the [setup guide](https://github.com/wangzan101/Mika/blob/main/docs/setup-guide.en.md).

**Some screens can't be read or captured?** Pages like payments and password entry block screenshots, so Mika asks you to take over there.

**Can I use a model running on my own computer?** Yes: pick "Custom" as the provider and enter its address on your local network.

**Is the app in English?** Yes. The app UI comes in English, Arabic, Persian, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, Portuguese, Russian, Indonesian, Turkish and Vietnamese, follows your system language, and can be switched in Settings › Language. The built-in app and website knowledge is written in Chinese, but that doesn't limit you: the model reads it fine, and you can talk to Mika in English.

**Where do updates come from?** Only from this repository's [Releases](https://github.com/wangzan101/Mika/releases); you can also upgrade in the app from About › Check for updates.

More answers are in the [FAQ](https://github.com/wangzan101/Mika/blob/main/docs/faq.en.md).

## How it works

The phone helper is started over wireless debugging (pair once) and opens apps on a separate virtual screen; Mika reads the UI structure, looks at a screenshot when that isn't enough, and decides what to tap next. The full design is in the [architecture notes](https://github.com/wangzan101/Mika/blob/main/docs/dev/architecture.md).

Diagram

```
flowchart LR
    you["What you say"] --> mika["Mika<br/>(on your phone)"]
    mika <--> model["Model provider you pick"]
    mika --> screen["Background screen<br/>phone helper + accessibility"] --> apps["Apps on the phone"]
    mika --> web["Built-in browser"] --> sites["Websites"]
    mika --> data["Phone data<br/>SMS, calendar, contacts…"]
    mika --> box["Linux sandbox"]
    mika --> call["Calls<br/>real-time voice"]
```

## Community & contributing

- **Docs**: all docs and a suggested reading order are in the [docs index](https://github.com/wangzan101/Mika/blob/main/docs/README.en.md)
- **Community**: join the [X group chat](https://x.com/i/chat/group_join/g2116926829198246025/48B52j5svL); to reach the author on WeChat, scan the QR code in the app under About › Contact the author (mention Mika in your request)
- **Follow the author**: X [@wangzan101](https://x.com/wangzan101)
- **Report a problem**: [open an issue](https://github.com/wangzan101/Mika/issues/new/choose); About › Send feedback in the app can attach diagnostics
- **Contribute**: the easiest start is adding usage knowledge for an app or website (plain text, no code needed); code contributions are welcome too, see the [contributing guide](https://github.com/wangzan101/Mika/blob/main/.github/CONTRIBUTING.md)

⭐ If Mika saves you time, give it a star — it helps more people find it.

## Star History

[

![[b9256c0d6678e80b09693ca945298df2_MD5.svg]]

](https://star-history.com/#wangzan101/Mika&Date)

## Contributors

Thanks to everyone who has helped build Mika:

[![[4421800b7055be42a17792711bd52191_MD5.svg]]](https://github.com/wangzan101/Mika/graphs/contributors)

## License

[Apache-2.0](https://github.com/wangzan101/Mika/blob/main/LICENSE) · [NOTICE](https://github.com/wangzan101/Mika/blob/main/NOTICE) · [Third-party components](https://github.com/wangzan101/Mika/blob/main/licenses/THIRD_PARTY_NOTICES.md)