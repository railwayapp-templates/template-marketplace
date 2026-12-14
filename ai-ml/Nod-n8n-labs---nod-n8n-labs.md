# Deploy Nod (n8n labs) on Railway

Personal AI agent by n8n labs with its own Linux workspace and browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nod-n8n-labs)

## About

Nod is an open-source personal agent from n8n labs. It has its own Linux workspace and its own Chromium browser. It can chase unpaid invoices, write call briefs from your email and calendar, watch a pricing page and tell you when it changes, cancel trials, and file paperwork. It asks before it sends anything or acts for you. It remembers what you tell it, and you can see and edit every note.

Nod's own self-host setup uses Docker Compose. The server controls its workspace and browser containers through the host's Docker socket. Railway has no Docker socket, so this template runs the same three upstream images as separate Railway services and connects them with a small exec relay on the private network:

- **Nod**: the server and web app, the only service with a public URL
- **Workspace**: the Linux machine where the agent runs commands (Python, Node, LibreOffice, ffmpeg, OCR, yt-dlp). Tools it installs persist.
- **Browser**: Chromium under a virtual display. Sites the agent signs in to stay signed in.
- **Postgres**: conversations, tasks, memory and the encrypted Vault

The images are built from Nod's own Dockerfiles at a pinned release (0.10.8), so a redeploy never pulls a surprise upgrade. Access, Vault and relay secrets are generated for you at deploy time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Nod | `ghcr.io/hmseeb/nod-railway-server:0.10.15` | Web service |
| Workspace | `ghcr.io/hmseeb/nod-railway-workspace:0.10.15` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Browser | `ghcr.io/hmseeb/nod-railway-browser:0.10.15` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Nod | 4310 | Listen port. |
| `NOD_HOST` | Nod | :: | Listen address. |
| `DATABASE_URL` | Nod | - | Postgres connection string. |
| `NOD_AUTH_TOKEN` | Nod | (secret) | Access token for the web app and desktop app. Paste it into the sign-in form. Must be 43+ letters, digits, - or _. |
| `NOD_PUBLIC_URL` | Nod | - | Exact public origin. Nod rejects requests for any other host. |
| `NOD_VAULT_SEED` | Nod | - | Seed for the Vault encryption key. Back it up: saved credentials cannot be decrypted without it. |
| `NOD_RELAY_TOKEN` | Nod | (secret) | Shared secret between Nod and its Workspace and Browser services. |
| `BROWSER_CONTAINER` | Nod | nod-browser | Name the docker shim maps to the Browser relay. |
| `NOD_BROWSER_RELAY` | Nod | - | Private address of the Browser relay. |
| `NOD_WORKSPACE_RELAY` | Nod | - | Private address of the Workspace relay. |
| `WORKSPACE_CONTAINER` | Nod | nod-workspace | Name the docker shim maps to the Workspace relay. |
| `NOD_ANALYTICS_ENABLED` | Nod | false | Product analytics to n8n. Off, as in upstream self-host. |
| `NOD_RELAY_PORT` | Workspace | 7070 | Private relay port. |
| `NOD_RELAY_TOKEN` | Workspace | (secret) | Shared secret with Nod. |
| `POSTGRES_DB` | Postgres | nod | Database name. |
| `DATABASE_URL` | Postgres | - | Private connection string. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `NOD_RELAY_PORT` | Browser | 7070 | Private relay port. |
| `NOD_RELAY_TOKEN` | Browser | (secret) | Shared secret with Nod. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/nod`
- **Volume:** `/workspace`
- **Start command:** `/usr/bin/tini -g -- /usr/local/bin/wrapper.sh postgres -p 5432 -c listen_addresses=*`
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/nod-n8n-labs)
