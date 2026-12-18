# Deploy Owlee on Railway

Uptime monitor, status pages, error tracking, logs and web analytics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/owlee)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/owlee?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=owlee)

[Owlee](https://github.com/coollabsio/owlee) is a self-hosted uptime monitor, status page, error tracker, log and trace store, web analytics tool and link shortener from coolLabs, the team behind Coolify. This template runs Owlee 0.1.0 with a private PostgreSQL database on Railway.

Open the Railway domain and sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` from the Owlee service's Variables tab. Set your email before deploying; it defaults to `admin@example.com`. The template creates the owner (Owlee's root account) on the first start, before the first visitor arrives, so the public setup link is never shown and nobody else can claim the instance. Change the password in Owlee afterwards; editing the variables later does not reset an existing account.

Sign-up is closed. Add people with a workspace invite or in Admin > Users. Sign-in and ingest are rate limited per visitor address; the template tells Owlee how to read the visitor's address behind Railway's edge.

Owlee 0.1.0 is its first release. Each upgrade migrates the database forward with no way back, so back up Postgres before taking a template update.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.12-alpine` | Database |
| Owlee | [two-workspaces/owlee](https://github.com/two-workspaces/owlee) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | owlee | Database created on the first start. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network, for your own tools. |
| `POSTGRES_USER` | Postgres | (secret) | Private database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |
| `PORT` | Owlee | 8080 | Web port. Keep it in sync with the public domain. |
| `ADMIN_EMAIL` | Owlee | admin@example.com | Owner email, used only on the first start. Set it before deploying. |
| `OWLEE_APP_KEY` | Owlee | - | Encrypts saved secrets (base64 of 32 bytes). Keep it with your backups and never change it. |
| `ADMIN_PASSWORD` | Owlee | (secret) | Owner password, used only on the first start. Change it in Owlee afterwards. |
| `OWLEE_PROXY_HOPS` | Owlee | 2 | Railway's edge sends X-Forwarded-For as "visitor, edge", so the visitor is two hops back. Rate limits key on it. |
| `OWLEE_DATABASE_URL` | Owlee | - | Private Postgres connection. |
| `OWLEE_UPDATE_CHECK` | Owlee | false | New versions arrive as template updates, so the in-app update notice is off. |
| `OWLEE_PUBLIC_ORIGIN` | Owlee | - | The address people open. Change it when you add your own domain. |
| `OWLEE_TRUSTED_PROXIES` | Owlee | 100.64.0.0/10 | Railway's edge network, the only peer whose X-Forwarded-For Owlee reads. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health/ready`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability · **Languages:** Go, Dockerfile

[View on Railway →](https://railway.com/deploy/owlee)
