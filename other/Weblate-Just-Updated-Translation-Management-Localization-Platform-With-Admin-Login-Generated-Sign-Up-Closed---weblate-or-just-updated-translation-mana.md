# Deploy Weblate | (Just Updated) Translation Management, Localization Platform With Admin Login Generated, Sign-Up Closed on Railway

Weblate self-hosted translation management, localization platform, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/weblate-or-just-updated-translation-mana)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login and the database and Redis passwords are generated, the server cannot start without them, and the administrator exists before the first request. Weblate is a self-hosted continuous localization platform, an open-source alternative to Crowdin, Transifex and Lokalise for managing translations of software and documentation with Git integration, translation memory and quality checks.

This template runs three services: **weblate**, the official Weblate image (2026.11.2) pinned by digest through a thin wrapper, with a volume at `/app/data` that holds the secret key, translation repositories, backups and uploads; **database**, a PostgreSQL 18 instance with a volume at `/var/lib/postgresql` that holds projects, components, strings, translations and accounts; and **cache**, a Redis 8 instance with a volume at `/data` that holds the cache and the Celery task queue. One public domain serves the web interface and the REST API at `/api/`. The server listens on Railway's injected `PORT` (8080), and `GET /healthz/` answers 200.

**What the wrapper fixes.** Railway mounts volumes owned by root, and the upstream image runs as uid 1000 and refuses to start on a data directory it cannot write. The wrapper starts as root only long enough to hand the volume to uid 1000, then drops back to that user and runs the stock entrypoint, so the data survives a redeploy and nothing runs as root afterwards. It bakes in HTTPS, the proxy headers and the client-IP header (Railway's edge replaces the inbound `X-Forwarded-For`), the database and Redis ports, and closes public registration. It refuses to start without a 12-character administrator password, a database password and a Redis password, and upstream creates the administrator from `WEBLATE_ADMIN_EMAIL` and `WEBLATE_ADMIN_PASSWORD` at first boot. Checked on a Railway deploy: the generated login signs in, a write without it answers 401, and an anonymous request to create a user answers 401. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain and sign in as `admin` with `WEBLATE_ADMIN_PASSWORD`. Add a project, then a component that points at your Git repository; everything is stored in PostgreSQL and the data volume, so redeploys keep it. The first boot runs every database migration and takes a few minutes before the site answers.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `weblate` service)
- Private URL: `http://weblate.railway.internal:8080`
- Credentials: the variables `WEBLATE_ADMIN_EMAIL` and `WEBLATE_ADMIN_PASSWORD` on the `weblate` service (plain text; the username is `admin`, and `WEBLATE_ADMIN_EMAIL` is `admin@` plus the public domain)
- Auth: sign in at `/accounts/login/` (form fields `username`, `password`, `csrfmiddlewaretoken`) to get a session cookie. For REST writes under `/api/` send that cookie, a `Referer` header on the site's own origin, and an `X-CSRFToken` header whose value is the `csrfmiddlewaretoken` of any signed-in page. Weblate's personal API tokens (`Authorization: Token ...`) are issued from the profile once the account's identity is re-verified, so a session is the no-human path.
- Health: `GET /healthz/` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| weblate | `ghcr.io/bon5co/weblate-railway:2026.11.2@sha256:29d6567e40292b10a3035a1a20ef9a18806abccc9d4632190f056b75ecd2d4a3` | Web service |
| database | `postgres:18-alpine@sha256:ff64c9e3bdf8e2120107d3559de8db314e8305f7e38c5105903c6295876738ff` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | cache | (secret) |
| `POSTGRES_USER` | weblate | (secret) |
| `REDIS_PASSWORD` | weblate | (secret) |
| `POSTGRES_PASSWORD` | weblate | (secret) |
| `WEBLATE_ADMIN_PASSWORD` | weblate | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/weblate-or-just-updated-translation-mana)
