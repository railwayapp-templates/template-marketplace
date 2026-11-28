# Deploy airy-creativity on Railway

Node.js backend API with PostgreSQL (PostGIS) and Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/airy-creativity)

## About

The template runs the backend as a service, with Postgres and Redis each on their own persistent volume. Services talk to each other over Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgis/postgis:16-3.4-alpine` | Database |
| one-deal | [IbrahimElshishtawy/one-deal](https://github.com/IbrahimElshishtawy/one-deal) (root: backend) | Worker |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `NODE_ENV` | one-deal | development | Node environment mode for the backend API. |
| `REDIS_URL` | one-deal | - | Redis connection URL, linked to the Redis service. |
| `DATABASE_URL` | one-deal | - | PostgreSQL connection URL, linked to the Postgres service. |
| `JWT_ACCESS_SECRET` | one-deal | (secret) | Secret used to sign JWT access tokens. Generated automatically; replace with your own value if needed. |
| `JWT_REFRESH_SECRET` | one-deal | (secret) | Secret used to sign JWT refresh tokens. Generated automatically; replace with your own value if needed. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Starters · **Languages:** Dart, TypeScript, Python, C++, CMake, Shell, Swift, Dockerfile, HTML, C, JavaScript, Kotlin, Objective-C

[View on Railway →](https://railway.com/deploy/airy-creativity)
