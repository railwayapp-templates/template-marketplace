# Deploy Post0 on Railway

Open source social media scheduler for TikTok, YouTube, IG and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/post0)

## About

Post0 is an open source social media scheduler. Write a post once, add photos or videos, and schedule it to TikTok, YouTube, Instagram, Facebook, Threads, LinkedIn, X, Pinterest and more from one calendar. It also works from AI assistants like Claude and ChatGPT through its MCP server.

This template runs the whole Post0 stack with nothing to fill in. The Post0 container serves the web app and the API on one public domain and runs the background worker that publishes posts on time. Temporal schedules those jobs and uses its own Postgres and Elasticsearch. A second Postgres holds your posts and accounts, and Redis handles queues and caching. Uploads are kept on an attached volume. After it deploys, open the public URL and create your account. The first account can always sign up, and later sign-ups are off unless you set DISABLE_REGISTRATION to false. To post to a platform, create a developer app there and add its keys as variables, as the self-hosting guide explains.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Post0 | `ghcr.io/kittichotekamalapirat/post0-selfhost:latest` | Web service |
| Temporal | `temporalio/auto-setup:1.28.1` | Worker |
| Elasticsearch | `elasticsearch:7.17.27` | Database |
| Temporal Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Post0 | 3000 | Port the Post0 backend listens on inside the container. Keep 3000. |
| `MAIN_URL` | Post0 | - | Public address of your Post0 site. |
| `REDIS_URL` | Post0 | - | Connection string for Redis. |
| `IS_GENERAL` | Post0 | true | Runs Post0 in general (self-hosted) mode. Keep true. |
| `JWT_SECRET` | Post0 | (secret) | Secret used to sign sign-in tokens, generated for you. |
| `DATABASE_URL` | Post0 | - | Connection string for the Post0 database. |
| `FRONTEND_URL` | Post0 | - | Public address of the Post0 web app. |
| `STORAGE_PROVIDER` | Post0 | local | Where uploaded media is kept. local saves it on the attached volume. |
| `TEMPORAL_ADDRESS` | Post0 | - | Address of the Temporal server that runs scheduled posts. |
| `UPLOAD_DIRECTORY` | Post0 | /uploads | Folder on the volume where uploads are saved. |
| `BACKEND_INTERNAL_URL` | Post0 | http://localhost:3000 | Address the web app uses to reach the backend inside the container. |
| `DISABLE_REGISTRATION` | Post0 | true | true lets only the first account sign up. Set false to let anyone sign up. |
| `NEXT_PUBLIC_BACKEND_URL` | Post0 | - | Public address of the Post0 API. |
| `NEXT_PUBLIC_UPLOAD_DIRECTORY` | Post0 | /uploads | Public path where uploaded files are served. |
| `DB` | Temporal | postgres12 | Database type Temporal uses. |
| `DB_PORT` | Temporal | - | Port of the Temporal database. |
| `ES_SEEDS` | Temporal | - | Address of Elasticsearch, used for workflow search. |
| `ENABLE_ES` | Temporal | true | Turns on Elasticsearch for workflow search. Post0 needs it. |
| `BIND_ON_IP` | Temporal | :: | Listen on every address so other services can reach Temporal. |
| `ES_VERSION` | Temporal | v7 | Elasticsearch version Temporal talks to. |
| `POSTGRES_PWD` | Temporal | - | Password of the Temporal database. |
| `POSTGRES_USER` | Temporal | (secret) | User of the Temporal database. |
| `POSTGRES_SEEDS` | Temporal | - | Address of the Temporal database. |
| `TEMPORAL_NAMESPACE` | Temporal | default | Temporal namespace Post0 uses. |
| `TEMPORAL_BROADCAST_ADDRESS` | Temporal | ::1 | Address Temporal announces to itself. |
| `ES_JAVA_OPTS` | Elasticsearch | -Xms256m -Xmx256m | Memory for Elasticsearch. 256 MB is enough for Post0. |
| `network.host` | Elasticsearch | :: | Listen on every address so Temporal can reach it. |
| `discovery.type` | Elasticsearch | single-node | Run as one node. |
| `TAKE_FILE_OWNERSHIP` | Elasticsearch | true | Fix volume file permissions on start. |
| `xpack.security.enabled` | Elasticsearch | false | Security is off because it is only reachable on the private network. |
| `cluster.routing.allocation.disk.watermark.low` | Elasticsearch | 512mb | Free disk space below which new shards stop being placed. |
| `cluster.routing.allocation.disk.watermark.high` | Elasticsearch | 256mb | Free disk space below which shards move away. |
| `cluster.routing.allocation.disk.threshold_enabled` | Elasticsearch | true | Turns on the disk space checks above. |
| `cluster.routing.allocation.disk.watermark.flood_stage` | Elasticsearch | 128mb | Free disk space below which indexes become read-only. |
| `POSTGRES_DB` | Temporal Postgres | railway | Name of the database created on first start. |
| `DATABASE_URL` | Temporal Postgres | - | Connection string other services use to reach this database. |
| `POSTGRES_USER` | Temporal Postgres | (secret) | User created on first start. |
| `POSTGRES_PASSWORD` | Temporal Postgres | (secret) | Password for the database user, generated for you. |
| `POSTGRES_DB` | Postgres | railway | Name of the database created on first start. |
| `DATABASE_URL` | Postgres | - | Connection string other services use to reach this database. |
| `POSTGRES_USER` | Postgres | (secret) | User created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the database user, generated for you. |
| `REDISHOST` | Redis | - | Private address of Redis. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis user name. |
| `REDIS_URL` | Redis | - | Connection string other services use to reach Redis. |
| `REDISPASSWORD` | Redis | (secret) | Redis password. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated for you. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/uploads`
- **Volume:** `/usr/share/elasticsearch/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/post0)
