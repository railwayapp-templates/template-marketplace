# Deploy Analytics | Rybbit, Privacy-Friendly Google Analytics Alternative on Railway

Rybbit v2.10: cookieless web analytics, funnels, replays on ClickHouse

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/analytics)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/analytics?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=analytics)

[Rybbit](https://rybbit.com) is open-source, cookieless web and product analytics: a one-line script gives you live visitors, pages, referrers, countries down to the city, devices, UTM campaigns, goals, funnels, user journeys, retention, web vitals, error tracking and session replay, without a cookie banner. It is a modern Google Analytics or Plausible alternative, and this template runs the full self-hosted stack on Railway with no open signup page.

Six services, as in Rybbit's own docker-compose:

- **Rybbit**: the public entry point. Rybbit's Caddy routing (the API to the backend, everything else to the dashboard) on your Railway domain, with Railway's TLS.
- **Backend** and **Client**: Rybbit's official images, pinned to a release.
- **ClickHouse** for the events, **Postgres** for accounts and sites, **Redis** for live sessions. All three are private, with generated passwords and their own volumes.

What the template adds:

- **No open signup.** Rybbit gives an admin account to whoever signs up first. Here the admin account is created on first boot with a generated password, and public signup is turned off, so a fresh deployment can't be claimed by a stranger.
- **Real visitor locations.** The visitor's address is taken from the header Railway's edge sets, so countries and cities are the visitors', not Railway's.
- **ClickHouse sized for a service, not a server.** Query threads and caches are capped instead of being sized from the 48 cores Railway's hosts report, and the system log tables Rybbit never reads are off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Rybbit | [two-workspaces/rybbit](https://github.com/two-workspaces/rybbit) (root: /router) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| ClickHouse | [two-workspaces/rybbit](https://github.com/two-workspaces/rybbit) (root: /clickhouse) | Database |
| Client | `ghcr.io/rybbit-io/rybbit-client:v2.10.0` | Worker |
| Redis | `redis:8.12.0-alpine` | Database |
| Backend | `ghcr.io/rybbit-io/rybbit-backend:v2.10.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Rybbit | 8080 | Port Caddy listens on - leave as is |
| `BASE_URL` | Rybbit | - | Public address - set it on the Backend service |
| `CLIENT_HOST` | Rybbit | - | Dashboard on the private network - leave as is |
| `BACKEND_HOST` | Rybbit | - | Backend on the private network - leave as is |
| `RYBBIT_ADMIN_EMAIL` | Rybbit | admin@example.com | Login email of the admin account, created on first boot only |
| `RYBBIT_PUBLIC_SIGNUP` | Rybbit | false | true lets anyone with the address create an account (and accept email invitations) |
| `RYBBIT_ADMIN_PASSWORD` | Rybbit | (secret) | Password of the admin account, set on first boot only - change it in Rybbit afterwards |
| `POSTGRES_DB` | Postgres | rybbit | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `CLICKHOUSE_DB` | ClickHouse | analytics | Database for the events |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Auto-generated ClickHouse password |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Lets Rybbit create its read-only query user |
| `PORT` | Client | 3002 | Leave as is |
| `HOSTNAME` | Client | :: | Listen on IPv6 and IPv4 - leave as is |
| `NODE_ENV` | Client | production | Leave as is |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |
| `BASE_URL` | Backend | - | Public address. On a custom domain, set it to https://your.domain |
| `NODE_ENV` | Backend | production | Leave as is |
| `REDIS_HOST` | Backend | - | Redis host - leave as is |
| `REDIS_PORT` | Backend | 6379 | Redis port - leave as is |
| `POSTGRES_DB` | Backend | - | Postgres database - leave as is |
| `MAPBOX_TOKEN` | Backend | (secret) | Mapbox token for the globe view (optional) |
| `CLICKHOUSE_DB` | Backend | - | ClickHouse database - leave as is |
| `POSTGRES_HOST` | Backend | - | Postgres host - leave as is |
| `POSTGRES_PORT` | Backend | 5432 | Postgres port - leave as is |
| `POSTGRES_USER` | Backend | (secret) | Postgres user - leave as is |
| `REDIS_PASSWORD` | Backend | (secret) | Redis password - leave as is |
| `CLICKHOUSE_HOST` | Backend | - | ClickHouse URL - leave as is |
| `DISABLE_TELEMETRY` | Backend | true | Do not send anonymous usage counts to Rybbit |
| `POSTGRES_PASSWORD` | Backend | (secret) | Postgres password - wired to the bundled Postgres |
| `BETTER_AUTH_SECRET` | Backend | (secret) | Signs login sessions |
| `CLICKHOUSE_PASSWORD` | Backend | (secret) | ClickHouse password - leave as is |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c 'exec redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --appendfsync everysec --maxmemory-policy noeviction'`
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/analytics)
