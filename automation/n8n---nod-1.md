# Deploy n8n on Railway

n8n [2.49.8] | [Deploy the latest stable n8n with Postgres (Nov 2026)]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nod-1)

## About

n8n is a workflow automation platform. You connect apps, APIs and AI
models into workflows that run on triggers, on schedules, or when you
call them. Version 2.49.8 is a stable release of 2026-11-27, pinned to an exact image
digest.

This template runs the official n8n image at an exact pinned version,
stated on this page and in the repo, with a Postgres database. Two
services:

- **n8n**: the editor, the API and workflow execution. The only service
  with a public URL.
- **Postgres**: workflows, credentials and execution history, on their
  own volume. This is the state that matters, and it survives
  redeploys. Local files written inside the n8n container do not.

The pin matters. A redeploy gives you the same n8n you tested, never a
surprise upgrade. Version bumps are deliberate, retested, and noted in
the repo.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n:2.49.8@sha256:9a83f64039070a846723cdf7d95b85db9ad1e6fadb38cad1ca12eceb04e04f33` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB_TYPE` | n8n | postgresdb | Database type. Postgres, provided by the Postgres service in this template. |
| `N8N_HOST` | n8n | - | Public hostname, wired to your Railway domain. Update it if you attach a custom domain. |
| `N8N_PORT` | n8n | 5678 | Listen port. |
| `WEBHOOK_URL` | n8n | - | Public base address for webhook and OAuth callback URLs, wired to your Railway domain. This is the canonical name in version 2. |
| `N8N_PROTOCOL` | n8n | https | Protocol of the public address. Railway serves the app over HTTPS. |
| `N8N_PROXY_HOPS` | n8n | 1 | Trusted proxy hops. Railway puts one proxy in front of the app. |
| `GENERIC_TIMEZONE` | n8n | UTC | Timezone for schedules and timestamps. Change it to your own timezone. |
| `N8N_SECURE_COOKIE` | n8n | true | Sets the secure flag on the session cookie. Correct behind Railway HTTPS. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private address of the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | Postgres port. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Database user, taken from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Key that encrypts the credentials stored in n8n. Generated at deploy time. Back it up somewhere safe outside Railway: if you lose it or change it, every credential stored in n8n becomes unreadable and cannot be recovered. |
| `N8N_LISTEN_ADDRESS` | n8n | 0.0.0.0 | Bind address. Required on Railway: on the default bind the app reports ready but the Railway gateway cannot reach it and returns 502. Proven in the 2026-11-23 live test. |
| `N8N_RUNNERS_ENABLED` | n8n | true | Runs Code node work in separate task runner processes, the setup n8n recommends on version 2. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Deletes old execution data automatically, so the database does not grow without limit. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Database name, taken from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Database password, taken from the Postgres service. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 336 | Hours of execution data kept when pruning is on. 336 hours is 14 days. |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n | 10000 | Maximum executions kept when pruning is on. Once the count passes this, the oldest go first. |
| `POSTGRES_DB` | Postgres | n8n | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated at deploy time. The character set is URL safe on purpose, because this password also travels inside connection strings. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/usr/bin/tini -g -- /usr/local/bin/wrapper.sh postgres -p 5432 -c listen_addresses=*`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/nod-1)
