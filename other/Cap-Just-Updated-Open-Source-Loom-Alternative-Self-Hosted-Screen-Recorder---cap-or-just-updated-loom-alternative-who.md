# Deploy Cap | (Just Updated) Open Source Loom Alternative, Self-Hosted Screen Recorder on Railway

Self-hosted Cap screen recorder, Loom alternative, with MySQL and S3

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cap-or-just-updated-loom-alternative-who)

## About

**Built for an LLM agent to deploy and use.** Cap is the open source Loom alternative: record your screen, camera and microphone, get a shareable link in seconds, and keep every recording on infrastructure you own. This template runs the full self-hosted Cap stack on your own Railway project: the web app and API, the media server that transcodes recordings, MySQL 8 and S3-compatible object storage, with a fresh set of credentials generated for your deploy and nobody else's. The deploy form has no fields to fill.

The template deploys four services: **cap-web**, the official `cap-web` image (the Next.js app and API, the only service with a public domain); **mediaserver**, the official `cap-media-server` image (Cap's FFmpeg transcoding worker, private); **mysql**, the official `mysql` image on major line 8 with a volume at `/var/lib/mysql` and the `cap` database created at first boot; and **minio**, S3-compatible object storage for recordings with a volume at `/data`, running `pgsty/minio` (the community-maintained fork of MinIO, `latest` tag) because MinIO's own images on quay.io and Docker Hub can no longer be pulled anonymously. cap-web and mediaserver follow their `latest` tags, so a redeploy picks up the newest Cap release. The database credentials, the NextAuth secret, the media-server webhook secret, the 32-byte database encryption key and both storage root credentials are generated per deploy as Railway secrets, and no other deploy shares them. The web app talks to MySQL, MinIO and the media server over Railway's private network; browsers get presigned upload and playback URLs on MinIO's own public domain. On first boot the app runs its database migrations and creates its storage bucket itself, so there is nothing to provision by hand.

**Signing in.** Cap's login is passwordless: you enter an email address and Cap sends a six-digit code. With no SMTP configured, the code is printed to the cap-web deploy log (the `Code:` line), so the person or agent who deployed the project, and nobody else, can sign in. Add `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` and `SMTP_FROM` as variables on cap-web to send real email instead. To use an external S3 bucket instead of the bundled storage, point `CAP_AWS_ACCESS_KEY`, `CAP_AWS_SECRET_KEY`, `CAP_AWS_BUCKET`, `CAP_AWS_REGION` and `S3_PUBLIC_ENDPOINT` at it and remove the minio service.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `cap-web` service)
- Private URL: `http://cap-web.railway.internal:8080`
- Credentials: none are generated for users; sign-in is passwordless and the six-digit code is printed in the cap-web deploy log, which the person who deployed reads with the Railway CLI (no template variable holds it)
- Auth: `POST /api/auth/signin/email` with the form fields `csrfToken`, `email` and `callbackUrl` requests a code (302); `GET /api/auth/callback/email` with `email`, `token` (the code) and `callbackUrl` answers 302 and sets the session cookie, which is sent on every call under `/api/`
- Health: `GET /api/status` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mediaserver | `ghcr.io/capsoftware/cap-media-server:latest` | Worker |
| cap-web | `ghcr.io/capsoftware/cap-web:latest` | Web service |
| minio | `pgsty/minio:latest` | Database |
| mysql | `mysql:8` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MEDIA_SERVER_WEBHOOK_SECRET` | mediaserver | (secret) |
| `NEXTAUTH_SECRET` | cap-web | (secret) |
| `CAP_AWS_SECRET_KEY` | cap-web | (secret) |
| `MEDIA_SERVER_WEBHOOK_SECRET` | cap-web | (secret) |
| `MINIO_ROOT_USER` | minio | (secret) |
| `MINIO_ROOT_PASSWORD` | minio | (secret) |
| `MYSQL_ROOT_PASSWORD` | mysql | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c 'export HOSTNAME=0.0.0.0 CAP_AWS_BUCKET=cap CAP_AWS_REGION=us-east-1 S3_PATH_STYLE=true; exec node apps/web/server.js'`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'exec /usr/bin/docker-entrypoint.sh minio server /data --address ":$PORT" --console-address ":9001"'`
- **Healthcheck:** `/minio/health/live`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'export MYSQL_DATABASE=cap; exec docker-entrypoint.sh mysqld --max_connections=1000 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/cap-or-just-updated-loom-alternative-who)
