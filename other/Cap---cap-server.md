# Deploy Cap on Railway

Cap, the open-source Loom alternative: record, share, comment

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cap-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/cap-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=cap-server)

[Cap](https://github.com/CapSoftware/Cap) is the open-source alternative to Loom. Record your screen and camera from the Cap desktop app, the Chrome extension or straight in the browser, and get a share link with comments, reactions, view counts and optional AI titles and transcripts. This template runs Cap's web app, its media server and MySQL, with recordings in a Railway bucket, so the videos and the links are yours.

Three services and a bucket: Cap (the web app and API the recorders upload to), media-server (ffmpeg processing for uploaded recordings), MySQL (users, videos, comments) and the `cap-videos` bucket (the recordings themselves). Cap keeps its background-job state on a volume at `/data`.

Recorders upload straight to the bucket with signed URLs. On every start the template sets the bucket's CORS rule to your Cap URL, so browser and extension uploads work without touching the bucket.

Cap signs people in with a one-time code sent by email. Until you add a Resend key, there is no email: the code is printed in the Cap service's logs. Only someone with access to your Railway project can read them, so nobody else can sign in to a fresh deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| media-server | [two-workspaces/cap](https://github.com/two-workspaces/cap) (root: /media-server) | Worker |
| Cap | [two-workspaces/cap](https://github.com/two-workspaces/cap) | Web service |
| MySQL | `mysql:8.0.46` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | media-server | 3456 | Port the media server listens on - leave as is |
| `MEDIA_SERVER_WEB_ORIGIN` | media-server | - | Cap's URL, for files Cap serves itself - leave as is |
| `MEDIA_SERVER_WEBHOOK_SECRET` | media-server | (secret) | Shared with Cap - leave as is |
| `PORT` | Cap | 3000 | Port Cap listens on - leave as is |
| `WEB_URL` | Cap | - | Cap's public URL, used in share links - set it to your custom domain when you add one |
| `DATABASE_URL` | Cap | - | MySQL - private network, leave as is |
| `NEXTAUTH_URL` | Cap | - | Sign-in callback URL - leave as is |
| `S3_PATH_STYLE` | Cap | false | Railway buckets use virtual-hosted URLs - leave as is |
| `CAP_AWS_BUCKET` | Cap | - | Recordings go to the cap-videos bucket - leave as is |
| `CAP_AWS_REGION` | Cap | - | Bucket region - leave as is |
| `RESEND_API_KEY` | Cap | (secret) | Optional. Resend API key for login-code emails. Without it, codes are printed in this service's logs, so only you can sign in. |
| `NEXTAUTH_SECRET` | Cap | (secret) | Signs sessions - auto-generated, keep it secret |
| `MEDIA_SERVER_URL` | Cap | - | Media server - private network, leave as is |
| `CAP_AWS_ACCESS_KEY` | Cap | - | Bucket key - leave as is |
| `CAP_AWS_SECRET_KEY` | Cap | (secret) | Bucket secret - leave as is |
| `RESEND_FROM_DOMAIN` | Cap | - | Optional. Domain verified in Resend that login emails come from |
| `S3_PUBLIC_ENDPOINT` | Cap | - | Bucket endpoint for browsers and apps - leave as is |
| `S3_INTERNAL_ENDPOINT` | Cap | - | Bucket endpoint for Cap itself - leave as is |
| `CAP_CHROME_EXTENSION_ID` | Cap | fefjaffcodfiogbbngmjkcjpbpclbdcp | Lets Cap's Chrome extension sign in to this server - leave as is |
| `DATABASE_ENCRYPTION_KEY` | Cap | - | Encrypts stored secrets in MySQL - auto-generated, never change it |
| `MEDIA_SERVER_WEBHOOK_URL` | Cap | - | Where the media server reports finished jobs - private network, leave as is |
| `CAP_ALLOWED_SIGNUP_DOMAINS` | Cap | - | Optional. Comma-separated email domains allowed to create accounts once email works, e.g. yourcompany.com |
| `MEDIA_SERVER_WEBHOOK_SECRET` | Cap | (secret) | Shared with the media server - auto-generated, keep it secret |
| `MYSQL_URL` | MySQL | - | Connection URL for Cap - private network, leave as is |
| `MYSQL_USER` | MySQL | (secret) | Database user - leave as is |
| `MYSQL_DATABASE` | MySQL | cap | Database name - leave as is |
| `MYSQL_PASSWORD` | MySQL | (secret) | Database password - auto-generated |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password - auto-generated |

## Configuration

- **Healthcheck:** `/health`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh mysqld --datadir=/var/lib/mysql/data --max_connections=1000 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --performance-schema=OFF`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/cap-server)
