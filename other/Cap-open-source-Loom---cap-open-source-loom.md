# Deploy Cap (open-source Loom) on Railway

Open-source Loom alternative: record your screen and share a link instantly

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cap-open-source-loom)

## About

Cap is the open-source alternative to Loom. Record your screen, camera and microphone with the Cap desktop app for macOS or Windows, and share a link that plays instantly in any browser. Viewers can comment and react, and you can add transcripts and AI summaries. Your recordings stay in storage you own.

Cap is a Next.js web app with a separate ffmpeg media server. It keeps users and videos in MySQL and stores recordings in S3-compatible storage, and browsers upload and play them through presigned links. A self-hosted install needs generated secrets, a webhook secret shared with the media server, private networking between the services, and a way to log in: Cap signs you in with email codes.

This template runs the official web app and media server images pinned by digest, with MySQL 8.4 on a volume and your recordings in a private Railway Bucket. You can log in without setting up email, and strangers can't create accounts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Cap | `ghcr.io/capsoftware/cap-web@sha256:b93679f183fa5ce417e03d0b59dd9bdf094d5491cacf291dbada3fc024b82718` | Web service |
| MySQL | `mysql:8.4.13` | Database |
| MediaServer | `ghcr.io/capsoftware/cap-media-server@sha256:f510bd041e7cc3cb4fcb2f89bef76967639f4e6af714553d439927f818ac76d8` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Cap | 3000 | Port of the web app |
| `WEB_URL` | Cap | - | Public URL of Cap (auto-configured) |
| `DATABASE_URL` | Cap | - | MySQL connection (auto-configured) |
| `GROQ_API_KEY` | Cap | (secret) | Optional: Groq key for AI titles, summaries and chapters |
| `NEXTAUTH_URL` | Cap | - | Same as WEB_URL (auto-configured) |
| `S3_PATH_STYLE` | Cap | true | Path-style bucket URLs |
| `CAP_AWS_BUCKET` | Cap | - | Bucket name (auto-configured) |
| `CAP_AWS_REGION` | Cap | - | Bucket region (auto-configured) |
| `OPENAI_API_KEY` | Cap | (secret) | Optional: OpenAI key for AI titles, summaries and chapters |
| `RESEND_API_KEY` | Cap | (secret) | Optional: Resend API key to email login codes. Without it the codes appear in this service's deploy logs |
| `NEXTAUTH_SECRET` | Cap | (secret) | Signs login sessions (generated) |
| `ASSEMBLY_API_KEY` | Cap | (secret) | Optional: AssemblyAI key for transcripts and captions |
| `GOOGLE_CLIENT_ID` | Cap | - | Optional: Google OAuth client id for Google login |
| `MEDIA_SERVER_URL` | Cap | - | Private URL of the media server (auto-configured) |
| `CAP_AWS_ACCESS_KEY` | Cap | - | Bucket access key (auto-configured) |
| `CAP_AWS_SECRET_KEY` | Cap | (secret) | Bucket secret key (auto-configured) |
| `RESEND_FROM_DOMAIN` | Cap | - | Optional: domain verified in Resend, e.g. example.com (needed with RESEND_API_KEY) |
| `S3_PUBLIC_ENDPOINT` | Cap | - | Bucket endpoint used in upload and playback links (auto-configured) |
| `GOOGLE_CLIENT_SECRET` | Cap | (secret) | Optional: Google OAuth client secret |
| `S3_INTERNAL_ENDPOINT` | Cap | - | Bucket endpoint used by the server (auto-configured) |
| `DATABASE_ENCRYPTION_KEY` | Cap | - | Encrypts stored credentials such as custom S3 keys (generated). Never change after first deploy |
| `MEDIA_SERVER_WEBHOOK_URL` | Cap | - | Private URL the media server calls back (auto-configured) |
| `CAP_VIDEOS_DEFAULT_PUBLIC` | Cap | true | New recordings get a public share link (false: private by default) |
| `CAP_ALLOWED_SIGNUP_DOMAINS` | Cap | - | Optional: comma-separated email domains allowed to create accounts. Set it before you add Resend, or anyone can sign up |
| `MEDIA_SERVER_WEBHOOK_SECRET` | Cap | (secret) | Shared with the media server (generated) |
| `MYSQL_USER` | MySQL | (secret) | Database user |
| `MYSQL_DATABASE` | MySQL | cap | Database name |
| `MYSQL_PASSWORD` | MySQL | (secret) | Database password (generated) |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password (generated) |
| `PORT` | MediaServer | 3456 | Port of the media server |
| `MEDIA_SERVER_WEBHOOK_SECRET` | MediaServer | (secret) | Same as on the Cap service |

## Configuration

- **Start command:** `/bin/sh -c "HOSTNAME=:: exec node apps/web/server.js"`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mysqld --datadir=/var/lib/mysql/data --innodb-use-native-aio=0 --skip-log-bin --performance-schema=OFF --max-connections=500 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/health`

**Category:** Other

[View on Railway →](https://railway.com/deploy/cap-open-source-loom)
