# Deploy kuvasz on Railway

Open-source uptime and SSL monitoring with status pages, API and MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kuvasz)

## About

[kuvasz](https://github.com/kuvasz-uptime/kuvasz) (pronounced "KOO-vos") is an open-source uptime and SSL monitor: HTTP, TCP, ICMP, DNS and push (heartbeat) monitors, SSL certificate expiry checks, public status pages, maintenance windows, incident notes, alerts to Slack, Discord, Telegram, PagerDuty, ntfy and webhooks, a REST API, YAML-as-code and a built-in MCP server for AI assistants. This template deploys the official `kuvaszmonitoring/kuvasz:4.9.0` image with a PostgreSQL database, login enabled and every credential generated. No inputs are needed.

kuvasz is a single JVM service backed by PostgreSQL. On Railway the template runs two services:

- **`kuvasz`**: the web UI, REST API, MCP server and the checkers, behind a public HTTPS domain. Upstream caps the JVM heap at 192 MB (`JAVA_TOOL_OPTIONS`); total memory sits above that and grows with the number of monitors.
- **`Postgres`**: PostgreSQL 18 (Railway's image), reachable only over the private network, with a 5 GB volume. Monitors, check history, status pages and settings live there, so they survive redeploys.

Login is on from the first second. The template generates:

- the admin password (`ADMIN_PASSWORD`, 24 characters, user `admin`);
- a REST API key (`ADMIN_API_KEY`);
- a separate MCP key (`ADMIN_MCP_API_KEY`);
- the JWT signing secret, so web sessions survive restarts.

Anonymous visitors get only the login page, `/api/v2/health`, the status pages you choose to publish, and push-monitor heartbeat URLs (each carries its own secret, so treat those URLs as credentials). The dashboard, the monitor API and MCP need a login or a key.

**First login:** in Railway, open the `kuvasz` service → Variables, copy `ADMIN_PASSWORD`, and sign in at `https://YOUR-DOMAIN` as `admin`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | [RockinPaul/kuvasz_railway_template](https://github.com/RockinPaul/kuvasz_railway_template) (root: /postgres) | Database |
| kuvasz | [RockinPaul/kuvasz_railway_template](https://github.com/RockinPaul/kuvasz_railway_template) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `ADMIN_API_KEY` | kuvasz | (secret) |
| `ADMIN_PASSWORD` | kuvasz | (secret) |
| `ADMIN_MCP_API_KEY` | kuvasz | (secret) |
| `DATABASE_PASSWORD` | kuvasz | (secret) |
| `MICRONAUT_SECURITY_TOKEN_JWT_SIGNATURES_SECRET_GENERATOR_SECRET` | kuvasz | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v2/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/kuvasz)
