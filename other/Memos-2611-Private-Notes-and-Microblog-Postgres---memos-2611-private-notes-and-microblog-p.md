# Deploy Memos 26.11 Private Notes and Microblog (Postgres) on Railway

Self-hosted note-taking and microblog; admin preset, sign-up closed.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/memos-2611-private-notes-and-microblog-p)

## About

Memos is a lightweight, open-source note-taking service: write short Markdown notes in a timeline, tag them, attach files, and keep them private or share them. This template runs Memos 26.11 on PostgreSQL 18 with an administrator account created on the first start and public sign-up switched off.

Memos is a single Go binary. On a fresh instance the first visitor can create the administrator account, which is a race on a public URL. Memos 26 supports declarative configuration applied at startup, after the database migration and before the server answers requests. This template writes that configuration from your variables: an `admin` account with a generated password and self-registration turned off.

Notes and settings live in PostgreSQL. Attachments use Memos' default local storage on a Railway volume; you can switch to S3 storage in the settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Memos | [baranberkay96/memos-railway](https://github.com/baranberkay96/memos-railway) (branch: main) (root: /services/memos) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Memos | 5230 | Port Memos listens on. |
| `MEMOS_DSN` | Memos | - | Postgres on the private network. |
| `MEMOS_DRIVER` | Memos | postgres | Database driver. |
| `MEMOS_LOG_LEVEL` | Memos | info | Log level (debug, info, warn, error). |
| `MEMOS_INSTANCE_URL` | Memos | - | Public URL of Memos. Change it when you add a custom domain. |
| `MEMOS_ADMIN_PASSWORD` | Memos | (secret) | Password of the 'admin' account (12+ characters), applied on the first start. |
| `MEMOS_ALLOW_REGISTRATION` | Memos | false | true: anyone who opens the site can create an account. false: only the admin adds users. |
| `MEMOS_ADMIN_LOGIN_VERSION` | Memos | (secret) | Raise by 1 and redeploy to re-apply MEMOS_ADMIN_PASSWORD (password reset). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL (Memos uses MEMOS_DSN). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/opt/memos`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** memos, notes, microblog, markdown, knowledge-base · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/memos-2611-private-notes-and-microblog-p)
