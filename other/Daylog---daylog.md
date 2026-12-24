# Deploy Daylog on Railway

Collaborative notes, boards and image uploads with Postgres and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/daylog)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/daylog?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=daylog)

[Daylog](https://github.com/artifacts-oss/daylog) is a collaborative notebook for writing notes, arranging boards and sharing pages. You can paste images into a note and work on it with your team.

Set `ADMIN_EMAIL` to an address you control before deployment. Open the Daylog domain and sign in with that email (default `admin@example.com`) and the generated `ADMIN_PASSWORD` in the Daylog service variables. Change both in your profile after first sign-in. Editing the variables later will not reset an existing account.

Daylog creates the administrator before serving requests. A separate generated `SETUP_TOKEN` protects first-run setup. Keep registration closed for a private workspace. Check sharing permissions before sending a link.

Email is optional. Configure the upstream SMTP settings for delivery. [Railway allows SMTP on Pro and higher plans](https://docs.railway.com/networking/outbound-networking). For a custom domain update `NEXT_PUBLIC_APP_URL` to its HTTPS URL without a trailing slash.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:7.4.12-alpine` | Database |
| Postgres | `postgres:16.16-alpine` | Database |
| Daylog | [two-workspaces/daylog](https://github.com/two-workspaces/daylog) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | Redis | - | Private Redis URL. |
| `REDIS_PASSWORD` | Redis | (secret) | Private Redis password. |
| `POSTGRES_DB` | Postgres | daylog | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |
| `PORT` | Daylog | 3000 | Daylog HTTP port. Leave at 3000. |
| `REDIS_URL` | Daylog | - | Private Redis URL. |
| `ADMIN_EMAIL` | Daylog | admin@example.com | Initial administrator email. Set your own before deploying. |
| `SETUP_TOKEN` | Daylog | (secret) | Protects setup before the first administrator exists. |
| `DATABASE_URL` | Daylog | - | Private Postgres URL. |
| `ADMIN_PASSWORD` | Daylog | (secret) | Initial administrator password. Change it in Daylog after sign-in. |
| `NEXT_PUBLIC_APP_URL` | Daylog | - | Public HTTPS URL without a trailing slash. |
| `ENCRYPTION_MASTER_KEY` | Daylog | - | Back up this key. Keep it unchanged to retain access to encrypted notes. |

## Configuration

- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/daylog)
