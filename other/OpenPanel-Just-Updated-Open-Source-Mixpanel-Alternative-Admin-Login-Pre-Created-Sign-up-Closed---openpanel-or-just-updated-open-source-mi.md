# Deploy OpenPanel | (Just Updated) Open-Source Mixpanel Alternative, Admin Login Pre-Created, Sign-up Closed on Railway

OpenPanel web and product analytics, Mixpanel alternative, login included

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openpanel-or-just-updated-open-source-mi)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the owner login, every secret and the three databases' credentials are generated, the first account is created before the site is reachable, and nobody else can register. OpenPanel is an open-source web and product analytics platform with funnels, retention, a live view and an event API, a self-hosted alternative to Mixpanel and Google Analytics.

This template runs six services: **openpanel**, the official `lindesvard/openpanel-api` image (release 2.3.0) pinned by digest through a thin wrapper, which owns the one public domain on port 8080 with an HTTP healthcheck at `/api/healthcheck`; **dashboard**, the stock OpenPanel dashboard; **worker**, the stock background worker; **database**, PostgreSQL 17 with a volume at `/var/lib/postgresql`; **cache**, Redis with a volume at `/data`; and **clickhouse**, ClickHouse 25.10 with a volume at `/var/lib/clickhouse`, where the events live.

**What the wrapper fixes.** Stock OpenPanel makes whoever reaches the sign-up form first the owner, and it is three separate web services that a visitor reaches on different addresses. The wrapper runs the database migrations, creates the owner account from `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the public port opens, keeps registration closed afterwards, and serves one public port: `/api` goes to the API, everything else to the dashboard over the private network, the same split upstream's own Caddy file makes. The deploy is signed up for and closed to strangers before the first healthcheck turns green. Redeploys keep the owner, the projects and the events.

**Using it.** Open your domain, sign in with the owner e-mail and password, and create a project; the dashboard shows the client id and secret to put in an OpenPanel SDK. An agent can do the same through the API as below. Send events to `POST /api/track` with the `openpanel-client-id` and `openpanel-client-secret` headers. E-mail (invites, the weekly digest) and OAuth sign-in are not configured; set their variables on the `openpanel` service if you need them.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `openpanel` service)
- Private URL: `http://openpanel.railway.internal:3000` (the API; the dashboard answers on `http://dashboard.railway.internal:8080`)
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `openpanel` service (plain text); the event client id and secret are created after sign-in
- Auth: `POST /api/trpc/auth.signInEmail` with a JSON body of email and password wrapped in a `json` object sets a session cookie; `POST /api/trpc/onboarding.project` with that cookie creates a project and returns a write client id and secret, sent as the `openpanel-client-id` and `openpanel-client-secret` headers on `POST /api/track`, which answers 401 without them
- Health: `GET /api/healthcheck` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dashboard | `lindesvard/openpanel-dashboard:2.3.0@sha256:b773cf864454a0ec89b2a133b48bf06202880ed650a75cc2f1f5c87aaed1cffa` | Worker |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| clickhouse | `clickhouse/clickhouse-server:25.10.2.65@sha256:e019438e1e0539b0d1ce8380b628f1c06c5a0e641f368fc746acf4a8cf48d2f2` | Database |
| openpanel | `ghcr.io/bon5co/openpanel-railway:2.3.0@sha256:debc998a994f73c4598ad7a8cfbf94cc644fe098c8b6eda87ba830fbc029adde` | Web service |
| worker | `lindesvard/openpanel-worker:2.3.0@sha256:b22e247fb6980b820c1a954d0e3d2fe88b3edf40a58aa53329467af239538e80` | Worker |
| database | `postgres:17@sha256:b60e90042aa6b8dbecd58e224b3e36114dbf8ad754465264c2476ad58a86e45c` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `COOKIE_SECRET` | dashboard | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |
| `CLICKHOUSE_USER` | clickhouse | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |
| `COOKIE_SECRET` | openpanel | (secret) |
| `ADMIN_PASSWORD` | openpanel | (secret) |
| `COOKIE_SECRET` | worker | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found && chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'rm -rf /var/lib/clickhouse/lost+found && CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT=1 exec /entrypoint.sh'`
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/api/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'sleep 60; NODE_ENV=production SELF_HOSTED=true exec node dist/index.js'`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/openpanel-or-just-updated-open-source-mi)
