# Deploy Open Journal Systems | (Just Updated) Academic Journal Publishing With REST API, Admin Password Generated on Railway

Open Journal Systems (OJS) academic journal publishing, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-journal-systems-or-just-updated-aca)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator password and the security salt are generated, the database is wired in, the OJS installer runs by itself on first boot and the config, uploads and database sit on volumes. Open Journal Systems (OJS) is the open-source journal management and publishing system from the Public Knowledge Project: submissions, double-blind peer review, copyediting, production and online publication for academic journals, with a REST API.

This template runs two services: **ojs** (the application on one public domain, with a volume at `/data` holding `config.inc.php`, the private files directory and the public directory for journal logos and covers) and **mariadb** (MariaDB 11.8 with a volume at `/var/lib/mysql`). Journals, submissions, users and uploaded files survive redeploys.

**No default password.** Upstream's installer ships with the administrator `admin` / `admin`. This template installs OJS on first boot from the generated `OJS_ADMIN_PASSWORD`, so the account exists only with a 32-character password and the instance never answers to the default one. The wrapper refuses to start without a password of at least 12 characters. The first boot takes about two minutes while the installer creates the schema, so the service has no HTTP healthcheck; wait for the login page to answer 200.

**What the wrapper fixes for Railway.** Apache is moved onto Railway's injected `PORT` (upstream listens on 80) and told the request was https when the edge says so, so links and redirects stay on https. `config.inc.php` is moved onto the volume and linked back in, because upstream keeps it inside the image where a redeploy would lose the installed state. The Host-header allowlist (`allowed_hosts`) is set to your domain, Railway's healthcheck host and the private name, since OJS answers any other host with `400 Server host not allowed`. Sessions are no longer bound to the client IP (`session_check_ip` off), because Railway's edge address changes per request and would sign every user out on the next click. Railway ignores the upstream image's removal of the extra Apache MPM modules, so the entrypoint resets them to prefork before Apache starts. Upstream is OJS 3.5.0-6, pinned by digest.

**Using it.** Sign in at `https://YOUR_DOMAIN/index.php/index/login` as `admin` with `OJS_ADMIN_PASSWORD` (the username is fixed, it is not a template variable). No journal exists yet: create the first one from the site administration page or with the API call below, then open `https://YOUR_DOMAIN/index.php/JOURNAL_PATH/`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `ojs` service; journals live under `/index.php/JOURNAL_PATH/`, the site-wide REST API under `/index.php/index/api/v1`)
- Private URL: `http://ojs.railway.internal:8080`
- Credentials: the variable `OJS_ADMIN_PASSWORD` on the `ojs` service, for the fixed username `admin` (the username is not a template variable)
- Auth: a form login. `GET /index.php/index/login` returns a `csrfToken`; `POST /index.php/index/login/signIn` with `username`, `password`, `csrfToken` and a cookie jar answers `302` and starts a session. Writes to the REST API need that session cookie plus an `X-Csrf-Token` header, taken from the `csrfToken` in the page `GET /index.php/index/admin/contexts`. A write with no session answers `403`, and so does a write with a wrong token. A login with a wrong password does not redirect and answers `200`.
- Health: `GET /index.php/index/login` returns 200 (about two minutes after the first deploy starts, while the installer runs)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ojs | `ghcr.io/bon5co/ojs-railway:3.5.0-6@sha256:8449c67dd692e7b688a4f697dfefa5a73f6fc61bcd3068afcc0ec28b98593d56` | Web service |
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `OJS_DB_PASSWORD` | ojs | (secret) |
| `OJS_ADMIN_PASSWORD` | ojs | (secret) |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=ojs MARIADB_USER=ojs; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/open-journal-systems-or-just-updated-aca)
