# Deploy Teedy on Railway

Document management: scans read with OCR, full-text search, tags, sharing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teedy-document-management)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teedy-document-management?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=teedy)

[Teedy](https://github.com/sismics/docs) is an open-source document manager for people and small teams. You upload PDFs, scans, photos and Office files, it reads the text in them, scans included, and you find them again by any word. Tags, sharing links, users, groups and approval workflows are built in. This template runs the official image, pinned to release 1.12, with Postgres.

- **No default login.** Teedy starts with the public password `admin`/`admin`. Here the password of `admin` is generated and set before the first request is answered, and Teedy doesn't open without it.
- **Security fixes on top of 1.12.** In 1.12 anyone who knows a document's address can open it without signing in ([CVE-2026-142322](https://nvd.nist.gov/vuln/detail/CVE-2026-142322)); this image closes that. It also refuses changes sent from other websites ([CVE-2024-54851](https://nvd.nist.gov/vuln/detail/CVE-2024-54851)) and makes an address wait after ten failed sign-ins.
- **Text recognition that fits a small server.** Files are read in turn, with far less memory per page than the stock image needs, and a restart in the middle loses none of them.
- **Two services, two volumes.** Teedy keeps the files, encrypted, and the search index on its volume. Postgres is reachable only inside the project.
- **A clear page instead of a crash loop.** If a variable is wrong, or Postgres doesn't answer, the domain says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.12-alpine` | Database |
| Teedy | `ghcr.io/two-workspaces/teedy:dd33c29` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | teedy | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |
| `PORT` | Teedy | 8080 | Port Teedy listens on; the Railway domain points here. Leave it at 8080. |
| `DATABASE_URL` | Teedy | - | Postgres on the private network; leave as is. |
| `DATABASE_USER` | Teedy | (secret) | Database user from Postgres; leave as is. |
| `DOCS_BASE_URL` | Teedy | - | Address people open Teedy at, used in the links it emails. For a custom domain, enter https:// and that domain. |
| `DOCS_SMTP_PORT` | Teedy | - | Optional: SMTP port, for example 587. |
| `DATABASE_PASSWORD` | Teedy | (secret) | Database password from Postgres; leave as is. |
| `DOCS_GLOBAL_QUOTA` | Teedy | - | Optional: the most bytes all users together may store, for example 4000000000. Set it a little below the size of your volume. |
| `DATABASE_POOL_SIZE` | Teedy | 10 | Most database connections at a time. |
| `DOCS_SMTP_HOSTNAME` | Teedy | - | Optional: SMTP server for password resets and reminders. Railway allows outbound SMTP on the Pro plan and up. |
| `DOCS_SMTP_PASSWORD` | Teedy | (secret) | Optional: SMTP password. |
| `DOCS_SMTP_USERNAME` | Teedy | (secret) | Optional: SMTP user name. |
| `TEEDY_ADMIN_PASSWORD` | Teedy | (secret) | Password of the user admin (12 to 50 characters). Generated; read it here to sign in. Giving it a new value later resets the password. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/app`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/teedy-document-management)
