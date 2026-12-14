# Deploy duckparq on Railway

OTel & Datadog observability backed by DuckDB, DuckLake & Parquet on S3

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/duckparq)

## About

**duckparq** is a lightweight, self-contained observability platform (traces, metrics, logs) backed by embedded DuckDB, a local DuckLake catalog, daily partitioned Parquet files on S3-compatible storage, and a React + uPlot web dashboard — without ClickHouse, Kafka, or ZooKeeper.

Hosting duckparq on Railway runs a single-replica Go server (`duckparq`) paired with an internal OpenTelemetry & Datadog collector (`otel-collector`), a persistent volume (`duckparq-data`), and a Railway Storage Bucket (`duckparq-storage`).

Ingest handlers buffer spans, metrics, and logs in memory and flush them on batch intervals into daily partitioned Parquet files stored in `duckparq-storage`, indexed locally in the DuckLake metadata catalog (`catalog.ducklake`) on `/app/data` so queries prune via metadata with zero bucket `LIST` calls.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| duckparq | [championswimmer/duckparq](https://github.com/championswimmer/duckparq) | Web service |
| otel-collector | [championswimmer/duckparq](https://github.com/championswimmer/duckparq) (root: collector) | Worker |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DUCKPARQ_S3_SECRET_ACCESS_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Observability · **Languages:** Go, TypeScript, Shell, CSS, HTML, JavaScript, Makefile, Dockerfile

[View on Railway →](https://railway.com/deploy/duckparq)
