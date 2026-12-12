# Deploy RAGFlow 1.1.0 with Infinity on Railway

Deploy RAGFlow on Railway with Infinity for PDF Q&A and citations.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ragflow-110-with-infinity)

## About

To **deploy RAGFlow on Railway**, select **Deploy Now**, create a new project, and wait for the RAGFlow health check. Connect to the web UI, add a chat model and an embedding model, and upload a PDF to a dataset. Once indexing finishes, ask a question in a chat linked to that dataset and open the source citation.

This template runs **RAGFlow 1.1.0** and **Infinity 0.7.5** for full-text search and vector retrieval. Railway provisions seven services and seven persistent volumes, generates credentials for each install, and connects the dependencies over its private network.

Deploy the seven services into a fresh Railway project. Railway generates unique credentials and connects the services through its private network. Dedicated volumes preserve documents, indexes and database state. Once the health check passes, use Railway SSH port forwarding to open the web interface. To serve the UI over HTTPS, add a domain to the RAGFlow service on port 80. The admin API stays private and self-registration is disabled by default. Configure a chat model and an embedding model, create a knowledge base, upload a small PDF, and parse it before starting a chat.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nats | [XavTo/ragflow-infinity-railway](https://github.com/XavTo/ragflow-infinity-railway) (root: /nats) | Database |
| infinity | [XavTo/ragflow-infinity-railway](https://github.com/XavTo/ragflow-infinity-railway) (root: /infinity) | Database |
| ragflow | [XavTo/ragflow-infinity-railway](https://github.com/XavTo/ragflow-infinity-railway) (root: /ragflow) | Database |
| clickhouse | [XavTo/ragflow-infinity-railway](https://github.com/XavTo/ragflow-infinity-railway) (root: /clickhouse) | Database |
| kvrocks | [XavTo/ragflow-infinity-railway](https://github.com/XavTo/ragflow-infinity-railway) (root: /kvrocks) | Database |
| mysql | [XavTo/ragflow-infinity-railway](https://github.com/XavTo/ragflow-infinity-railway) (root: /mysql) | Database |
| minio | [XavTo/ragflow-infinity-railway](https://github.com/XavTo/ragflow-infinity-railway) (root: /minio) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | ragflow | UTC | Time zone used by the RAGFlow container. Defaults to UTC. Use an IANA time zone name. |
| `PORT` | ragflow | 80 | HTTP port for the RAGFlow web interface and Railway health check. Keep 80 unless you rebuild the web proxy. |
| `DB_TYPE` | ragflow | mysql | Metadata database engine. Keep mysql for this template. |
| `NATS_HOST` | ragflow | - | Railway private hostname of NATS JetStream, used for ingestion messages. Keep the service reference. |
| `DOC_ENGINE` | ragflow | infinity | Document indexing and search engine. Keep infinity for this template. |
| `MINIO_HOST` | ragflow | - | Railway private hostname of the S3-compatible object store. Keep the service reference. |
| `MINIO_USER` | ragflow | (secret) | Access key for the S3-compatible object store. Must match MINIO_ROOT_USER on minio. |
| `MYSQL_HOST` | ragflow | - | Railway private hostname of the MySQL metadata database. Keep the service reference. |
| `MYSQL_USER` | ragflow | (secret) | RAGFlow MySQL application user. Must match MYSQL_USER on the mysql service. |
| `KVROCKS_HOST` | ragflow | - | Railway private hostname of the Redis-compatible Kvrocks cache. Keep the service reference. |
| `RAGFLOW_HOST` | ragflow | 127.0.0.1 | Loopback bind address for the RAGFlow backend behind Nginx. Keep 127.0.0.1. |
| `INFINITY_HOST` | ragflow | - | Railway private hostname of the Infinity search engine. Keep the service reference. |
| `MINIO_PASSWORD` | ragflow | (secret) | Object-store secret key. Keep the reference to MINIO_ROOT_PASSWORD on minio. |
| `MYSQL_PASSWORD` | ragflow | (secret) | MySQL application password. Keep the reference to MYSQL_PASSWORD on mysql. |
| `REDIS_PASSWORD` | ragflow | (secret) | Kvrocks cache password. Keep the reference to REDIS_PASSWORD on kvrocks. |
| `CLICKHOUSE_HOST` | ragflow | - | Railway private hostname of the ClickHouse analytics database. Keep the service reference. |
| `ENABLE_REGISTER` | ragflow | 0 | Self-registration toggle. Defaults to 0. Use 1 only while provisioning accounts through private access. |
| `RAGFLOW_SECRET_KEY` | ragflow | (secret) | Automatically generated signing secret for RAGFlow. Keep it stable across redeployments. |
| `CLICKHOUSE_PASSWORD` | ragflow | (secret) | ClickHouse analytics password. Keep the reference to CLICKHOUSE_PASSWORD on clickhouse. |
| `RAGFLOW_CONNECTOR_KEY` | ragflow | - | Automatically generated base64 encryption key for stored connector credentials. Preserve it with backups. |
| `ADMIN_DEFAULT_PASSWORD` | ragflow | (secret) | Automatically generated bootstrap password for the internal admin account. Changes here apply only on first initialization. |
| `RAGFLOW_INGESTOR_PAGE_CONCURRENCY` | ragflow | 2 | Maximum pages parsed concurrently per ingestion job. Defaults to 2. Higher values can raise memory use. |
| `RAGFLOW_INGESTOR_CONCURRENT_WORKERS` | ragflow | 1 | Maximum simultaneous ingestion jobs. Defaults to 1. Increase only after measuring resource use. |
| `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT` | ragflow | 1 | Enables invariant globalization for the bundled .NET document parser. Keep 1 for this image. |
| `CLICKHOUSE_USER` | clickhouse | (secret) | ClickHouse user used by RAGFlow analytics. Keep ragflow for the bundled settings. |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) | Automatically generated password for the ClickHouse analytics user. Keep RAGFlow linked to this value. |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | clickhouse | 1 | Enables access management for the configured ClickHouse user. Keep 1. |
| `REDIS_PASSWORD` | kvrocks | (secret) | Automatically generated password for the Redis-compatible Kvrocks cache. Keep RAGFlow linked to this value. |
| `MYSQL_USER` | mysql | (secret) | Non-root MySQL account used by RAGFlow. Keep it aligned with MYSQL_USER on ragflow. |
| `MYSQL_DATABASE` | mysql | rag_flow | Database created for RAGFlow metadata at first startup. Keep rag_flow for the bundled app settings. |
| `MYSQL_PASSWORD` | mysql | (secret) | Automatically generated password for the RAGFlow MySQL application user. Keep the application linked to it. |
| `MYSQL_ROOT_PASSWORD` | mysql | (secret) | Automatically generated password for MySQL root administration. Preserve it for volume recovery. |
| `MINIO_ROOT_USER` | minio | (secret) | S3-compatible access key configured on the bundled object store. Keep it aligned with MINIO_USER on ragflow. |
| `MINIO_ROOT_PASSWORD` | minio | (secret) | Automatically generated S3-compatible secret key for the object store. Keep RAGFlow linked to this value. |

## Configuration

- **Volume:** `/data`
- **Volume:** `/var/infinity`
- **Healthcheck:** `/api/v1/system/ping`
- **Volume:** `/ragflow/logs`
- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/var/lib/kvrocks`
- **Volume:** `/var/lib/mysql`

**Category:** AI/ML · **Languages:** TypeScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ragflow-110-with-infinity)
