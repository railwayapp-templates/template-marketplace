# Deploy Easy!Appointments | (Just Updated) Online Appointment Scheduling With REST API, Admin Password Generated on Railway

Easy!Appointments online appointment scheduling and booking, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/easyappointments-or-just-updated-online-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator password is generated, the database is wired in, the Easy!Appointments installer runs by itself on first boot, and uploads, backups and the database sit on volumes. Easy!Appointments is an open-source, self-hosted appointment scheduler: a public booking page for customers, calendars for providers and secretaries, services, working plans, email notifications, Google Calendar sync and a REST API.

This template runs two services: **easyappointments** (the application on one public domain, with a volume at `/var/www/html/storage` holding uploads, backups, logs and sessions) and **mariadb** (MariaDB 11.8 with a volume at `/var/lib/mysql`). Appointments, customers, services and settings survive redeploys.

**No wizard, no default login.** Upstream expects someone to open a browser and fill in an installation form. This template runs the same installer at first boot with the administrator `admin` and the generated `EA_ADMIN_PASSWORD` (32 characters), so the instance is never reachable half-installed. The wrapper refuses to start with a password under 12 characters. The healthcheck is the front page `/`, which answers `307` and then `503` until the installer has finished, so Railway marks the deploy live only once the administrator exists.

**What the wrapper fixes for Railway.** Apache is moved onto Railway's injected `PORT` (upstream listens on 80). The base URL is derived from the public domain, so booking links and emails use `https`. Sessions are no longer bound to the client IP (`sess_match_ip` off), because Railway's edge address changes per request and would sign every user out on the next click. The storage directory is reseeded and handed to the web user on every start, because a volume arrives root-owned and hides the `.htaccess` files that keep uploads and backups private. A half-finished install is cleared before a new one starts. Upstream is Easy!Appointments 1.6.1, pinned by digest.

**Using it.** Sign in at `https://YOUR_DOMAIN/index.php/login` as `admin` with `EA_ADMIN_PASSWORD` (the username is fixed, it is not a template variable). Customers book at `https://YOUR_DOMAIN/`. To send email notifications set the SMTP variables on the `easyappointments` service (`MAIL_PROTOCOL=smtp`, `MAIL_SMTP_HOST`, `MAIL_SMTP_PORT`, `MAIL_SMTP_USER`, `MAIL_SMTP_PASS`, `MAIL_SMTP_CRYPTO`); the application works without them.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `easyappointments` service; the REST API is under `/index.php/api/v1`)
- Private URL: `http://easyappointments.railway.internal:8080`
- Credentials: the variable `EA_ADMIN_PASSWORD` on the `easyappointments` service, for the fixed username `admin` (the username is not a template variable)
- Auth: HTTP Basic on the REST API, `Authorization: Basic base64(admin:EA_ADMIN_PASSWORD)` (`curl -u`). A request with no credentials, or with a wrong password, answers `401`, for reads and for writes alike.
- Health: `GET /` returns 200 (it answers 307 and then 503 for the few seconds the installer runs on the first boot)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |
| easyappointments | `ghcr.io/bon5co/easyappointments-railway:1.6.1@sha256:14408d86ccf9333368dfc2b3788e52cc46c865c1dd9e31b1675239958e703e28` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |
| `DB_PASSWORD` | easyappointments | (secret) |
| `EA_ADMIN_PASSWORD` | easyappointments | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=easyappointments MARIADB_USER=easyappointments; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/easyappointments-or-just-updated-online-)
