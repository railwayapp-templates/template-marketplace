# Deploy Roster on Railway

One MCP server for every account your AI uses. Self-hosted, open source.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/roster-1)

## About

Roster is one MCP server for every account your AI assistant uses. Connect several Linear workspaces, Cloudflare logins, Slack workspaces and Gmail accounts, give each a name, and tell Claude or ChatGPT which one you mean. Open source under Apache-2.0: https://github.com/myroster-ai/roster

This template runs the released Roster image and its own Postgres. Every secret is generated for you, the database is created and upgraded before each start, and Roster gets an https address, so the Claude apps and ChatGPT can sign in to it.

After it deploys:

  1. Your token is `ROSTER_TOKEN` in the Roster service's **Variables**.
  2. Your address is the Roster service's domain followed by `/mcp`.
  3. Add that address to Claude, ChatGPT or any MCP client and sign in with the token.
  4. Ask your assistant: "Connect my Linear account and call it work."

  Keep a copy of `ROSTER_MASTER_KEY` somewhere safe: without it, a database backup cannot be read.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Roster | `ghcr.io/myroster-ai/roster:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | Roster | - | Database address for Roster's own, restricted role. Set from Postgres. |
| `ROSTER_TOKEN` | Roster | (secret) | Your API token. Generated for you; copy it to sign in from Claude or ChatGPT. |
| `ROSTER_MASTER_KEY` | Roster | - | Encrypts every stored account token. Generated; keep a copy outside Railway. |
| `ROSTER_PUBLIC_URL` | Roster | - | Roster's public https address. Set from the Railway domain. |
| `ROSTER_TOKEN_NAME` | Roster | (secret) | The name your token signs in as. Your connected accounts belong to this name. |
| `ROSTER_SIGN_IN_KEY` | Roster | - | Signs sign-in sessions for the Claude apps and ChatGPT. Generated. |
| `ROSTER_APP_DB_PASSWORD` | Roster | (secret) | Password of the database role Roster runs as. Generated. |
| `ROSTER_MIGRATE_DATABASE_URL` | Roster | - | Admin database address, used only to create and upgrade the database. |
| `ROSTER_REFRESHER_DB_PASSWORD` | Roster | (secret) | Database address for the token-refresh role. Set from Postgres. |
| `ROSTER_REFRESHER_DATABASE_URL` | Roster | - | Password of the database role that refreshes tokens. Generated. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/usr/local/bin/node /app/apps/gateway-server/dist/roster.mjs serve`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/roster-1)
