# Deploy Docmost on Railway

Docmost wiki and docs, pinned release, owner account ready on boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docmost-wiki)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/docmost-wiki?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=docmost-wiki)

[Docmost](https://docmost.com/) is the open-source wiki and documentation platform, an alternative to Confluence and Notion: real-time collaborative editing, spaces with their own permissions, page history, comments, diagrams and full-text search. This template runs Docmost's official image on a pinned release and creates the workspace with your account as owner on first boot, so the setup page is never open to whoever finds the URL first.

The stack is three services: Docmost, Postgres and Redis.

- **Owner ready on boot.** The first boot creates the workspace and its owner from your email and a generated password. Log in and invite your team.
- **A pinned release.** Docmost, Postgres and Redis run fixed versions, so a redeploy never pulls in an untested upgrade. Docmost migrates its database on start, so bumping the image tag is the whole upgrade.
- **Attachments that persist.** Uploads live on a volume on the Docmost service; pages live in Postgres.
- **Private by default.** Only Docmost has a public address. Postgres and Redis are on the private network, and both require a password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Docmost | `ghcr.io/two-workspaces/docmost:eea3a5a` | Web service |
| Redis | `redis:8.10.2-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | docmost | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Docmost | 3000 | Port Docmost listens on - leave as is |
| `APP_URL` | Docmost | - | Public URL used in links and emails - set it to your custom domain when you add one |
| `REDIS_URL` | Docmost | - | Redis - private network, leave as is |
| `APP_SECRET` | Docmost | (secret) | Signs sessions - auto-generated, keep it secret |
| `DATABASE_URL` | Docmost | - | Postgres - private network, leave as is |
| `DOCMOST_WORKSPACE` | Docmost | My Workspace | Workspace name, set on first boot only |
| `DOCMOST_ADMIN_EMAIL` | Docmost | - | Your email - the workspace owner's login, created on first boot |
| `DOCMOST_ADMIN_PASSWORD` | Docmost | (secret) | Owner password, set on first boot only - copy it from here to log in, then change it in Docmost |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data/storage`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no"`

**Category:** Other

[View on Railway →](https://railway.com/deploy/docmost-wiki)
