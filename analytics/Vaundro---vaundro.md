# Deploy Vaundro on Railway

Open-source research repository for interview transcripts, with Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vaundro)

## About

Vaundro is an open-source user research repository and a self-hosted Dovetail alternative. Upload interview transcripts, highlight and tag the quotes that matter, search across every interview, and ask AI questions with your own API key. Claude can read your research through the built-in MCP server.

This template runs the released Vaundro Docker image next to a Railway Postgres database, which keeps all of your data on its volume. On start the image runs the database migrations, then serves the app on port 8000 with a health check at /healthz. Each deploy gets its own secret key and one-time setup token. When the deploy finishes, open the app's address, paste SETUP_TOKEN from the Vaundro service's Variables on the setup page, and create the first account. AI stays off until you add a key under AI settings, and new accounts need an invite unless you set ALLOW_SIGNUP to true.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vaundro | `ghcr.io/launchtik/vaundro:1.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Vaundro | 8000 | Port the app listens on. Railway sends web traffic here; leave it at 8000. |
| `BASE_URL` | Vaundro | - | The app's public address, used in invite links. Set to your Railway domain; change it if you add a custom domain. |
| `SECRET_KEY` | Vaundro | (secret) | Encrypts saved AI keys. Keep a copy and don't change it later. |
| `TRANSCRIBE` | Vaundro | off | Speech-to-text for recordings: off, app (inside this service) or worker (a separate worker service). |
| `SETUP_TOKEN` | Vaundro | (secret) | Paste this on the setup page to create the first account. |
| `ALLOW_SIGNUP` | Vaundro | false | true lets anyone create an account without an invite. |
| `DATABASE_URL` | Vaundro | - | Connection to the Postgres service in this template. Filled in for you; leave it as is. |
| `FORWARDED_ALLOW_IPS` | Vaundro | * | Trusts the client address from Railway's proxy, which ends HTTPS in front of the app. Leave it as is. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/vaundro)
