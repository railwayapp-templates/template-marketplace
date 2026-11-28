# Deploy Docmost | Production Team Wiki on Railway

Collaborative wiki & knowledge base with PostgreSQL & Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docmost-or-production-team-wiki)

## About

Docmost is an open-source, collaborative wiki and documentation software designed for real-time knowledge sharing, team notes, and company wikis (an open-source alternative to Notion, Confluence, and Outline).

This template deploys the production-ready Docmost stack on Railway with zero manual configuration: PostgreSQL and Redis are managed via native plugins, application secrets are dynamically generated at deploy time, and persistent storage is isolated on a dedicated volume.

This template provisions a complete 3-tier production architecture:
- **Docmost Server:** The core application running the collaborative real-time editor with nested page hierarchies, markdown support, and permissions.
- **Managed PostgreSQL:** Production-ready database with automated connection pooling and persistent schema storage.
- **Managed Redis:** High-performance in-memory cache and pub/sub backend powering real-time multi-user document collaboration.
- **Persistent Volume:** Attached at `/app/data/storage` to ensure all user uploads, attachments, and media survive redeployments.
- **Dynamic Security:** The required `APP_SECRET` is securely generated per-deployment using platform entropy generators, and SSL is automatically terminated at the edge.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |
| docmost | `docmost/docmost:latest` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `APP_SECRET` | docmost | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data/storage`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/docmost-or-production-team-wiki)
