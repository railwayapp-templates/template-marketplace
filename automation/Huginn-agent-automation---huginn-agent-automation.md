# Deploy Huginn agent automation on Railway

Huginn web, delayed-job worker and PostgreSQL for self-hosted agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/huginn-agent-automation)

## About

Huginn lets you build agents that watch websites, RSS feeds, APIs and webhooks, then filter, combine and act on what they find: send digests, post to other services, or trigger other agents. This template runs the Rails web app, a separate background worker and PostgreSQL, with a generated administrator and sign-up invitation code.

The template deploys the official Huginn `v2026.11.30` image as two services: the public web app, which migrates the database and creates the first administrator, and a private worker that runs the scheduler and delayed-job queue where agents actually execute. PostgreSQL 18 stores users, agents, events and jobs on a 5,000 MB volume. Rails forces HTTPS, and every agent HTTP request goes through Huginn's bundled Smokescreen egress proxy, so agents can reach the internet but not services on the Railway private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostgreSQL | `postgres:18.7-alpine@sha256:ff64c9e3bdf8e2120107d3559de8db314e8305f7e38c5105903c6295876738ff` | Database |
| Huginn | `ghcr.io/huginn/huginn-single-process:v2026.11.30@sha256:3b338d30276d5a35f9ac94fe0ee3f65d24f045bf8b74a96ac1f4d5a06c55cd8d` | Web service |
| Huginn Worker | `ghcr.io/huginn/huginn-single-process:v2026.11.30@sha256:3b338d30276d5a35f9ac94fe0ee3f65d24f045bf8b74a96ac1f4d5a06c55cd8d` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | PostgreSQL | huginn | Huginn database name. |
| `POSTGRES_USER` | PostgreSQL | (secret) | Huginn database user. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated database password. |
| `PORT` | Huginn | 3000 | Puma listener behind the Railway domain. |
| `DOMAIN` | Huginn | - | Public host used in webhook, feed and email links. |
| `TIMEZONE` | Huginn | UTC | Rails time zone for schedules and timestamps. |
| `FORCE_SSL` | Huginn | true | Redirect HTTP to HTTPS, send HSTS and use secure cookies. |
| `SEED_EMAIL` | Huginn | admin@example.com | Email address of the first administrator. |
| `DATABASE_HOST` | Huginn | - | Private PostgreSQL host. |
| `DATABASE_NAME` | Huginn | huginn | Huginn database name. |
| `DATABASE_PORT` | Huginn | 5432 | PostgreSQL port. |
| `SEED_PASSWORD` | Huginn | (secret) | Generated password of the first administrator. |
| `SEED_USERNAME` | Huginn | (secret) | First administrator created on an empty database. |
| `INVITATION_CODE` | Huginn | - | Generated code a person must enter to sign up. |
| `WEB_CONCURRENCY` | Huginn | 0 | 0 runs Puma in single mode to save memory. |
| `APP_SECRET_TOKEN` | Huginn | (secret) | Generated Rails secret shared with the worker; keeps sessions valid across restarts. |
| `DATABASE_ADAPTER` | Huginn | postgresql | Huginn database driver. |
| `DATABASE_PASSWORD` | Huginn | (secret) | Referenced PostgreSQL password. |
| `DATABASE_USERNAME` | Huginn | (secret) | PostgreSQL user. |
| `RAILS_MAX_THREADS` | Huginn | 4 | Puma threads per process. |
| `ENABLE_SMOKESCREEN` | Huginn | true | Route agent HTTP requests through the bundled egress proxy that refuses private addresses. |
| `DO_NOT_CREATE_DATABASE` | Huginn | true | The PostgreSQL service already creates the database. |
| `DOMAIN` | Huginn Worker | - | Public host used in links that agents emit. |
| `TIMEZONE` | Huginn Worker | UTC | Rails time zone for schedules and timestamps. |
| `FORCE_SSL` | Huginn Worker | true | Build HTTPS links. |
| `WORKER_CMD` | Huginn Worker | bin/threaded.rb | Run the scheduler and delayed-job worker instead of the web server. |
| `DATABASE_HOST` | Huginn Worker | - | Private PostgreSQL host. |
| `DATABASE_NAME` | Huginn Worker | huginn | Huginn database name. |
| `DATABASE_PORT` | Huginn Worker | 5432 | PostgreSQL port. |
| `APP_SECRET_TOKEN` | Huginn Worker | (secret) | Referenced Rails secret from the web service. |
| `DATABASE_ADAPTER` | Huginn Worker | postgresql | Huginn database driver. |
| `DATABASE_PASSWORD` | Huginn Worker | (secret) | Referenced PostgreSQL password. |
| `DATABASE_USERNAME` | Huginn Worker | (secret) | PostgreSQL user. |
| `ENABLE_SMOKESCREEN` | Huginn Worker | true | Route agent HTTP requests through the bundled egress proxy that refuses private addresses. |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/huginn-agent-automation)
