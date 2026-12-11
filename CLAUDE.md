# Whydah-StatisticsDashboard

## Purpose
Dashboard web application providing insights into user activities for a running Whydah installation. Visualizes user counts, application counts, login frequency, new user registrations, and session statistics.

## Tech Stack
- Language: Java 21
- Backend framework: Helidon 2.6 (SE WebServer)
- Frontend: Nuxt 4 + Vuex 4 SPA, embedded (not a separately deployed service)
- Build: Maven — `frontend-maven-plugin` builds the Nuxt SPA as part of `mvn clean install` (installs Node, runs `npm run generate`, outputs to `dist/`); there is no separate frontend deploy step
- Key dependencies: Whydah SDKs, Helidon, nuxt-highcharts

## Architecture
Standalone web application that connects to a Whydah installation and presents usage analytics through a visual dashboard. Tracks metrics including total users, total applications, new users per day (by source application), logins per day, deleted users, and session access patterns. Configurable via `environment_config.json`.

- **Read-only / non-authoritative**: this app reads from Whydah's StatisticsService, UIB (UserAdminService) and STS (SecurityTokenService) health endpoints to compute its stats. It never writes session or user state back to Whydah — it is a consumer, not a participant, in the Whydah SSO/session lifecycle.
- **Auth gate is bespoke, not Whydah SSO**: `/status` and `/env` (and their `/api/` aliases) are protected by a simple `accessToken` check — a query-param or `Referer`-header match, not a Whydah SSO/token flow. An empty configured token means the gate is open (no auth). See `whydah-statisticsdashboard-accesstoken-auth` skill for the exact case-sensitivity and 404-vs-401 quirks.
- **State is file-persisted, not a database**: `data/dailyStatusMap.json` (daily/hourly rollup stats) and the Slack alarm/warning logs + state under `logs/` are plain files written relative to the process's CWD. This matters for container deployments — these paths need a volume mount (or state is lost on restart/redeploy), and there is no DB to point at instead.

## Broader Whydah context
This repo is one piece of the Whydah IAM platform. For context beyond this dashboard (the StatisticsService it polls, the UIB/STS it reads health data from, the overall Whydah architecture), see `whydah-support-services` and `cantara-whydah`.

## Skills
See `.claude/skills/` for 12 topic-specific skills covering this repo's real gotchas in depth (accessToken auth, environment/branding, the frontend build pipeline, Helidon routing/statics, the Netty CVE pin + release process, the Nuxt/Vuex SPA internals, persistence/restart behavior, polling/rollup, session dedup/caching, Slack alerting, timezone/date-key handling, and the upstream StatisticsService/UIB/STS field contract). Load the matching skill before touching the area it covers rather than re-deriving this from scratch.

## Development
```bash
# Build (includes frontend build via frontend-maven-plugin)
mvn clean install

# Run
java -jar target/Whydah-StatisticsDashboard-*.jar
```

## Domain Context
Whydah IAM analytics and reporting. Provides operational visibility into user activity patterns, application usage, and authentication trends across a Whydah deployment.

## KCP manifest
`knowledge.yaml` in this repo is self-maintained per-repo (not wiki-hosted the way `llms.txt` implies — that file's wiki-hosted-manifest pointer is stale/aspirational, not how this repo actually works). It was last refreshed with `version: 2.31.71-SNAPSHOT`, matching `pom.xml` at the time of refresh — but nothing keeps the two in sync automatically (`maven-release-plugin` never touches `knowledge.yaml`), so treat the `version` field as approximate and check `pom.xml` for the real one.
