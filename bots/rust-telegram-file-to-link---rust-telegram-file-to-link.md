# Deploy rust-telegram-file-to-link on Railway

Turn Telegram files into direct download links with optional expiration.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rust-telegram-file-to-link)

## About

[rust-telegram-file-to-link](https://github.com/BigDaddyAman/rust-telegram-file-to-link-bot) is a self-hosted Rust port of the original Python Telegram File Link Bot. Send the bot a file in a private chat and it replies with a link anyone can open in a browser. You can set an expiration time and let the bot delete expired files automatically.

The template deploys the bot, PostgreSQL, Redis, and a private Railway Bucket. Enter your Telegram `API_ID`, `API_HASH`, and `BOT_TOKEN` to get started. Railway builds the Rust application from the included Dockerfile and provides a public HTTPS address for download links.

Once the service passes its `/ready` health check, open your bot in Telegram, send `/start`, and upload a small file. Open the link to verify the download. To restrict uploads, set `ALLOWED_USER_IDS` to a comma-separated list of Telegram user IDs. Anyone who receives a valid link can download the file, even without a Telegram account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Bot | [BigDaddyAman/rust-telegram-file-to-link-bot](https://github.com/BigDaddyAman/rust-telegram-file-to-link-bot) | Web service |
| Redis | `redis:8.12.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `API_ID` | Bot | - | Required. Telegram API ID from https://my.telegram.org/apps. |
| `API_HASH` | Bot | - | Required. Telegram API hash from the same Telegram application. |
| `BASE_URL` | Bot | - | Public URL used to generate download links. Automatically uses your Railway domain. |
| `BOT_TOKEN` | Bot | (secret) | Required. Telegram bot token obtained from @BotFather. |
| `REDIS_URL` | Bot | - | Private Redis connection URL for rate limiting and download tracking. |
| `MAX_FILE_MB` | Bot | 4096 | Maximum file size per upload in MB. 4096 allows files up to 4 GB. |
| `DATABASE_URL` | Bot | - | Private PostgreSQL connection URL for file records and user preferences. |
| `DOWNLOAD_MODE` | Bot | presigned | Use presigned for direct bucket downloads or proxy to stream files through the bot. |
| `STORAGE_BACKEND` | Bot | s3 | Use s3 for Railway Buckets, Cloudflare R2 or other S3 providers. Use local for disk storage. |
| `TRUSTED_PROXIES` | Bot | - | Optional. Comma-separated trusted proxy IPs or CIDR ranges. Leave empty on Railway. |
| `ALLOWED_USER_IDS` | Bot | - | Optional. Comma-separated Telegram user IDs allowed to upload files. Leave empty for public access. |
| `AWS_ENDPOINT_URL` | Bot | - | S3 storage endpoint. Automatically connected to your Railway Bucket. |
| `MIN_FREE_DISK_MB` | Bot | 128 | Minimum free disk space in MB to reserve during file transfers. |
| `AWS_ACCESS_KEY_ID` | Bot | - | Access key ID used to authenticate with your storage bucket. |
| `AWS_DEFAULT_REGION` | Bot | - | Storage region automatically provided by your Railway Bucket. |
| `AWS_S3_BUCKET_NAME` | Bot | - | Name of the private bucket where uploaded files are stored. |
| `MAX_PENDING_UPLOADS` | Bot | 6 | Maximum number of uploads waiting in the global queue. Set to 0 to disable queuing. |
| `AWS_SECRET_ACCESS_KEY` | Bot | (secret) | Secret access key used to authenticate with your storage bucket. |
| `SHUTDOWN_GRACE_SECONDS` | Bot | 60 | Time in seconds for active transfers to finish before shutdown. |
| `AWS_S3_ADDRESSING_STYLE` | Bot | auto | Automatically detect the S3 addressing style. Supports auto, virtual and path. |
| `GLOBAL_RATE_LIMIT_WINDOW` | Bot | 10 | Time window in seconds for counting download requests per IP address. |
| `MAX_CONCURRENT_TRANSFERS` | Bot | 1 | Maximum number of files processed simultaneously across all users. |
| `GLOBAL_RATE_LIMIT_REQUESTS` | Bot | 60 | Maximum download requests per IP within the configured time window. Set to 0 to disable rate limiting. |
| `MAX_PENDING_UPLOADS_PER_USER` | Bot | (secret) | Maximum number of queued uploads per Telegram user. |
| `MAX_CONCURRENT_UPLOADS_PER_USER` | Bot | (secret) | Maximum number of simultaneous uploads per Telegram user. |
| `REDISHOST` | Redis | - | Private hostname for Redis connections. |
| `REDISPORT` | Redis | 6379 | Default Redis connection port. |
| `REDISUSER` | Redis | default | Default Redis username. |
| `REDIS_URL` | Redis | - | Private Redis connection URL used by the bot. |
| `REDISPASSWORD` | Redis | (secret) | Password used to authenticate Redis connections. |
| `REDIS_PASSWORD` | Redis | (secret) | Automatically generated 32-character Redis password. |
| `POSTGRES_DB` | Postgres | railway | Database created during the initial deployment. |
| `DATABASE_URL` | Postgres | - | Private PostgreSQL connection URL used by the bot. |
| `POSTGRES_USER` | Postgres | (secret) | Initial PostgreSQL administrator username. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Automatically generated 32-character database password. |

## Configuration

- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots · **Languages:** Rust, CSS, Dockerfile, HTML

[View on Railway →](https://railway.com/deploy/rust-telegram-file-to-link)
