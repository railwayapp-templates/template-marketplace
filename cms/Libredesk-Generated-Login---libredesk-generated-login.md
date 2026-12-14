# Deploy Libredesk (Generated Login) on Railway

Customer support desk: shared email inbox, live chat, SLAs, help center

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/libredesk-generated-login)

## About

Libredesk is an open-source customer support desk in a single Go binary. It gives a team a shared inbox for email, a live chat widget, assignment rules, SLAs, macros, automations, canned replies, a help center and reports. Your support data stays in your own Postgres.

This template runs Libredesk v2.10.0 from the official `libredesk/libredesk` image with three services:

- **Libredesk**: the app and its web UI, the only service with a public URL. Uploaded attachments live on a volume at `/libredesk/uploads`.
- **Postgres**: conversations, contacts, settings and users.
- **Redis**: queues and cache, with persistence on.

The image is pinned to a release tag, so a redeploy never pulls a surprise upgrade. The encryption key, database and Redis passwords, and the admin password are all generated at deploy time. Every boot runs the upstream install (first boot only) and upgrade steps, and the service stops if a migration fails instead of starting on a broken schema.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.1` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Libredesk | `libredesk/libredesk:v2.10.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | Redis | - | Private connection string. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |
| `POSTGRES_DB` | Postgres | libredesk | Database name. |
| `DATABASE_URL` | Postgres | - | Private connection string. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `PORT` | Libredesk | 9000 | Pinned: Railway injects PORT=8080 on image services and health checks against PORT; the domain targets 9000. |
| `LIBREDESK_APP__ENV` | Libredesk | prod | prod disables dev colour logging. |
| `LIBREDESK_DB__HOST` | Libredesk | - | Postgres private host. |
| `LIBREDESK_DB__PORT` | Libredesk | 5432 | Postgres port. |
| `LIBREDESK_DB__USER` | Libredesk | (secret) | Postgres user. |
| `LIBREDESK_REDIS__URL` | Libredesk | - | Redis private URL (overrides address/user/password). |
| `LIBREDESK_DB__DATABASE` | Libredesk | - | Postgres database. |
| `LIBREDESK_DB__PASSWORD` | Libredesk | (secret) | Postgres password. |
| `LIBREDESK_DB__SSL_MODE` | Libredesk | disable | Private network only, so TLS is off. |
| `LIBREDESK_APP__LOG_LEVEL` | Libredesk | info | debug, info, warn, error. |
| `LIBREDESK_UPLOAD__PROVIDER` | Libredesk | fs | fs (volume at /libredesk/uploads) or s3. |
| `LIBREDESK_APP__CHECK_UPDATES` | Libredesk | false | Update banner check. Off: the image is pinned, upgrade by bumping the tag. |
| `LIBREDESK_APP__ENCRYPTION_KEY` | Libredesk | - | Exactly 32 chars. Encrypts stored inbox credentials and signs sessions. Back it up: changing it makes saved IMAP/SMTP passwords unreadable. |
| `LIBREDESK_APP__SERVER__ADDRESS` | Libredesk | 0.0.0.0:9000 | HTTP bind address. |
| `LIBREDESK_SYSTEM_USER_PASSWORD` | Libredesk | (secret) | Password for the seeded System admin. Log in with email System. Needs upper, lower, number and a symbol (the suffix guarantees it). Only read on first boot; changing it later does nothing, use ./libredesk --set-system-user-password. |
| `LIBREDESK_UPLOAD__FS__UPLOAD_PATH` | Libredesk | uploads | Relative to /libredesk, which is the volume mount parent. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/usr/bin/tini -g -- /usr/local/bin/wrapper.sh postgres -p 5432 -c listen_addresses=*`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "./libredesk --install --idempotent-install --yes && ./libredesk --upgrade --yes && exec ./libredesk"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/libredesk/uploads`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/libredesk-generated-login)
