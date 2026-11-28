# Deploy Kimai | (Just Updated) Time Tracking App with REST API, Admin and API Token Generated on Railway

Kimai time tracking app with REST API, admin and API token preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kimai-or-just-updated-time-tracking-app-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the database password, the administrator's password and an API access token are generated, the administrator account `admin` is created at first boot, the API token is seeded for it, and the database and uploaded files sit on volumes. Kimai is the open-source, self-hosted time-tracking application for freelancers and teams, with timesheets, projects, customers, invoices, reports and a REST API.

This template runs two services: **kimai**, the upstream Kimai 2.72.0 image (pinned by digest) through a thin wrapper, and **mariadb**, a pinned MariaDB 11.8 with a volume at `/var/lib/mysql`. The kimai service has its own volume at `/opt/kimai/var/data` for the persisted application secret, uploads and invoice files. Both volumes survive redeploys, so customers, projects, timesheets and users persist. The service listens on Railway's injected `PORT`, and the healthcheck is `GET /en/login`.

**What the wrapper fixes.** Kimai's REST API accepts only access tokens that a signed-in person creates in the web interface, so a fresh deploy has no API credential until someone clicks through the settings. The wrapper seeds one access token for the administrator from the generated `KIMAI_API_TOKEN` once the database is installed, so an agent can call `/api/*` from the first request. It also binds Apache to Railway's injected `PORT`, refuses to start without an administrator password, and re-enables the Apache module Railway otherwise drops.

**Using it.** Sign in at the public URL as `admin` with the value of `ADMINPASS`, or call the API with `KIMAI_API_TOKEN` as a Bearer token. The administrator's address is the placeholder `admin@example.com`; change it in the profile settings. Kimai has no public registration route; further users are created by the administrator. Outgoing email is not configured; add the upstream `MAILER_URL` and `MAILER_FROM` variables described in the Kimai documentation to enable password resets and notifications.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `kimai` service)
- Private URL: `http://kimai.railway.internal:8080`
- Credentials: the variables `ADMINPASS` (web login for the user `admin`) and `KIMAI_API_TOKEN` (API access token) on the `kimai` service; `DATABASE_URL` is the database connection and is not a login
- Auth: send `Authorization: Bearer KIMAI_API_TOKEN (the value of the variable)` on every `/api/*` call. A request with no token or a wrong token answers 401. Public sign-up does not exist.
- Health: `GET /en/login` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |
| kimai | `ghcr.io/bon5co/kimai-railway:2.72.0@sha256:ebe85f28cf6625baf247022d866662eb66a5294f92ce4ed4cec28af40d7226ee` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |
| `KIMAI_API_TOKEN` | kimai | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=kimai MARIADB_USER=kimai; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/en/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/kimai/var/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/kimai-or-just-updated-time-tracking-app-)
