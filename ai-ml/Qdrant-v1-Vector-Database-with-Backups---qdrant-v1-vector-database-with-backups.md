# Deploy Qdrant v1 Vector Database with Backups on Railway

Vector search engine with API keys, web dashboard and nightly backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/qdrant-v1-vector-database-with-backups)

## About

Qdrant is an open-source (Apache-2.0) vector database and similarity search engine written in Rust. This community template runs Qdrant v1 with a generated full-access API key and a read-only key, the built-in web dashboard behind that key, collections on a volume, and nightly collection snapshots to a Railway Bucket with retention and one-step restore.

Qdrant stores vectors with JSON payloads and answers nearest-neighbour queries with filters, hybrid (dense + sparse) search and quantization. A single node is enough for millions of vectors, but a public deployment needs a few things the plain image does not give you: an API key from the first boot (without one, anyone who finds the URL can read and delete your collections), data on a volume, and copies that live outside that volume. This template generates both keys, refuses to start the API with an empty or short key (it locks itself instead of opening up), keeps storage, snapshots and temporary files on one volume, and runs a cron job that snapshots every collection and streams it into a private Bucket. Telemetry to Qdrant is off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Qdrant | [baranberkay96/qdrant-railway](https://github.com/baranberkay96/qdrant-railway) (branch: main) (root: /services/qdrant) | Web service |
| Qdrant Backup | [baranberkay96/qdrant-railway](https://github.com/baranberkay96/qdrant-railway) (branch: main) (root: /services/backup) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Qdrant | 6333 | REST API, web dashboard (/dashboard) and healthcheck port. |
| `QDRANT_URL` | Qdrant | - | Public URL for clients outside Railway (REST, port 443). |
| `QDRANT__LOG_LEVEL` | Qdrant | INFO | Log level (TRACE, DEBUG, INFO, WARN, ERROR). |
| `QDRANT_PRIVATE_URL` | Qdrant | - | REST URL for other services in this project (gRPC: port 6334). |
| `QDRANT__SERVICE__HOST` | Qdrant | :: | Listen on IPv4 and IPv6 (Railway private network). |
| `QDRANT__SERVICE__API_KEY` | Qdrant | (secret) | Full-access API key (header api-key or Bearer). Generated; also unlocks the web dashboard. 16+ characters, or the API stays locked. |
| `QDRANT__STORAGE__TEMP_PATH` | Qdrant | /qdrant/data/tmp | Temporary files for snapshots and optimizations, on the volume. |
| `QDRANT__TELEMETRY_DISABLED` | Qdrant | true | Do not send anonymous usage statistics to Qdrant. |
| `QDRANT__STORAGE__STORAGE_PATH` | Qdrant | /qdrant/data/storage | Collections, on the volume. |
| `QDRANT__STORAGE__SNAPSHOTS_PATH` | Qdrant | /qdrant/data/snapshots | Snapshots, on the volume (the backup job deletes them after upload). |
| `QDRANT__SERVICE__READ_ONLY_API_KEY` | Qdrant | (secret) | Read-only API key for search clients. Generated; 16+ characters, or read-only access is off. |
| `QDRANT_URL` | Qdrant Backup | - | Qdrant REST API over the private network. |
| `BACKUP_PREFIX` | Qdrant Backup | qdrant | Folder in the Bucket for the backup runs. |
| `QDRANT_API_KEY` | Qdrant Backup | (secret) | Full-access key of the Qdrant service (snapshots need it). |
| `BACKUP_KEEP_MIN` | Qdrant Backup | 3 | Always keep at least this many complete runs. |
| `BACKUP_S3_BUCKET` | Qdrant Backup | - | Railway Bucket that holds the snapshots. |
| `BACKUP_S3_REGION` | Qdrant Backup | - | Railway Bucket region. |
| `BACKUP_S3_ENDPOINT` | Qdrant Backup | - | Railway Bucket S3 endpoint. |
| `BACKUP_WAIT_SECONDS` | Qdrant Backup | 300 | How long to wait for Qdrant to be ready. |
| `QDRANT_RESTORE_FROM` | Qdrant Backup | - | Run to restore before the next backup, e.g. 20261120T031500Z. One-shot; clear it afterwards. Empty = no restore. |
| `BACKUP_RETENTION_DAYS` | Qdrant Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_TIMEOUT_SECONDS` | Qdrant Backup | 3600 | Time limit per snapshot transfer or restore call. |
| `BACKUP_S3_ACCESS_KEY_ID` | Qdrant Backup | - | Railway Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | Qdrant Backup | false | Railway Buckets use virtual-hosted URLs; true only if the Bucket's Credentials tab says path-style. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | Qdrant Backup | (secret) | Railway Bucket secret key. |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/qdrant/data`

**Category:** AI/ML · **Tags:** qdrant, vector-database, vector-search, rag, embeddings · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/qdrant-v1-vector-database-with-backups)
