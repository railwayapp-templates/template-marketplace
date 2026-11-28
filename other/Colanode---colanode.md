# Deploy Colanode on Railway

Open-source Notion alternative with local-first data control.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/colanode)

## About

Colanode is an open-source, local-first collaboration workspace that combines real-time chat, rich text editing, customizable databases, and file management. Built with privacy and data control in mind, it enables seamless collaboration whether online or offline, similar to Notion but self-hosted.

Hosting Colanode involves deploying a client-server architecture where the server handles data synchronization and storage while clients (web or desktop) provide the user interface. The system uses a local-first approach with SQLite for local storage and PostgreSQL for server-side persistence. Real-time collaboration is powered by Conflict-free Replicated Data Types (CRDTs) via Yjs, enabling multiple users to edit simultaneously without conflicts. The deployment requires PostgreSQL with pgvector extension, Redis for caching, and S3-compatible storage for file management.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Colanode Server | `ghcr.io/colanode/server` | Web service |
| Redis | `redis:8.2.1` | Database |
| pgvector | `pgvector/pgvector:pg17` | Database |
| Colanode Web | `ghcr.io/colanode/web` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CONFIG` | Colanode Server | /tmp/colanode.json | Where the start command writes COLANODE_CONFIG; leave as is |
| `REDIS_URL` | Colanode Server | - | Complete Redis connection string with authentication (private network) |
| `WEB_DOMAIN` | Colanode Server | - | Domain of the Colanode web app |
| `SERVER_NAME` | Colanode Server | Colanode | Display name for the server shown in the desktop app |
| `POSTGRES_URL` | Colanode Server | - | Complete PostgreSQL connection string with credentials and database |
| `COLANODE_CONFIG` | Colanode Server | {"name":"env://SERVER_NAME","web":{"domain":"env://WEB_DOMAIN"},"mode":"standalone","cors":{"origin":"env://SERVER_CORS_ORIGIN"},"account":{"verificationType":"automatic","otpTimeout":600,"google":{"enabled":false}},"postgres":{"url":"env://POSTGRES_URL"},"redis":{"url":"env://REDIS_URL","db":0},"storage":{"tus":{"locker":{"type":"redis"},"cache":{"type":"none"}},"provider":{"type":"file","directory":"/var/lib/colanode/storage"}},"email":{"enabled":false},"workspace":{"maxFileSize":"104857600"}} | Colanode server config.json (written to CONFIG at startup). Edit it to enable email, Google login or AI; see colanode.com/docs/self-hosting/configuration |
| `SERVER_CORS_ORIGIN` | Colanode Server | - | Allowed origins for Cross-Origin Resource Sharing requests |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `POSTGRES_DB` | pgvector | railway | Default database created when image is started. |
| `DATABASE_URL` | pgvector | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | pgvector | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | pgvector | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | pgvector | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Start command:** `/bin/sh -c "printenv COLANODE_CONFIG > /tmp/colanode.json && exec node apps/server/dist/index.js"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/colanode/storage`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/colanode)
