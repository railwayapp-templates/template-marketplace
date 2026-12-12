# Deploy Vikunja on Railway

Self-host Vikunja to-do and project manager with kanban and Gantt

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vikunja-1)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/vikunja-1?utm_campaign=vikunja)

![Vikunja kanban view](https://raw.githubusercontent.com/INAPP-Mobile/vikunja/main/assets/vikunja-screenshot.png)

Vikunja is the open-source to-do and project manager — a self-hosted Todoist/Trello alternative with list, kanban, Gantt, table and calendar views over the same tasks, plus subtasks, labels, reminders, attachments, CalDAV sync and a full REST API. This template seeds your admin account on first boot with registration closed, so there is no open signup form and no default password to dig out of logs.

What gets deployed:

- **One service** — the official Vikunja v2.8.0 binary, pinned by digest, listening on Railway's injected port.
- **One volume** — SQLite database and task attachments at `/data`.
- **Seeded admin** — sign in as `admin` with the generated password; registration stays closed until you open it.
- **Private by default** — upstream Sentry error reporting is baked off; nothing phones home.

Vikunja runs as a single always-on service: one static Go binary serves the web UI, the REST API and CalDAV, and runs reminders and cleanup in-process. All state — projects, tasks, attachments, users — lives in a SQLite database and files directory on the persistent volume, which keeps the deployment cheap: no separate database, cache or queue service to run.

The wrapper derives the listen port and public URL from the live Railway environment on every boot, runs migrations automatically, and seeds the admin account once from the generated password. Open registration later with one variable if you want teammates to sign themselves up.

| Setting | Value |
| --- | --- |
| Runtime | Official `vikunja/vikunja` v2.8.0 binary, digest-pinned |
| Plan | Smallest Railway plan is enough |
| Port | Railway's injected `PORT`, derived at boot |
| Persistence | Volume at `/data` (SQLite + attachments) |
| Healthcheck | `/health`, upstream's unauthenticated health endpoint |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vikunja | [INAPP-Mobile/vikunja](https://github.com/INAPP-Mobile/vikunja) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |
| `VIKUNJA_SERVICE_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/vikunja-1)
