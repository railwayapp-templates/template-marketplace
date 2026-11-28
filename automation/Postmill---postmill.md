# Deploy Postmill on Railway

Self-hosted AI social media scheduler. Open-source Buffer alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postmill)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postmill?referralCode=9uHSFr&utm_medium=integration&utm_source=template&utm_campaign=generic)

Postmill is an open-source, self-hosted social media management platform. Schedule and publish posts across multiple social networks, generate content with AI, organize media, and collaborate with your team—all from a single dashboard, as an alternative to Buffer and Hootsuite where you own your data.

Hosting Postmill requires a PostgreSQL database for persistence (users, workspaces, channels, posts, schedules), Redis for queues and caching, and a persistent volume for uploaded media. The all-in-one container bundles the frontend, backend API and background workers behind an internal nginx listening on port 5000. Database migrations run automatically as a pre-deploy step. Social channels and AI providers are configured inside the app, so no API keys are needed at deploy time. Railway provisions all services and handles networking, SSL, and scaling.

> **⚠️ Custom domain required:** Postmill's session cookie doesn't work on the default `*.up.railway.app` domain, so login will fail there. Add a custom domain (e.g. `postmill.yourdomain.com`) to the Postmill service before creating your account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Postmill | `ghcr.io/postmill-ai/postmill-app:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Postmill | 3000 | Internal backend port; nginx listens on 5000 and proxies /api here |
| `MAIN_URL` | Postmill | - | Main public URL of Postmill |
| `REDIS_URL` | Postmill | - | Connection URL for the service named Redis |
| `IS_GENERAL` | Postmill | true | Enables general-use mode, matching the official compose file |
| `JWT_SECRET` | Postmill | (secret) | Generated secret used to sign authentication tokens |
| `DATABASE_URL` | Postmill | - | Connection URL for the service named Postgres |
| `FRONTEND_URL` | Postmill | - | Public frontend URL |
| `UPLOAD_DIRECTORY` | Postmill | /uploads | Upload directory; mount the persistent volume here |
| `BACKEND_INTERNAL_URL` | Postmill | http://localhost:3000 | Internal backend URL within the same container |
| `DISABLE_REGISTRATION` | Postmill | false | Allows new registrations; set to true to disable them |
| `MEDIA_UPLOAD_MAX_BYTES` | Postmill | 1073741824 | Maximum upload size in bytes: 1 GiB |
| `NEXT_PUBLIC_BACKEND_URL` | Postmill | - | Public API URL accessed by the browser |
| `NEXT_PUBLIC_DISCORD_SUPPORT` | Postmill | - | Optional Discord support community URL |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/uploads`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/postmill)
