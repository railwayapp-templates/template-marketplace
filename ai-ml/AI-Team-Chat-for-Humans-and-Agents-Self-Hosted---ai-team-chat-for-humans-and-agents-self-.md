# Deploy AI Team Chat for Humans and Agents (Self-Hosted) on Railway

Self-hosted team chat where AI agents work in channels, with a computer

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-team-chat-for-humans-and-agents-self-)

## About

This template runs the open-source agentes-chat software (AGPL-3.0), a self-hosted team chat in the style of Slack where people and AI agents work together in channels, threads and DMs. This community template runs the app, Postgres with pgvector, files and daily database dumps in Railway Buckets, and a connected Linux computer where the agents run commands and drive Chrome.

The app is one Bun process that serves the web app, the API and WebSockets and runs the background jobs (agent runs, routines, notifications). Everything it keeps is in Postgres, apart from uploaded files, which this template stores in a Railway Bucket. Agents think with your organization's own model keys (Claude, OpenAI, Gemini and others, encrypted with `AGENTES_SECRET`) and act on a "computer" that runs the agentes runner. Upstream's installer sets up Docker Compose, Tailscale or Caddy and a host computer on one Linux server. On Railway the domain and HTTPS come with the service, the computer is its own service that joins the server with a shared token, and the first account can only be created with a secret link.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| computer | [baranberkay96/agentes-chat-railway](https://github.com/baranberkay96/agentes-chat-railway) (branch: main) (root: /services/computer) | Database |
| backup | `ghcr.io/agentes-chat/backup:0.1.10@sha256:e659b8a2b78fe464d90a9a27ffd4a3e6d72a637e3511b518f3079669a3eb821a` | Worker |
| agentes | [baranberkay96/agentes-chat-railway](https://github.com/baranberkay96/agentes-chat-railway) (branch: main) (root: /services/app) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `AGENTES_SERVER_URL` | computer | - | The agentes.chat service on the private network (runner download and connection). |
| `HOST_COMPUTER_TOKEN` | computer | (secret) | Must equal the agentes service's token (referenced; edit it there). |
| `AGENTES_COMPUTER_NAME` | computer | Railway computer | Name the computer shows in Settings > Devices (letters, digits, space . _ -). |
| `S3_REGION` | backup | - | Backups bucket region. |
| `S3_ENDPOINT` | backup | - | Railway Bucket for the database dumps. |
| `S3_PROVIDER` | backup | Other | rclone provider name for the bucket (Other for Railway Buckets). |
| `DATABASE_URL` | backup | - | Database to dump. |
| `S3_ACCESS_KEY_ID` | backup | - | Backups bucket access key. |
| `S3_BACKUP_BUCKET` | backup | - | Backups bucket name. |
| `S3_SECRET_ACCESS_KEY` | backup | (secret) | Backups bucket secret key. |
| `BACKUP_INTERVAL_HOURS` | backup | 24 | Hours between dumps, counted from 03:00 UTC (24 = daily, 6 = four a day). |
| `BACKUP_RETENTION_DAYS` | backup | 14 | Dumps older than this many days are deleted. |
| `RCLONE_S3_FORCE_PATH_STYLE` | backup | false | Railway Buckets use virtual-hosted URLs. |
| `HOST` | agentes | :: | Listen on IPv4 and IPv6 so the computer service reaches the app over the private network. |
| `PORT` | agentes | 3000 | Port of the web app, API and WebSockets (healthcheck and public domain target). |
| `S3_BUCKET` | agentes | - | Files bucket name. |
| `S3_REGION` | agentes | - | Files bucket region. |
| `TELEMETRY` | agentes | off | Daily anonymous usage counts to agentes.chat (on/off). Off by default in this template. |
| `PUBLIC_URL` | agentes | - | Exact address people open (sign-in cookies, allowed origin, links). Change it when you add a custom domain. |
| `S3_ENDPOINT` | agentes | - | Railway Bucket for uploaded files, attachments and artifacts. |
| `DATABASE_URL` | agentes | - | Postgres (with pgvector) in this project. |
| `S3_PATH_STYLE` | agentes | false | Railway Buckets use virtual-hosted URLs. |
| `AGENTES_SECRET` | agentes | (secret) | Master secret: signs sessions and encrypts stored provider keys. Generated; back it up and never change it. |
| `S3_ACCESS_KEY_ID` | agentes | - | Files bucket access key. |
| `HOST_COMPUTER_TOKEN` | agentes | (secret) | Shared secret that connects the computer service as the agents' computer. Generated. |
| `S3_SECRET_ACCESS_KEY` | agentes | (secret) | Files bucket secret key. |
| `AGENTES_OWNER_CLAIM_TOKEN` | agentes | (secret) | Only {PUBLIC_URL}/owner#claim={this token} can create the first (owner) account. Generated; 20-200 chars of A-Z a-z 0-9 _ -. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres (the image includes pgvector, which agentes.chat's first migration enables). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Volume:** `/home/agent`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Tags:** team-chat, slack-alternative, ai-agents, claude, codex · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ai-team-chat-for-humans-and-agents-self-)
