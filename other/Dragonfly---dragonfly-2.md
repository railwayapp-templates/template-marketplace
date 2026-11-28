# Deploy Dragonfly on Railway

Redis-compatible in-memory data store, with a status page

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dragonfly-2)

## About

[Dragonfly](https://github.com/dragonflydb/dragonfly) is a modern in-memory data store, fully compatible with the Redis and Memcached protocols, built for much higher throughput on a single node.

This template runs the official `docker.dragonflydb.io/dragonflydb/dragonfly` image with a persistent volume at `/data` (snapshots every 30 minutes). Dragonfly serves its status page over HTTP on the same port, which is what the public URL shows (HTTP basic auth: username `default`, password from `REDIS_PASSWORD`; `/metrics` is open for Prometheus). The Redis protocol is protected by the same generated password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dragonfly | `ghcr.io/dragonflydb/dragonfly:latest` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `REDIS_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'exec dragonfly --logtostderr --dir=/data --dbfilename=dump --snapshot_cron="*/30 * * * *" --requirepass="$REDIS_PASSWORD"'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/dragonfly-2)
