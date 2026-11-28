# Deploy Mattermost on Railway

Team chat on Postgres 17, system admin created on first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mattermost-team)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/mattermost-team?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=mattermost-team)

[Mattermost](https://mattermost.com/) is an open-source team chat platform, the self-hosted alternative to Slack. Teams get channels, threads, direct messages, file sharing, search, integrations, bots and webhooks, with desktop and mobile apps. This template runs Mattermost Team Edition 12.0.2 from the official image on its own Postgres 17. It creates the system admin on first boot and keeps public sign-up closed.

The stack is two services: Mattermost and Postgres.

- **Upstream's image, pinned.** Mattermost runs the official `mattermost/mattermost-team-edition` image at a fixed release (12.0.2), not `latest`. A thin wrapper ([source](https://github.com/two-workspaces/mattermost)) adds one start script, nothing else.
- **System admin on first boot.** The admin is created through Mattermost's own `mmctl` from `MM_ADMIN_EMAIL`, `MM_ADMIN_USERNAME` and the generated `MM_ADMIN_PASSWORD`. Nobody can claim the server by signing up first, and open sign-up stays off: new people join through invite links.
- **Settings that stick.** Mattermost keeps its configuration in Postgres instead of a file in the container, so changes you make in the System Console survive redeploys.
- **Files on a volume.** Uploads, images and plugins are stored on a volume at `/mattermost/data`.
- **Real-time over WebSockets.** Messages, typing indicators and notifications stream live over your Railway domain.
- **Footprint.** Mattermost idles at about 530 MB of RAM and Postgres at about 80 MB, so use the Hobby plan or higher.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mattermost | [two-workspaces/mattermost](https://github.com/two-workspaces/mattermost) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Mattermost | 8065 | HTTP port Mattermost listens on - leave as is. |
| `MM_CONFIG` | Mattermost | - | Keeps Mattermost's configuration in Postgres, so System Console changes survive redeploys. |
| `MM_ADMIN_EMAIL` | Mattermost | - | Email of the system admin created on the first boot. |
| `MM_ADMIN_PASSWORD` | Mattermost | (secret) | System admin password, generated at deploy time and used on the first boot only. Change it in Mattermost afterwards (Profile > Security). |
| `MM_ADMIN_USERNAME` | Mattermost | (secret) | Username of the system admin created on the first boot. |
| `MM_SQLSETTINGS_DATASOURCE` | Mattermost | - | Postgres connection (private network) |
| `MM_SQLSETTINGS_DRIVERNAME` | Mattermost | postgres | Database driver - leave as is. |
| `MM_SERVICESETTINGS_SITEURL` | Mattermost | - | Public URL Mattermost builds links with. Change it if you add a custom domain. |
| `POSTGRES_DB` | Postgres | mattermost | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Healthcheck:** `/api/v4/system/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/mattermost/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/mattermost-team)
