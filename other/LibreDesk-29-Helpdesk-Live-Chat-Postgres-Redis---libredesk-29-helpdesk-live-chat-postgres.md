# Deploy LibreDesk 2.9 (Helpdesk, Live Chat, Postgres, Redis) on Railway

Open-source omnichannel helpdesk: shared inbox, live chat, SLAs and CSAT.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/libredesk-29-helpdesk-live-chat-postgres)

## About

LibreDesk is an open-source, self-hosted customer support desk: a shared inbox for email and live chat, with teams, automation rules, SLAs, canned responses, CSAT surveys, a help center and reports. This template runs LibreDesk on Railway with Postgres, Redis and persistent attachment storage, and sets the admin password before the app goes online.

LibreDesk is a single Go binary with a Vue front end. It needs Postgres for conversations and settings, Redis for sessions, cache and queues, and storage for attachments. Installation creates a built-in "System" administrator; upstream's container either asks for its password interactively or gives it a random one that you then have to reset from a shell. This community template pins the official v2.9.2 image, installs the schema and the System admin with a generated, policy-compliant password before the port opens, runs schema upgrades on every start, replaces the default `localhost` root URL with your Railway domain, and keeps attachments on a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| LibreDesk | [baranberkay96/libredesk-railway](https://github.com/baranberkay96/libredesk-railway) (branch: main) (root: /services/libredesk) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL (LibreDesk uses the PG* variables). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by LibreDesk (sessions, cache, queues). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | LibreDesk | 9000 | Port LibreDesk listens on; the public domain points here. |
| `LIBREDESK_APP__ENV` | LibreDesk | prod | Application environment. |
| `LIBREDESK_DB__HOST` | LibreDesk | - | Postgres host (private network). |
| `LIBREDESK_DB__PORT` | LibreDesk | - | Postgres port. |
| `LIBREDESK_DB__USER` | LibreDesk | (secret) | Postgres user. |
| `LIBREDESK_REDIS__URL` | LibreDesk | - | Redis for sessions, cache and queues. |
| `LIBREDESK_DB__DATABASE` | LibreDesk | - | Postgres database. |
| `LIBREDESK_DB__PASSWORD` | LibreDesk | (secret) | Postgres password. |
| `LIBREDESK_DB__SSL_MODE` | LibreDesk | disable | TLS to Postgres (private network). |
| `LIBREDESK_APP__LOG_LEVEL` | LibreDesk | info | Log level (debug, info, warn, error). |
| `LIBREDESK_UPLOAD__PROVIDER` | LibreDesk | fs | Attachments are stored on the service volume. |
| `LIBREDESK_APP__CHECK_UPDATES` | LibreDesk | true | Show a notice in the admin when a new LibreDesk release is out. |
| `LIBREDESK_APP__ENCRYPTION_KEY` | LibreDesk | - | Encrypts stored inbox and integration credentials. Exactly 32 chars; never change it. |
| `LIBREDESK_SYSTEM_USER_PASSWORD` | LibreDesk | (secret) | Password of the 'System' admin (10-72 chars, upper/lower/digit/special). Change it here and redeploy. |
| `LIBREDESK_UPLOAD__FS__UPLOAD_PATH` | LibreDesk | uploads | Upload folder (the volume at /libredesk/uploads). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/libredesk/uploads`

**Category:** Other · **Tags:** libredesk, helpdesk, customer-support, live-chat, shared-inbox · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/libredesk-29-helpdesk-live-chat-postgres)
