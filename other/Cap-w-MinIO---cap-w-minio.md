# Deploy Cap (w/ MinIO) on Railway

Loom alternative screen recorder, no 5 min limit, optional Resend email

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cap-w-minio)

## About

Cap is an open source screen recorder and video sharing platform, a Loom alternative. Record with the Cap desktop app for macOS, Windows or Linux, and get an instant share link with comments, transcripts and viewer analytics. This template runs the Cap Web server so the recordings and links live on your own Railway project.

Cap has two halves: the desktop recorder everyone installs from cap.so, and Cap Web, the server that stores recordings and serves share links. This template deploys Cap Web with everything it needs:

- **Cap Web**, the Next.js app (dashboard, share pages, desktop API)
- **MySQL** for accounts and video metadata
- **MinIO** for the video files, created and configured on first boot
- **Media Server** for processing, thumbnails and transcoding

On a self-hosted Cap server every account has the Pro features. There is no 5 minute limit on Instant Mode recordings, which is the limit free cap.so accounts hit.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Cap Web | `ghcr.io/capsoftware/cap-web@sha256:b93679f183fa5ce417e03d0b59dd9bdf094d5491cacf291dbada3fc024b82718` | Web service |
| MinIO | `pgsty/minio:RELEASE.2026-08-04T00-00-00Z` | Database |
| MediaServer | `ghcr.io/capsoftware/cap-media-server@sha256:f510bd041e7cc3cb4fcb2f89bef76967639f4e6af714553d439927f818ac76d8` | Worker |
| MySQL | `mysql:8.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Cap Web | 3000 | Port Cap Web listens on. |
| `WEB_URL` | Cap Web | - | Public URL. Paste this into Cap desktop: Settings > General > Self-host > Cap Server URL. |
| `DATABASE_URL` | Cap Web | - | Private MySQL connection. |
| `NEXTAUTH_URL` | Cap Web | - | Same as WEB_URL. |
| `S3_PATH_STYLE` | Cap Web | true | MinIO needs path-style URLs. |
| `CAP_AWS_BUCKET` | Cap Web | capso | Bucket for recordings (created automatically on first boot). |
| `CAP_AWS_REGION` | Cap Web | us-east-1 | S3 region (any value works with MinIO). |
| `RESEND_API_KEY` | Cap Web | (secret) | Optional. Resend API key (re_...) to email login codes. Leave empty and codes are printed in Cap Web's Deploy Logs instead (see LOGIN_CODES_URL). |
| `LOGIN_CODES_URL` | Cap Web | (secret) | Not read by Cap. Without Resend, open this link, then Deployments > View logs, and search 'Code:' for the newest sign-in code next to the user's email. |
| `NEXTAUTH_SECRET` | Cap Web | (secret) | Session signing secret. |
| `CAP_AWS_ENDPOINT` | Cap Web | - | S3 endpoint. |
| `MEDIA_SERVER_URL` | Cap Web | - | Media server address. |
| `CAP_AWS_ACCESS_KEY` | Cap Web | - | MinIO access key. |
| `CAP_AWS_BUCKET_URL` | Cap Web | - | Public bucket URL. |
| `CAP_AWS_SECRET_KEY` | Cap Web | (secret) | MinIO secret key. |
| `RESEND_FROM_DOMAIN` | Cap Web | - | Optional. A domain verified in Resend, e.g. example.com. Codes are sent from auth@<this domain>. Needs RESEND_API_KEY too. |
| `S3_PUBLIC_ENDPOINT` | Cap Web | - | S3 endpoint browsers use. |
| `S3_INTERNAL_ENDPOINT` | Cap Web | - | S3 endpoint Cap Web uses internally. |
| `DATABASE_ENCRYPTION_KEY` | Cap Web | - | Encrypts stored credentials (64 hex chars). |
| `MEDIA_SERVER_WEBHOOK_URL` | Cap Web | - | Where the media server calls back. |
| `MEDIA_SERVER_WEBHOOK_SECRET` | Cap Web | (secret) | Shared secret with the media server. |
| `PORT` | MinIO | - | Port MinIO listens on. |
| `MINIO_ROOT_USER` | MinIO | (secret) | MinIO access key (generated per deploy). |
| `MINIO_PUBLIC_HOST` | MinIO | - | Public hostname (browsers stream videos from here). |
| `MINIO_PUBLIC_PORT` | MinIO | 443 | Public port. |
| `MINIO_PRIVATE_HOST` | MinIO | - | Private hostname. |
| `MINIO_PRIVATE_PORT` | MinIO | 9000 | Internal port. |
| `MINIO_ROOT_PASSWORD` | MinIO | (secret) | MinIO secret key (generated per deploy). |
| `MINIO_PUBLIC_ENDPOINT` | MinIO | - | Public S3 endpoint. |
| `MINIO_PRIVATE_ENDPOINT` | MinIO | - | Private S3 endpoint. |
| `PORT` | MediaServer | 3456 | Port the media server listens on. |
| `MEDIA_SERVER_WEBHOOK_SECRET` | MediaServer | (secret) | Shared secret for media server callbacks to Cap Web. |
| `MYSQLHOST` | MySQL | - | Private hostname. |
| `MYSQLPORT` | MySQL | 3306 | Port. |
| `MYSQLUSER` | MySQL | root | User. |
| `MYSQL_URL` | MySQL | - | Private connection URL used by Cap Web. |
| `MYSQLDATABASE` | MySQL | - | Database name. |
| `MYSQLPASSWORD` | MySQL | (secret) | Password. |
| `MYSQL_DATABASE` | MySQL | railway | Database name. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL. |

## Configuration

- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "exec minio server --address [::]:$MINIO_PRIVATE_PORT $RAILWAY_VOLUME_MOUNT_PATH"`
- **Healthcheck:** `/minio/health/live`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/cap-w-minio)
