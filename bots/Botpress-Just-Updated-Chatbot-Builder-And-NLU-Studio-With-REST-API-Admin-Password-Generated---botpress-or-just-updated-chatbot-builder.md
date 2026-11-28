# Deploy Botpress | (Just Updated) Chatbot Builder And NLU Studio With REST API, Admin Password Generated on Railway

Botpress v12 chatbot builder and NLU studio with REST API, on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/botpress-or-just-updated-chatbot-builder)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the administrator password, the application secret and the database password are generated, the super administrator is created at first boot, the REST API is reachable with a bearer token, and your bots, their configuration and the Postgres database survive redeploys. Botpress v12 is the open-source conversational AI platform: a visual flow editor and studio, built-in NLU, channels for web chat and messaging apps, and a REST API.

This template runs two services on one public domain. **botpress** is the upstream Botpress server 12.31.10 image pinned by digest (studio, admin panel, messaging, NLU and the bundled duckling entity extractor) with a volume at `/botpress/data`. **postgres** is PostgreSQL 17 with a volume at `/var/lib/postgresql`; bots, flows, content and configuration are stored there (`BPFS_STORAGE=database`), so a redeploy keeps every bot.

**No open first-user signup.** A stock Botpress instance makes whoever registers first the super administrator. The wrapper creates `admin@example.com` itself at first boot from the generated `BOTPRESS_ADMIN_PASSWORD` (32 characters), after which Botpress closes self sign-up. It refuses to start with an empty password or an application secret under 32 characters.

**What the wrapper fixes for Railway.** The bundled duckling reads `PORT` too and would take Railway's injected port before Botpress, which then slides to 8081 and answers nothing at the edge; the wrapper pins duckling to 8000. It builds the database URL from the postgres service's private host and password, waits for the database, sets the public URL from the generated domain, fixes the application secret so issued tokens survive redeploys, and chowns the root-owned volume for the `botpress` user.

**Using it.** Open `https://YOUR_DOMAIN/` and sign in with `admin@example.com` and `BOTPRESS_ADMIN_PASSWORD`, create a bot from a template, build its flows in the studio and add a channel. Botpress v12 is the maintained self-hosted 12.x line under AGPL-3.0, separate from the hosted Botpress Cloud product.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `botpress` service)
- Private URL: `http://botpress.railway.internal:8080`
- Credentials: the variable `BOTPRESS_ADMIN_PASSWORD` on the `botpress` service (the password of the fixed user `admin@example.com`, which is not a template variable)
- Auth: sign in with `POST /api/v1/auth/login/basic/default` (JSON `email` and `password`) to get a JWT, then send it as `Authorization: Bearer JWT` with `X-BP-Workspace: default` on every `/api/v1/admin` call. A request with no token or a wrong token answers `401`.
- Health: `GET /status` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| botpress | `ghcr.io/bon5co/botpress-railway:12.31.10@sha256:0ba76e4010adc0bf2c4022ea7fce86b1fe8596867d049db434a0b0ccb508184f` | Web service |
| postgres | `postgres:17.10-alpine@sha256:742f40ea20b9ff2ff31db5458d127452988a2164df9e17441e191f3b72252193` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DB_PASSWORD` | botpress | (secret) |
| `BOTPRESS_APP_SECRET` | botpress | (secret) |
| `BOTPRESS_ADMIN_PASSWORD` | botpress | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/botpress/data`
- **Start command:** `/bin/sh -c 'export POSTGRES_USER=botpress POSTGRES_DB=botpress; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/botpress-or-just-updated-chatbot-builder)
