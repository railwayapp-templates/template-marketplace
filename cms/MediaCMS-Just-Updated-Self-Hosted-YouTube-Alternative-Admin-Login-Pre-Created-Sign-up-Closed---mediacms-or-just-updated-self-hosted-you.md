# Deploy MediaCMS | (Just Updated) Self-Hosted YouTube Alternative, Admin Login Pre-Created, Sign-up Closed on Railway

MediaCMS self-hosted video CMS, YouTube alternative with HLS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mediacms-or-just-updated-self-hosted-you)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the secret key, the database password and the Redis password are generated, the admin account exists before the site is reachable, and public sign-up is closed. MediaCMS is an open-source video and media CMS with uploads, transcoding to adaptive HLS, playlists, categories, comments and a REST API, a self-hosted alternative to YouTube and Vimeo.

This template runs three services: **mediacms**, the official MediaCMS image (release v9.6.1) pinned by digest in a thin wrapper, which owns the one public domain on port 8080 with an HTTP healthcheck at `/` and a volume at `/home/mediacms.io/mediacms/media_files` for uploads and encoded renditions; **database**, PostgreSQL 17 with a volume at `/var/lib/postgresql`; and **redis**, Redis 8 (celery broker and cache) with a volume at `/data`.

**What the wrapper fixes.** Stock MediaCMS needs four containers from one image (migrations, web, celery beat, celery worker) sharing volumes, which Railway cannot attach to more than one service, and it leaves public registration open. The wrapper keeps the image's own single-container mode (nginx, gunicorn, celery and migrations under supervisord), points nginx at Railway's injected port, caps celery's process count so it does not size itself from the host's cores, creates the `admin` account with the generated `ADMIN_PASSWORD`, and closes sign-up: the sign-up page says so and a POST to it answers 403. Redeploys keep the admin, the media and the database.

**Using it.** Open your domain and sign in as `admin` with `ADMIN_PASSWORD`. An agent uses the API instead: HTTP basic auth with the user name `admin` and `ADMIN_PASSWORD` against `/api/v1`. E-mail delivery is off. The first start migrates the database and takes about one minute; video encoding is CPU-bound and runs in the same container.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `mediacms` service)
- Private URL: `http://mediacms.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `mediacms` service (plain text; user name `admin`); `ADMIN_EMAIL` is the admin e-mail address
- Auth: the API takes HTTP basic auth with the user name `admin` and `ADMIN_PASSWORD` (`curl -u "admin:$ADMIN_PASSWORD"`); writes answer 403 without it
- Health: `GET /` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mediacms | `ghcr.io/bon5co/mediacms-railway:9.6.1@sha256:dbe05edf3bbb49076d73955d55896d910afa1eba31152cb095821cfeb44176ef` | Web service |
| database | `postgres:17@sha256:b60e90042aa6b8dbecd58e224b3e36114dbf8ad754465264c2476ad58a86e45c` | Database |
| redis | `redis:8.2.1-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET_KEY` | mediacms | (secret) |
| `POSTGRES_USER` | mediacms | (secret) |
| `ADMIN_PASSWORD` | mediacms | (secret) |
| `POSTGRES_PASSWORD` | mediacms | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/mediacms.io/mediacms/media_files`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/mediacms-or-just-updated-self-hosted-you)
