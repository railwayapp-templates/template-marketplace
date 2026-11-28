# Deploy OpenObserve on Railway

Logs, metrics and traces in one open source service you host yourself.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openobserve-datadog-alternative)

## About

![OpenObserve logo](https://cdn.jsdelivr.net/gh/selfhst/icons/svg/openobserve.svg)

OpenObserve is an open source observability platform for **logs, metrics and traces in a single binary**, with dashboards, alerts and real user monitoring in one web UI. It is written in Rust, licensed AGPL-3.0, and has about 22,800 GitHub stars. Data is stored as compressed Parquet files instead of a search index, which is why the project positions it as a lighter alternative to Datadog, Splunk and Elasticsearch. This template runs OpenObserve on Railway as one service in local mode, with SQLite for metadata and data on local disk, so there is no Postgres, Elasticsearch cluster or object store to manage. Send it OpenTelemetry data, Prometheus metrics or logs from Fluent Bit and Vector, then search with SQL and PromQL. A small instance costs about $5–20/month on Railway, flat, with no per-GB or per-host bills.

---

A typical self-hosted logging stack means Elasticsearch or OpenSearch nodes, a dashboard app, a shipper and a lot of RAM for the index. Metrics and traces then need Prometheus and Jaeger or Tempo next to it. OpenObserve folds those jobs into one process and stores data in columnar Parquet, which compresses well and keeps disk use low.

**Local mode is the simple path.** With `ZO_LOCAL_MODE=true`, OpenObserve runs as a single node with SQLite metadata and stores data on local disk. That suits teams sending up to tens of gigabytes a day. Bigger installs switch to cluster mode with Postgres and S3-compatible storage, which this template does not set up.

**Add a volume before you rely on it.** Everything lives under `/data`, and this template ships without a volume there. Until you attach one, each redeploy or restart starts from an empty instance, including users and dashboards. Size the volume for your retention.

**Retention is ten years by default.** OpenObserve keeps data for 3,650 days unless you set `ZO_COMPACT_DATA_RETENTION_DAYS` or a per-stream retention in the UI. On a fixed-size volume, pick a sensible number such as 30 days.

**The root login is set once.** `ZO_ROOT_USER_EMAIL` and `ZO_ROOT_USER_PASSWORD` create the first admin when the data directory is empty. Changing them later does not change the existing account. Use the UI to manage users after that.

Typical cost: **~$5–20/month** on Railway for one service at small to moderate volume, plus volume storage. OpenObserve Cloud charges $0.50 per GB ingested. Datadog bills logs at about $0.10 per GB ingested plus a separate indexing fee per million events.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenObserve | `openobserve/openobserve:v0.80.3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5080 | Port Railway routes the public domain to; matches ZO_HTTP_PORT (5080). |
| `ZO_WEB_URL` | - | Public HTTPS URL of OpenObserve, used for redirects and links in alerts. |
| `ZO_DATA_DIR` | /data | Folder for SQLite metadata and Parquet data; attach a volume here to keep data. |
| `ZO_HTTP_PORT` | 5080 | Port the OpenObserve UI and APIs listen on. |
| `ZO_TELEMETRY` | false | false stops anonymous usage reports to the OpenObserve project. |
| `ZO_LOCAL_MODE` | true | true runs a single node with SQLite metadata and local disk storage. |
| `ZO_ROOT_USER_EMAIL` | - | Root login email (bootstrap) |
| `ZO_ROOT_USER_PASSWORD` | (secret) | Root login password (bootstrap-only) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/openobserve-datadog-alternative)
