# Deploy ConnectChats on Railway

Let your AI app search your WhatsApp, Telegram and Slack chats

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/connectchats)

## About

ConnectChats lets your AI assistant read your chats. Link WhatsApp, Telegram, Slack and, through mautrix bridges, Discord, Signal, Instagram, Messenger, X, Bluesky, Google Messages, LinkedIn and LINE. Messages are stored encrypted in Postgres, and ChatGPT, Claude, Gemini or Cursor can list, read and search them over MCP.

This template runs the official `ghcr.io/connectchats/connectchats` image (the self-hosted version from the project's `selfhost/` folder) with a Railway Postgres database. Nothing is compiled at deploy time.

`ENCRYPTION_SECRET` and `ACCESS_TOKEN` are generated per deployment and `PUBLIC_URL` follows the Railway domain, so passkeys work over HTTPS right away. After the deploy, open the app's URL and create your passkey. The first passkey asks once for the `ACCESS_TOKEN` value from the ConnectChats service's Variables tab, so nobody who finds the address before you can claim the instance. Then link your chat apps from the dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| ConnectChats | `ghcr.io/connectchats/connectchats:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | ConnectChats | 8080 | Port the app listens on. Must match the public domain port. |
| `PUBLIC_URL` | ConnectChats | - | The app's https address, used for passkeys and the MCP address shown in the dashboard. Follows the Railway domain. |
| `ACCESS_TOKEN` | ConnectChats | (secret) | Bearer token for AI apps at /mcp, and asked once when you create the first passkey. Generated per deployment. |
| `DATABASE_URL` | ConnectChats | - | Postgres connection string, from the included Postgres service. |
| `TELEGRAM_API_ID` | ConnectChats | - | Optional, for Telegram: the api_id of an app you create at my.telegram.org. Can be added later. |
| `ENCRYPTION_SECRET` | ConnectChats | (secret) | Wraps the key your messages are encrypted with. Generated per deployment; never change it on its own, or stored messages no longer open (set PREVIOUS_ENCRYPTION_SECRET to rotate). |
| `TELEGRAM_API_HASH` | ConnectChats | - | Optional, for Telegram: that app's api_hash. Can be added later. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/connectchats)
