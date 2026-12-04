# Open Wearables

- URL: https://github.com/the-momentum/open-wearables
- Fetched: 2026-12-04
- Capture: condensed from the README via WebFetch (summary, not verbatim). Repo metadata from the GitHub API is listed separately below.

## README

"Open-source, self-hosted wearable data layer": one API and one schema for the devices users already wear. Runs in your own cloud account; data goes directly from each provider to your deployment.

Providers:
- Cloud OAuth: Garmin, Oura, Whoop, Polar, Suunto, Strava, Withings, Ultrahuman, SensorBio, Google Health, Fitbit (deprecated).
- On-device via mobile SDKs: Apple Health, Google Health Connect, Samsung Health.
- Upload of full Apple Health XML exports.

Features: unified API and data model (daily summaries, time series, sleep, workouts); connection links, historical backfill, live sync progress; signed outgoing webhooks (off by default); SDKs for iOS, Android, Flutter, React Native; developer portal; configurable retention; optional raw payload storage to S3.

Architecture: FastAPI backend, SvelteKit portal, PostgreSQL, Redis, Celery workers; optional Svix, S3, Flower, OpenTelemetry, Sentry. Single organization, self-contained auth.

Setup: clone, `make init`, `docker compose up -d`. Portal on port 3000, Swagger on 8000. Set `ADMIN_PASSWORD` before first start; `ENVIRONMENT=production` and pinned images for internet-facing servers.

MCP: built-in server for clients such as Claude Desktop and Cursor. Tools: `get_users`, `get_activity_summary`, `get_sleep_summary`, `get_workout_events`, `get_timeseries`, `get_menstrual_cycles`. Records fetched through MCP go to the model provider behind the client. A paid AI Insights tier is offered, and commercial Pro / Enterprise tiers.

Telemetry: daily anonymous usage ping on by default; disable with `TELEMETRY_ENABLED=false` or `DO_NOT_TRACK=1`.

License: MIT.

## Repo metadata

Source: https://api.github.com/repos/the-momentum/open-wearables, fetched 2026-12-04.

- 2852 stars, not archived, last commit 2026-12-03, MIT.
