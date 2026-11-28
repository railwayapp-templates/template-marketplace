# Deploy Plausible Analytics on Railway

Cookie-free web analytics on ClickHouse and Postgres, admin set on boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plausible-web-analytics)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/plausible-web-analytics?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=plausible-web-analytics)

[Plausible Analytics](https://plausible.io/) is a lightweight, open-source alternative to Google Analytics. It shows visitors, page views, sources, UTM campaigns, countries, devices, goals, funnels and custom events on one simple dashboard, without cookies and without collecting personal data. This template runs Plausible Community Edition 3.2.1 from the official image with ClickHouse for events and Postgres for accounts, and creates your admin account on the first boot.

The stack is three services: Plausible, ClickHouse and Postgres.

- **Upstream's images, pinned.** Plausible runs `ghcr.io/plausible/community-edition:v3.2.1`, and ClickHouse runs 24.12, the version Plausible CE ships with. Thin wrappers ([source](https://github.com/two-workspaces/plausible)) add a start script and config files; upgrading means bumping the tags.
- **Admin on first boot.** Plausible normally gives the instance to whoever opens the registration page first. Here the admin is created from `ADMIN_USER_EMAIL` and the generated `ADMIN_USER_PWD` before the server starts, and registration is invite-only from the start.
- **Migrations on every start.** The start script creates the databases if needed and runs Plausible's migrations, so upgrades migrate themselves.
- **ClickHouse tuned for small instances.** Upstream's low-resource settings, logs to the console instead of files on disk, ClickHouse's own telemetry tables switched off, and transparent huge pages disabled for its allocator, which keeps idle memory flat on Railway.
- **Private databases.** ClickHouse and Postgres have no public endpoint; ClickHouse has a generated password.
- **Healthchecked.** Railway's healthcheck calls `/api/health`, which reports ok only when Postgres, ClickHouse and the caches are ready.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | [two-workspaces/plausible](https://github.com/two-workspaces/plausible) (root: /clickhouse) | Database |
| Postgres | `postgres:17.11-alpine` | Database |
| Plausible | [two-workspaces/plausible](https://github.com/two-workspaces/plausible) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Auto-generated ClickHouse password |
| `POSTGRES_DB` | Postgres | plausible | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Plausible | 8000 | HTTP port Plausible listens on - leave as is. |
| `TMPDIR` | Plausible | /var/lib/plausible/tmp | Temporary files for CSV imports and exports, on the volume. |
| `BASE_URL` | Plausible | - | Public URL of Plausible. Change it when you add a custom domain. |
| `HTTP_PORT` | Plausible | 8000 | HTTP port Plausible listens on - leave as is. |
| `DATABASE_URL` | Plausible | - | Postgres connection (private network) |
| `ADMIN_USER_PWD` | Plausible | - | Admin password, generated at deploy time and used on the first boot only. Change it in Plausible afterwards (Settings, Security). |
| `SECRET_KEY_BASE` | Plausible | (secret) | Signs sessions and derives the 2FA key. Changing it signs everyone out and breaks 2FA. |
| `ADMIN_USER_EMAIL` | Plausible | - | Email of the admin account, created on the first boot. You sign in with it. |
| `DISABLE_REGISTRATION` | Plausible | invite_only | Who can sign up: invite_only (default), true (nobody) or false (anyone). |
| `CLICKHOUSE_DATABASE_URL` | Plausible | - | ClickHouse connection (private network) |

## Configuration

- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/plausible`

**Category:** Analytics · **Languages:** Dockerfile, Elixir, Shell

[View on Railway →](https://railway.com/deploy/plausible-web-analytics)
