---
title: "Open Wearables"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["tool", "health", "wearables", "self-hosted", "api", "mcp", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-04_open-wearables.md"]
agent-created: true
summary: "the-momentum/open-wearables (MIT) — self-hosted data layer for wearables: one API and schema for Garmin, Oura, Whoop, Apple Health and others, with an MCP server"
repo: "https://github.com/the-momentum/open-wearables"
---

# Open Wearables

🗒️ [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) is a self-hosted platform that collects data from wearables and health apps into one schema behind one REST API. Data goes from each provider straight to your own deployment. MIT; about 2.9K stars, last commit 2026-12-03 (checked 2026-12-04).

## Links

### Description

🧩 **Sources:**

- cloud OAuth: Garmin, Oura, Whoop, Polar, Suunto, Strava, Withings, Ultrahuman, SensorBio, Google Health, Fitbit (deprecated)
- on the phone through SDKs: Apple Health, Google Health Connect, Samsung Health
- upload of a full Apple Health XML export

**Features:** daily summaries, time series, sleep and workouts in one model; historical backfill with live progress; signed outgoing webhooks (off by default); SDKs for iOS, Android, Flutter, React Native; a developer portal; data retention settings.

**Stack:** FastAPI, SvelteKit, PostgreSQL, Redis, Celery.

**MCP:** a built-in server lets an assistant query summaries, sleep, workouts, time series and menstrual cycles. Pro, Enterprise and a paid AI Insights tier are offered as well.

> [!warning] Privacy
> Records fetched through MCP go to the model provider behind the client, so self-hosting alone does not keep them private. A daily anonymous usage ping is on by default: `TELEMETRY_ENABLED=false` or `DO_NOT_TRACK=1` turns it off.

### Download or use

```bash
git clone https://github.com/the-momentum/open-wearables
cd open-wearables
make init
docker compose up -d
```

Portal on port 3000, Swagger on port 8000. Set `ADMIN_PASSWORD` before the first start, and `ENVIRONMENT=production` with pinned images for anything reachable from the internet.

## Reasoning for

A way to keep my own health data from several devices in one place that I control, instead of in each vendor's app. I have not set it up.

## Alternatives considered

- Each vendor's own app and API — no hosting, but separate schemas and data kept by the vendor

## Resources

- [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables)
- [[OpenMed]] — the local-first approach to medical text
- [[Docker]] — runs the stack

---
Template: [[templates/tool]]
