# Deploy Dittofeed with workers and blob storage on Railway

Deploy and host Dittofeed, the messaging Automation for All.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dittofeed-1)

## About

Self-host Dittofeed customer-engagement automation with a dashboard, workers and persistent S3-compatible storage.

This template includes Dittofeed Lite, a separate worker, bootstrap CLI, PostgreSQL, ClickHouse, Temporal, SeaweedFS and a one-shot storage readiness check. Application images are pinned to the container digests validated for this repair.

Open the generated dashboard domain. Read the generated `PASSWORD` in the `dittofeed-lite` service variables and use it for single-tenant login. The session signing key is generated per deployment and shared consistently with the worker and bootstrap service. Configure your own email/SMS providers before sending campaigns.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| storage-check | `curlimages/curl@sha256:3fb7e13e5d179a845c97d78204f3f1064d1907037f26a3ebf91710571151fd93` | Worker |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl@sha256:adef7728e0a3e5e697273db45480f0d0e84100652cd228f60e7bf5bca287772e` | Database |
| blob-storage | `chrislusf/seaweedfs@sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8` | Web service |
| temporal | `temporalio/auto-setup@sha256:9be7b8d98f60d00f4f2ff74731c071a17848d8182bbc8429e314a24c94ea105b` | Worker |
| dittofeed-worker | `dittofeed/dittofeed-worker@sha256:1963c84d83e927e2581fed13820599e303e8a8a75bbfe339986ba931f48fdaef` | Worker |
| clickhouse-server | `clickhouse/clickhouse-server@sha256:2113951827761e37c386b37f716dbdf8522b9172488a44b97a96fe6059e172a8` | Database |
| dittofeed-lite | `dittofeed/dittofeed-lite@sha256:2d181902591a185ff43e0a18989f02b7325a302e5802882eb12bd0079d6e2424` | Web service |
| dittofeed-admin-cli | `dittofeed/dittofeed-admin-cli@sha256:96379678483e632b19e461808f12c976af07478c3dd613cdda7bcb6451848a86` | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MC_SECRET_KEY` | storage-check | (secret) |
| `MINIO_ROOT_USER` | storage-check | (secret) |
| `MINIO_ROOT_PASSWORD` | storage-check | (secret) |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `S3_BUCKET` | blob-storage | dittofeed |
| `MINIO_ROOT_USER` | blob-storage | (secret) |
| `MINIO_PUBLIC_PORT` | blob-storage | 443 |
| `MINIO_PRIVATE_PORT` | blob-storage | 9000 |
| `MINIO_ROOT_PASSWORD` | blob-storage | (secret) |
| `AWS_SECRET_ACCESS_KEY` | blob-storage | (secret) |
| `DB` | temporal | postgres12_pgx |
| `POSTGRES_USER` | temporal | (secret) |
| `PORT` | dittofeed-worker | 3001 |
| `API_HOST` | dittofeed-worker | 0.0.0.0 |
| `NODE_ENV` | dittofeed-worker | production |
| `PASSWORD` | dittofeed-worker | (secret) |
| `LOG_CONFIG` | dittofeed-worker | false |
| `SECRET_KEY` | dittofeed-worker | (secret) |
| `WRITE_MODE` | dittofeed-worker | ch-async |
| `DATABASE_USER` | dittofeed-worker | (secret) |
| `WORKSPACE_NAME` | dittofeed-worker | Default |
| `CLICKHOUSE_USER` | dittofeed-worker | (secret) |
| `DATABASE_PASSWORD` | dittofeed-worker | (secret) |
| `BLOB_STORAGE_BUCKET` | dittofeed-worker | dittofeed |
| `BLOB_STORAGE_REGION` | dittofeed-worker | us-east-1 |
| `CLICKHOUSE_PASSWORD` | dittofeed-worker | (secret) |
| `ENABLE_BLOB_STORAGE` | dittofeed-worker | true |
| `BLOB_STORAGE_SECRET_ACCESS_KEY` | dittofeed-worker | (secret) |
| `PORT` | clickhouse-server | 8123 |
| `PUBLIC_PORT` | clickhouse-server | 443 |
| `CLICKHOUSE_DB` | clickhouse-server | dittofeed |
| `CLICKHOUSE_USER` | clickhouse-server | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse-server | (secret) |
| `PORT` | dittofeed-lite | 3000 |
| `API_HOST` | dittofeed-lite | 0.0.0.0 |
| `HOSTNAME` | dittofeed-lite | 0.0.0.0 |
| `NODE_ENV` | dittofeed-lite | production |
| `PASSWORD` | dittofeed-lite | (secret) |
| `AUTH_MODE` | dittofeed-lite | single-tenant |
| `BOOTSTRAP` | dittofeed-lite | false |
| `LOG_CONFIG` | dittofeed-lite | false |
| `SECRET_KEY` | dittofeed-lite | (secret) |
| `WRITE_MODE` | dittofeed-lite | ch-async |
| `DATABASE_USER` | dittofeed-lite | (secret) |
| `WORKSPACE_NAME` | dittofeed-lite | Default |
| `CLICKHOUSE_USER` | dittofeed-lite | (secret) |
| `BOOTSTRAP_EVENTS` | dittofeed-lite | false |
| `DATABASE_PASSWORD` | dittofeed-lite | (secret) |
| `BLOB_STORAGE_BUCKET` | dittofeed-lite | dittofeed |
| `BLOB_STORAGE_REGION` | dittofeed-lite | us-east-1 |
| `CLICKHOUSE_PASSWORD` | dittofeed-lite | (secret) |
| `ENABLE_BLOB_STORAGE` | dittofeed-lite | true |
| `SESSION_COOKIE_SECURE` | dittofeed-lite | true |
| `BLOB_STORAGE_SECRET_ACCESS_KEY` | dittofeed-lite | (secret) |
| `NODE_ENV` | dittofeed-admin-cli | production |
| `PASSWORD` | dittofeed-admin-cli | (secret) |
| `AUTH_MODE` | dittofeed-admin-cli | single-tenant |
| `SECRET_KEY` | dittofeed-admin-cli | (secret) |
| `DATABASE_USER` | dittofeed-admin-cli | (secret) |
| `WORKSPACE_NAME` | dittofeed-admin-cli | Default |
| `CLICKHOUSE_USER` | dittofeed-admin-cli | (secret) |
| `DATABASE_PASSWORD` | dittofeed-admin-cli | (secret) |
| `CLICKHOUSE_PASSWORD` | dittofeed-admin-cli | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'curl --fail --silent --show-error --retry 20 --retry-all-errors --retry-delay 2 --connect-timeout 5 --max-time 10 --aws-sigv4 "aws:amz:us-east-1:s3" --user "$MINIO_ROOT_USER:$MINIO_ROOT_PASSWORD" "$MC_HOST_local/dittofeed" >/dev/null && echo "S3 bucket ready"'`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/usr/bin/weed mini -dir=/data -ip=127.0.0.1 -ip.bind=0.0.0.0 -s3.port=9000 -master.telemetry=false -s3.port.iceberg=0 -s3.port.lance=0`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `node --max-old-space-size=824 ./packages/lite/dist/scripts/startLite.js --workspace-name="$WORKSPACE_NAME"`
- **Start command:** `sh -c 'BOOTSTRAP_WORKER=true BOOTSTRAP_EVENTS=true yarn admin bootstrap --workspace-name="$WORKSPACE_NAME" && echo "Admin bootstrap finished."'`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/dittofeed-1)
