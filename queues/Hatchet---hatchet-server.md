# Deploy Hatchet on Railway

Durable task queue and workflow engine: workers, retries, cron, dashboard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hatchet-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hatchet-server)

[Hatchet](https://github.com/hatchet-dev/hatchet) is an open-source task queue and workflow engine: you write tasks in Python, TypeScript, Go or Ruby, run them on your own workers, and Hatchet queues, retries, schedules and records every run, with DAG workflows, durable tasks, cron, rate limits, concurrency control and a dashboard for runs, workers and logs. It is licensed MIT. This template runs Hatchet v0.121.5 on Railway: the dashboard and API, the engine, and Postgres as both the database and the queue, with the first admin ready on the first boot.

This is a community template, not made or supported by the Hatchet authors.

Before deploying, set `ADMIN_EMAIL` on the Hatchet service to your email. Deploy, wait for the green checks (the first boot creates the database, under a minute), and open the Hatchet service's Railway domain. Sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD`, both on the Hatchet service's Variables tab. Change the password under your profile afterwards; the variable is only used on the first boot.

**Why the admin is created for you and sign-up is off:** on a public address anyone could otherwise register. The template creates the admin and the first tenant from your variables, and keeps `SERVER_ALLOW_SIGNUP=false`. To add teammates, set it to `true` for as long as they need to create accounts, invite them under Settings > Members, and set it back.

**Connecting workers:** in the dashboard open Settings > API Tokens and create a token. The token already carries the engine's public address (the Engine service's TCP proxy, for example `trolley.proxy.rlwy.net:39500`), so a worker needs only:

```
HATCHET_CLIENT_TOKEN=‹the token›
HATCHET_CLIENT_TLS_STRATEGY=none
```

Workers that run as services in the same Railway project can skip the TCP proxy: add `HATCHET_CLIENT_HOST_PORT=${{Engine.RAILWAY_PRIVATE_DOMAIN}}:7070` to them.

**About TLS:** Railway's TCP proxy carries plain TCP, so traffic from workers outside Railway, including the API token, is not encrypted on the way to the engine. Run workers inside the Railway project (private network) when that matters, or put the engine behind your own TLS.

**Your data:** tenants, workflows, runs, logs and queued tasks are all in the Postgres service, on its volume. Redeploys keep them, and Hatchet's migrations run on every start, so an upgrade migrates the database by itself. The encryption keysets and cookie secrets are generated on the first boot and kept in a `railway_hatchet_secrets` table in the same database; back it up with the rest.

**Custom domain:** add it under the Hatchet service's Settings > Networking, set `SERVER_URL=https://hatchet.example.com` and redeploy both Hatchet services. API tokens made before the change keep the old address, so create new ones.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Engine | [two-workspaces/hatchet](https://github.com/two-workspaces/hatchet) | TCP service |
| Postgres | `postgres:17.12-alpine` | Database |
| Hatchet | [two-workspaces/hatchet](https://github.com/two-workspaces/hatchet) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Engine | 8733 | The engine's health port, which Railway's healthcheck reads. Leave it at 8733. |
| `SERVER_URL` | Engine | - | The dashboard's address, used in links the engine sends. Leave as is. |
| `DATABASE_URL` | Engine | - | Postgres over the private network: Hatchet's database and its task queue. Leave as is. |
| `HATCHET_SERVICE` | Engine | engine | Runs the Hatchet engine: the gRPC server workers connect to, the scheduler and the queue. Leave as is. |
| `DATABASE_MAX_CONNS` | Engine | 20 | Most Postgres connections this service opens. Leave room for the other service: Postgres allows 200. |
| `ENGINE_PRIVATE_ADDRESS` | Engine | - | This engine's address on the private network. Leave as is. |
| `SERVER_GRPC_BROADCAST_ADDRESS` | Engine | - | Address workers outside Railway connect to (the engine's TCP proxy). It is written into every API token. Leave as is. |
| `POSTGRES_DB` | Postgres | hatchet | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `PORT` | Hatchet | 80 | Port of the dashboard; the Railway domain points here. Leave it at 80. |
| `ADMIN_NAME` | Hatchet | Admin | Display name of the first admin, used on the first boot. |
| `SERVER_URL` | Hatchet | - | Address people open the dashboard at. Set it to your custom domain when you add one. |
| `ADMIN_EMAIL` | Hatchet | admin@example.com | Email of the first admin, created on the first boot. Change it to yours before deploying. |
| `TENANT_NAME` | Hatchet | Default | Name of the first tenant (Hatchet's word for a workspace), used on the first boot. |
| `DATABASE_URL` | Hatchet | - | Postgres over the private network: Hatchet's database and its task queue. Leave as is. |
| `ADMIN_PASSWORD` | Hatchet | (secret) | Generated password for the first admin; copy it from here to sign in. Only used on the first boot. |
| `HATCHET_SERVICE` | Hatchet | dashboard | Runs the API and the web dashboard. Leave as is. |
| `DATABASE_MAX_CONNS` | Hatchet | 20 | Most Postgres connections this service opens. Leave room for the other service: Postgres allows 200. |
| `SERVER_ALLOW_SIGNUP` | Hatchet | false | Lets anyone who opens the dashboard create an account. Off; turn it on only while teammates sign up, then invite them. |
| `ENGINE_PRIVATE_ADDRESS` | Hatchet | - | The engine's address on the private network, for the dashboard and for workers inside this project. Leave as is. |
| `SERVER_GRPC_BROADCAST_ADDRESS` | Hatchet | - | Address workers outside Railway connect to (the engine's TCP proxy). It is written into every API token. Leave as is. |
| `SERVER_INTERNAL_CLIENT_INTERNAL_GRPC_BROADCAST_ADDRESS` | Hatchet | - | The engine's address on the private network, for the dashboard and for workers inside this project. Leave as is. |

## Configuration

- **Healthcheck:** `/ready`
- **TCP Proxies:** 7070
- **Start command:** `docker-entrypoint.sh postgres -c max_connections=200`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/ready`
- **Networking:** Public domain with automatic HTTPS

**Category:** Queues · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hatchet-server)
