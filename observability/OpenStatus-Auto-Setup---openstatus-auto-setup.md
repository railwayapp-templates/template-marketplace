# Deploy OpenStatus (Auto Setup) on Railway

Status pages and uptime monitoring with 4 probes, no post-deploy setup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openstatus-auto-setup)

## About

OpenStatus is an open-source status page and uptime monitoring platform. It runs HTTP, TCP and DNS checks from probes you control, records response times and uptime, alerts your team over email, Slack, Discord, PagerDuty and more, and publishes status pages with incidents, maintenance windows and subscriber updates.

This template runs the whole OpenStatus stack inside one Railway project, with no outside accounts: the dashboard, the public status page, the API server, the workflows worker, a libSQL database, a Tinybird Local analytics engine, the ingest server, four monitoring probes, and two one-shot jobs that load the database and analytics schemas.

There is nothing to run after the deploy. A small cron service unlocks every feature on your workspace, registers the four probes as private locations, and attaches each new monitor to all of them, within a minute of you creating it. You never need the Railway CLI or a shell.

Every image is pinned to one tested OpenStatus build, so a redeploy never pulls a surprise upgrade.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tinybird-local | `ghcr.io/hmseeb/openstatus-railway-tinybird-local:ed30933-r1` | Database |
| workflows | `ghcr.io/openstatushq/openstatus-workflows:ed30933` | Database |
| status-page | `ghcr.io/openstatushq/openstatus-status-page:ed30933` | Web service |
| probe-eu-west | `ghcr.io/openstatushq/private-location@sha256:6182df59e52289871db208970c7bb8a078250f3bdfbffd4b89c743229f3e673c` | Worker |
| tinybird-deploy | `ghcr.io/hmseeb/openstatus-railway-tinybird-deploy:ed30933-r1` | Worker |
| dashboard | `ghcr.io/hmseeb/openstatus-railway-dashboard:ed30933-r1` | Web service |
| cron | `ghcr.io/hmseeb/openstatus-railway-cron:ed30933-r1` | Worker |
| db-migrate | `ghcr.io/openstatushq/openstatus-db-migrate:ed30933` | Worker |
| probe-us-west | `ghcr.io/openstatushq/private-location@sha256:6182df59e52289871db208970c7bb8a078250f3bdfbffd4b89c743229f3e673c` | Worker |
| server | `ghcr.io/openstatushq/openstatus-server:ed30933` | Web service |
| probe-asia | `ghcr.io/openstatushq/private-location@sha256:6182df59e52289871db208970c7bb8a078250f3bdfbffd4b89c743229f3e673c` | Worker |
| private-location | `ghcr.io/openstatushq/openstatus-private-location:ed30933` | Web service |
| probe | `ghcr.io/openstatushq/private-location@sha256:6182df59e52289871db208970c7bb8a078250f3bdfbffd4b89c743229f3e673c` | Worker |
| libsql | `ghcr.io/tursodatabase/libsql-server@sha256:6dd3eb276d9d3604e4a48ac4a999a2e267814732d57d7e94c04ba71482333a67` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TINYBIRD_URL` | tinybird-local | - | Analytics API URL the other services use. |
| `TB_LOCAL_USER_TOKEN` | tinybird-local | (secret) | Tinybird Local user token. Must come from `tb local generate-tokens`. |
| `TB_LOCAL_WORKSPACE_TOKEN` | tinybird-local | (secret) | Tinybird Local workspace token. Must come from `tb local generate-tokens`; private network only. |
| `PORT` | workflows | 3000 | The Next.js apps call themselves on localhost:3000, so every app listens there. |
| `NODE_ENV` | workflows | production | Node environment. |
| `SITE_URL` | workflows | - | Dashboard URL used in alert emails. |
| `SELF_HOST` | workflows | true | Self-hosted mode: magic link login printed to the dashboard logs, no cloud checks. |
| `FLY_REGION` | workflows | self-hosted | Region label OpenStatus stamps on its own logs. |
| `CRON_SECRET` | workflows | (secret) | Shared secret between the apps, the ingest server and the cron sidecar, generated per deploy. |
| `DATABASE_URL` | workflows | - | libSQL database (private network). |
| `TINYBIRD_URL` | workflows | - | Tinybird Local analytics API (private network). |
| `WORKFLOWS_URL` | workflows | - | Private URL of this service. |
| `RESEND_API_KEY` | workflows | (secret) | Resend key, set once on the dashboard service. |
| `TINY_BIRD_API_KEY` | workflows | (secret) | Tinybird Local workspace token. |
| `UPSTASH_REDIS_REST_URL` | workflows | http://localhost:6379 | Placeholder. OpenStatus refuses to boot without it; the self-hosted stack never calls Upstash. |
| `UPSTASH_REDIS_REST_TOKEN` | workflows | (secret) | Placeholder, see UPSTASH_REDIS_REST_URL. |
| `PORT` | status-page | 3000 | The Next.js apps call themselves on localhost:3000, so every app listens there. |
| `HOSTNAME` | status-page | :: | Listen on IPv4 and IPv6. |
| `NODE_ENV` | status-page | production | Node environment. |
| `SELF_HOST` | status-page | true | Self-hosted mode: magic link login printed to the dashboard logs, no cloud checks. |
| `FLY_REGION` | status-page | self-hosted | Region label OpenStatus stamps on its own logs. |
| `AUTH_SECRET` | status-page | (secret) | Shared with the dashboard. |
| `CRON_SECRET` | status-page | (secret) | Shared secret between the apps, the ingest server and the cron sidecar. |
| `DATABASE_URL` | status-page | - | libSQL database (private network). |
| `TINYBIRD_URL` | status-page | - | Tinybird Local analytics API (private network). |
| `RESEND_API_KEY` | status-page | (secret) | Resend key, set once on the dashboard service. |
| `AUTH_TRUST_HOST` | status-page | true | Trust Railway's proxy headers. |
| `TINY_BIRD_API_KEY` | status-page | (secret) | Tinybird Local workspace token. |
| `UPSTASH_REDIS_REST_URL` | status-page | http://localhost:6379 | Placeholder. OpenStatus refuses to boot without it; the self-hosted stack never calls Upstash. |
| `UPSTASH_REDIS_REST_TOKEN` | status-page | (secret) | Placeholder, see UPSTASH_REDIS_REST_URL. |
| `OPENSTATUS_KEY` | probe-eu-west | - | Private location token, derived from the probe service's generated key. The cron sidecar registers it. |
| `OPENSTATUS_INGEST_URL` | probe-eu-west | - | Ingest server that hands out monitors and receives results. |
| `TB_HOST` | tinybird-deploy | - | Tinybird Local URL. |
| `TB_TOKEN` | tinybird-deploy | (secret) | Tinybird Local workspace token. |
| `PORT` | dashboard | 3000 | The Next.js apps call themselves on localhost:3000, so every app listens there. |
| `AUTH_URL` | dashboard | - | Base URL for magic links and OAuth callbacks. Change after adding a custom domain. |
| `HOSTNAME` | dashboard | :: | Listen on IPv4 and IPv6. |
| `NODE_ENV` | dashboard | production | Node environment. |
| `SELF_HOST` | dashboard | true | Self-hosted mode: magic link login printed to the dashboard logs, no cloud checks. |
| `FLY_REGION` | dashboard | self-hosted | Region label OpenStatus stamps on its own logs. |
| `AUTH_SECRET` | dashboard | (secret) | Auth.js signing secret, generated per deploy. |
| `CRON_SECRET` | dashboard | (secret) | Shared secret between the apps, the ingest server and the cron sidecar. |
| `DATABASE_URL` | dashboard | - | libSQL database (private network). |
| `TINYBIRD_URL` | dashboard | - | Tinybird Local analytics API (private network). |
| `RESEND_API_KEY` | dashboard | (secret) | Optional Resend key for alert and subscriber emails. Leave the placeholder and the login link is printed to these logs instead. |
| `AUTH_TRUST_HOST` | dashboard | true | Trust Railway's proxy headers. |
| `NEXT_PUBLIC_URL` | dashboard | - | Public dashboard URL. |
| `TINY_BIRD_API_KEY` | dashboard | (secret) | Tinybird Local workspace token. |
| `UPSTASH_REDIS_REST_URL` | dashboard | http://localhost:6379 | Placeholder. OpenStatus refuses to boot without it; the self-hosted stack never calls Upstash. |
| `HEARTBEAT_PING_BASE_URL` | dashboard | - | Base URL shown for heartbeat monitor pings. Points at this project's server service instead of OpenStatus cloud (api.openstatus.dev). |
| `UPSTASH_REDIS_REST_TOKEN` | dashboard | (secret) | Placeholder, see UPSTASH_REDIS_REST_URL. |
| `PROBE_KEYS` | cron | - | Probe name=token pairs registered as private locations on the first workspace. |
| `CRON_SECRET` | cron | (secret) | Shared secret between the apps, the ingest server and the cron sidecar. |
| `DATABASE_URL` | cron | - | libSQL database (private network). |
| `TINYBIRD_URL` | cron | - | Tinybird Local analytics API (private network). |
| `WORKFLOWS_URL` | cron | - | Workflows service URL. |
| `DATABASE_URL` | db-migrate | - | libSQL database (private network). |
| `OPENSTATUS_KEY` | probe-us-west | - | Private location token, derived from the probe service's generated key. The cron sidecar registers it. |
| `OPENSTATUS_INGEST_URL` | probe-us-west | - | Ingest server that hands out monitors and receives results. |
| `PORT` | server | 3000 | The Next.js apps call themselves on localhost:3000, so every app listens there. |
| `NODE_ENV` | server | production | Node environment. |
| `SELF_HOST` | server | true | Self-hosted mode: magic link login printed to the dashboard logs, no cloud checks. |
| `FLY_REGION` | server | self-hosted | Region label OpenStatus stamps on its own logs. |
| `CRON_SECRET` | server | (secret) | Shared secret between the apps, the ingest server and the cron sidecar. |
| `DATABASE_URL` | server | - | libSQL database (private network). |
| `TINYBIRD_URL` | server | - | Tinybird Local analytics API (private network). |
| `RESEND_API_KEY` | server | (secret) | Resend key, set once on the dashboard service. |
| `TINY_BIRD_API_KEY` | server | (secret) | Tinybird Local workspace token. |
| `UPSTASH_REDIS_REST_URL` | server | http://localhost:6379 | Placeholder. OpenStatus refuses to boot without it; the self-hosted stack never calls Upstash. |
| `HEARTBEAT_PING_BASE_URL` | server | - | Base URL shown for heartbeat monitor pings. Points at this project's server service instead of OpenStatus cloud (api.openstatus.dev). |
| `UPSTASH_REDIS_REST_TOKEN` | server | (secret) | Placeholder, see UPSTASH_REDIS_REST_URL. |
| `OPENSTATUS_KEY` | probe-asia | - | Private location token, derived from the probe service's generated key. The cron sidecar registers it. |
| `OPENSTATUS_INGEST_URL` | probe-asia | - | Ingest server that hands out monitors and receives results. |
| `PORT` | private-location | 8080 | Ingest server port. |
| `DB_URL` | private-location | - | libSQL database (private network). |
| `GIN_MODE` | private-location | release | Gin production mode. |
| `INGEST_URL` | private-location | - | Private URL the bundled probes report to. |
| `CRON_SECRET` | private-location | (secret) | Shared secret between the apps, the ingest server and the cron sidecar. |
| `TINYBIRD_URL` | private-location | - | Tinybird Local analytics API (private network). |
| `WORKFLOWS_URL` | private-location | - | Workflows service URL. |
| `TINYBIRD_TOKEN` | private-location | (secret) | Tinybird Local workspace token. |
| `OPENSTATUS_KEY` | probe | - | Private location token, generated per deploy; the regional probes derive theirs from it. |
| `OPENSTATUS_INGEST_URL` | probe | - | Ingest server that hands out monitors and receives results. |
| `SQLD_NODE` | libsql | primary | Run as a standalone primary. |
| `DATABASE_URL` | libsql | - | URL the other services use. Private network only: libSQL has no auth here, never give it a public domain. |
| `SQLD_HTTP_LISTEN_ADDR` | libsql | [::]:8080 | Listen on IPv6 too (Railway's private network is IPv6). |
| `SQLD_MAX_CONCURRENT_REQUESTS` | libsql | 1024 | From upstream docker-compose.yaml. |
| `SQLD_MAX_CONCURRENT_CONNECTIONS` | libsql | 512 | From upstream docker-compose.yaml. |

## Configuration

- **Volume:** `/data`
- **Healthcheck:** `/ping`
- **Volume:** `/app/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/login`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/sqld`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/openstatus-auto-setup)
