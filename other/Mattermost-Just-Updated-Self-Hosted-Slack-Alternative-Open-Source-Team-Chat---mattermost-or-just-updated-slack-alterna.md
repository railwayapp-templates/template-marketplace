# Deploy Mattermost | (Just Updated) Self-Hosted Slack Alternative, Open Source Team Chat on Railway

Mattermost self-hosted Slack alternative: admin seeded, files on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mattermost-or-just-updated-slack-alterna)

## About

Mattermost Team Edition is an open-source, self-hosted Slack alternative: channels, threads, direct messages, file sharing, search, integrations and mobile and desktop clients, running on infrastructure you control. This template deploys Mattermost with the system administrator account already created, because a stock Mattermost deploy contains no user and hands the `system_admin` role to whoever opens the URL first. The deploy form has no fields to fill.

This template runs Mattermost Team Edition on the 12 line as two services: the server itself with its file store on a persistent volume, and PostgreSQL 19 (the `postgres:19-alpine` image) for messages, channels, users and the server configuration. The Mattermost image is rebuilt weekly from upstream's newest stable 12.x.y, so a redeploy picks up patch releases without any change to the template. The administrator is created while the server is still bound to loopback, so the first request the public URL ever answers is against a claimed instance, and the password is re-applied on every boot, which makes a redeploy a working password reset. The volume's ownership is repaired before the server starts, because Railway mounts volumes as root while the Mattermost image runs as an unprivileged user. Plugins and the search index live on that same volume, and the server configuration is stored in PostgreSQL so System Console changes survive a redeploy.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `mattermost` service)
- Private URL: `http://mattermost.railway.internal:8080`
- Credentials: the variables `MM_ADMIN_EMAIL` and `MM_ADMIN_PASSWORD`, set on the `mattermost` service
- Auth: `POST /api/v4/users/login` with JSON `{"login_id","password"}` returns the session token in the `Token` response header; send it as `Authorization: Bearer TOKEN`. Without it every write answers `401`
- Health: `GET /api/v4/system/ping` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mattermost | `ghcr.io/bon5co/mattermost-railway:12` | Web service |
| postgres | `postgres:19-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MM_ADMIN_PASSWORD` | mattermost | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/api/v4/system/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/mattermost/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mattermost-or-just-updated-slack-alterna)
