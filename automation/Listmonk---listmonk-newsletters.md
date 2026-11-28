# Deploy Listmonk on Railway

Newsletters and mailing lists on Postgres 17, admin created on first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/listmonk-newsletters)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/listmonk-newsletters?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=listmonk-newsletters)

[listmonk](https://listmonk.app/) is a fast, self-hosted newsletter and mailing list manager. It handles subscribers, lists, segments, campaign templates, scheduled sends, opt-in, unsubscribes, bounces and analytics from one Go binary. This template runs listmonk 6.2.0 from the official image on its own Postgres 17, creates the admin account on first boot and points every link listmonk sends out at your Railway domain.

The stack is two services: listmonk and Postgres.

- **Upstream's image, pinned.** listmonk runs the official `listmonk/listmonk` image at a fixed release (6.2.0), not `latest`. A thin wrapper ([source](https://github.com/two-workspaces/listmonk)) adds one start script and the Postgres client, nothing else.
- **Admin on first boot.** The database is installed on the first start and the super admin `admin` is created with the generated `LISTMONK_ADMIN_PASSWORD`, so the public URL never shows an open setup page.
- **Links that work.** listmonk keeps its root URL in the database and installs it as `http://localhost:9000`, which would break unsubscribe, tracking and archive links. The first boot sets it to your Railway domain. Later changes in Settings are kept.
- **Migrations on every start.** `listmonk --upgrade` runs before the server starts, so bumping the image version upgrades the database too.
- **Uploads on a volume.** Images you upload for campaigns are stored on a volume at `/listmonk/uploads` and served from your domain.
- **Small.** listmonk idles at about 65 MB of RAM and Postgres at about 50 MB, so the stack fits the Free plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.12-alpine` | Database |
| listmonk | [two-workspaces/listmonk](https://github.com/two-workspaces/listmonk) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | listmonk | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `TZ` | listmonk | Etc/UTC | Time zone for logs and scheduled campaigns |
| `PORT` | listmonk | 9000 | HTTP port listmonk listens on - leave as is. |
| `LISTMONK_db__host` | listmonk | - | Postgres host (private network) |
| `LISTMONK_db__port` | listmonk | 5432 | Postgres port |
| `LISTMONK_db__user` | listmonk | (secret) | Postgres user |
| `LISTMONK_ADMIN_USER` | listmonk | (secret) | Super admin username, created on the first boot only. |
| `LISTMONK_app__address` | listmonk | :9000 | Listen address (all interfaces, port 9000) - leave as is. |
| `LISTMONK_db__database` | listmonk | - | Postgres database |
| `LISTMONK_db__password` | listmonk | (secret) | Postgres password |
| `LISTMONK_db__ssl_mode` | listmonk | disable | Private network, no TLS needed |
| `LISTMONK_ADMIN_PASSWORD` | listmonk | (secret) | Super admin password, generated at deploy time and used on the first boot only. Change it in listmonk afterwards (Users). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/listmonk/uploads`

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/listmonk-newsletters)
