# Deploy OneUptime | (Just Updated) Open-Source Datadog and Pingdom Alternative, Admin Login Pre-Created, Sign-up Closed on Railway

OneUptime uptime monitoring, status page, incidents, on-call and OTLP logs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/oneuptime-or-just-updated-open-source-da)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the owner login, every secret and the three databases' credentials are generated, the first account is created before the site is reachable, and sign-up is switched off afterwards. OneUptime is an open-source observability platform with uptime monitoring, status pages, incident management, on-call, logs, traces, metrics and an OpenTelemetry (OTLP) ingest endpoint, a self-hosted alternative to Datadog, Pingdom and StatusPage.

This template runs five services: **oneuptime**, the official `oneuptime/app` image (release 17.1.0) pinned by digest through a thin wrapper, which owns the one public domain on port 8080 with an HTTP healthcheck at `/status/ready`; **probe**, the stock OneUptime probe that runs the uptime checks; **database**, PostgreSQL 15 with a volume at `/var/lib/postgresql`; **cache**, Valkey with a volume at `/data`; and **clickhouse**, ClickHouse set up as a single node with a volume at `/var/lib/clickhouse`, where logs, traces and metrics live.

**What the wrapper fixes.** Stock OneUptime makes whoever reaches the sign-up form first the Master Admin, and its sign-up switch lives in a database row that the dashboard flips by hand. The wrapper runs the database migrations, creates the owner account from `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the public port opens, turns sign-up off in the database, and only then lets traffic in through a small proxy on the injected `PORT`. A stranger who reaches the domain finds the account taken and registration closed. Redeploys keep the owner, the projects and the monitors.

**Using it.** Open your domain and sign in with the owner e-mail and password, then create a project; the probe in this template is already registered, so a monitor you add (a website, an API, a port) starts reporting at once. Applications send OpenTelemetry data to `https://YOUR_DOMAIN/otlp` with a project telemetry key made in the dashboard. An agent can create projects through the API as below. E-mail (invites, alerts by mail), SMS and OAuth sign-in are not configured; set their variables on the `oneuptime` service if you need them.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `oneuptime` service)
- Private URL: `http://oneuptime.railway.internal:3002` (the app itself, without the sign-up guard; the public port 8080 is the guarded front door)
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `oneuptime` service (plain text)
- Auth: `POST /api/identity/login` with a JSON body of the e-mail and password wrapped in a `data` object sets the session cookies; send them on every API call, and API routes answer 401 without them
- Health: `GET /status/ready` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| clickhouse | `ghcr.io/bon5co/oneuptime-clickhouse-railway:17.1.0@sha256:41632be7dc2513b6dcc75905a1c4f1dce39172ea5d5a521194fdf50b3ed0adfd` | Database |
| probe | `oneuptime/probe:17.1.0@sha256:ea78985844551a21b58dfe8e11a9c1f962b5d4f135e30e032cd3c970d51a97b3` | Worker |
| cache | `valkey/valkey:9.1-alpine@sha256:56729e68bdda139cbd3f6a2538683dc3523325fc5711ea1a379938f1b37893f0` | Database |
| oneuptime | `ghcr.io/bon5co/oneuptime-railway:17.1.0@sha256:5e5f74065a98b88e534d470d512738ce7a54f4fc40f8144b1a4e942e8dbb449b` | Web service |
| database | `postgres:15@sha256:8cf673eb99f8b9042c9078ee4ca0e775428c77097e9d999bfc9ba4b4347f5733` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `CLICKHOUSE_USER` | clickhouse | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |
| `ENCRYPTION_SECRET` | probe | (secret) |
| `VALKEY_PASSWORD` | cache | (secret) |
| `ADMIN_PASSWORD` | oneuptime | (secret) |
| `CLICKHOUSE_USER` | oneuptime | (secret) |
| `VALKEY_PASSWORD` | oneuptime | (secret) |
| `ONEUPTIME_SECRET` | oneuptime | (secret) |
| `DATABASE_PASSWORD` | oneuptime | (secret) |
| `DATABASE_USERNAME` | oneuptime | (secret) |
| `ENCRYPTION_SECRET` | oneuptime | (secret) |
| `CLICKHOUSE_PASSWORD` | oneuptime | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c 'export PROBE_NAME=Railway PROBE_DESCRIPTION="Probe deployed with this template" PROBE_MONITORING_WORKERS=5 PROBE_MONITOR_FETCH_LIMIT=10 NODE_OPTIONS="--max-old-space-size=3072 --use-openssl-ca"; exec node --no-node-snapshot --require Common/Server/Utils/TsNode/PrecompiledSourceMaps.js Index.js'`
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found && chown -R valkey:valkey /data && exec docker-entrypoint.sh valkey-server --requirepass "$VALKEY_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/status/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/oneuptime-or-just-updated-open-source-da)
