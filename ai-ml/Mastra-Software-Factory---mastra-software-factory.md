# Deploy Mastra Software Factory on Railway

Agent software factory: turn GitHub issues into reviewed PRs with AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mastra-software-factory)

## About

[Mastra Factory](https://mastra.ai/factory) is an open-source software factory from the team behind the Mastra agent framework. Connect a GitHub repository and Factory turns issues into plans, implementations and pull requests, with coding agents doing the work and your team approving each stage: intake, triage, planning, building, review and done.

Factory is a Node.js server that serves its own web UI and API, keeps all state in Postgres with pgvector, and runs agent commands in a sandbox. This template runs the upstream Factory project (`mastra-ai/softwarefactory-template`, `@mastra/factory` 0.29.0) on Railway next to a pgvector Postgres, with no Mastra platform account needed.

Agents run their commands in a local sandbox inside the Factory container: they clone your repository onto a Railway volume, install, test and push from there. Set an E2B key later if you want every session in an isolated VM instead.

Sign-in goes through WorkOS, and only the email addresses you list can get in. Anyone else who signs in is refused, so strangers cannot use your container to run code.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| factory | `ghcr.io/hmseeb/mastra-factory-railway:0.29.0-r1` | Web service |
| postgres | `pgvector/pgvector:pg18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | factory | 4111 | Port the server listens on and the public domain targets. |
| `E2B_API_KEY` | factory | (secret) | Optional. E2B key for isolated sandboxes; takes effect only when FACTORY_SANDBOX_PROVIDER is empty. |
| `DATABASE_URL` | factory | - | Postgres connection string. |
| `GITHUB_APP_ID` | factory | - | Optional. Your GitHub App's ID. All five GITHUB_APP_* values enable repository projects. |
| `WORKOS_API_KEY` | factory | (secret) | WorkOS API key (sk_...) from dashboard.workos.com. Sign-in runs through WorkOS AuthKit. |
| `GITHUB_APP_SLUG` | factory | - | Optional. Your GitHub App's slug (the name in its URL). |
| `WORKOS_CLIENT_ID` | factory | - | WorkOS client ID (client_...). Add https://<your-domain>/auth/callback as a redirect URI in WorkOS. |
| `GITHUB_APP_CLIENT_ID` | factory | - | Optional. Your GitHub App's client ID. |
| `MASTRACODE_PUBLIC_URL` | factory | - | Public origin. All OAuth callbacks derive from it. Change to https://your.domain after adding a custom domain. |
| `FACTORY_ALLOWED_EMAILS` | factory | - | Comma-separated emails allowed to sign in, for example you@company.com. Everyone else is refused. |
| `GITHUB_APP_PRIVATE_KEY` | factory | - | Optional. Your GitHub App's private key, the full PEM contents. |
| `WORKOS_COOKIE_PASSWORD` | factory | (secret) | Seals session cookies and signs OAuth state. Generated per deploy. |
| `FACTORY_SANDBOX_PROVIDER` | factory | local | local runs agent commands inside this container. Clear it and set E2B_API_KEY for isolated E2B VMs. |
| `GITHUB_APP_CLIENT_SECRET` | factory | (secret) | Optional. Your GitHub App's client secret. |
| `GITHUB_APP_WEBHOOK_SECRET` | factory | (secret) | Webhook secret. Paste the same value into your GitHub App's webhook settings. |
| `FACTORY_CREDENTIAL_ENCRYPTION_KEY` | factory | (secret) | Encrypts stored model keys and integration tokens. Changing it makes them unreadable. |
| `POSTGRES_DB` | postgres | railway | Database created on first boot. |
| `DATABASE_URL` | postgres | - | Private connection string used by Factory. |
| `POSTGRES_USER` | postgres | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Superuser password, generated per deploy. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "unset PGPORT; exec docker-entrypoint.sh postgres --port=5432"`
- **Volume:** `/var/lib/postgresql`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mastra-software-factory)
