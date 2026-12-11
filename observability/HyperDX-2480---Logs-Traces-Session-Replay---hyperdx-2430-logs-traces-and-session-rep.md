# Deploy HyperDX 2.48.0 - Logs, Traces & Session Replay on Railway

HyperDX 2.48.0: logs, traces, metrics and replay with ClickHouse and OTLP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hyperdx-2430-logs-traces-and-session-rep)

## About

Deploy HyperDX, the open-source interface behind ClickStack, with a dedicated OpenTelemetry collector, ClickHouse telemetry storage, and MongoDB metadata storage. This RailGenius template uses official container images and preconfigures the database connections and the Logs, Traces, Metrics, and Sessions sources.

- ClickStack app (HyperDX) and collector, both pinned to the official **2.48.0** image digests.
- ClickHouse **26.10.3.7-alpine**, with a persistent volume at `/var/lib/clickhouse`.
- MongoDB **5.0.32-focal**, matching the upstream HyperDX deployment configuration, with persistent storage at `/data/db` and authenticated access over the private network.
- Separate public HTTPS domains for the dashboard and OTLP/HTTP collector. Databases have no public domain or TCP proxy.
- Fresh database passwords, a session-signing secret, and a 32-byte hex integration-token encryption key generated separately for each deployment.
- Preconfigured service references, so there are no provider API keys to supply before deploying.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mongo | `mongo:5.0.32-focal@sha256:3b6c281e1c0825d34b28e503b0bc97174132a283eeb79d402bd3893944cf9fd7` | Database |
| app | `clickhouse/clickstack:2.48.0@sha256:77e609203fe73df868a7b3ce7f80612986fd9abf73698c6a0e03845344f21a75` | Database |
| otel-collector | `clickhouse/clickstack-otel-collector:2.48.0@sha256:c2cc18b330f08507aab4773bba84588dac33501b90a240d366f832c6bf46aee5` | Database |
| clickhouse | `clickhouse/clickhouse-server:26.10.3.7-alpine@sha256:1b09f476eb1109522cfc0e8e4ddf6a4305263e7cdd310f7bd1d3fd29dfcb8b33` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo | (secret) |
| `MONGO_INITDB_ROOT_USERNAME` | mongo | (secret) |
| `PORT` | app | 8080 |
| `OPAMP_PORT` | app | 4320 |
| `SERVER_URL` | app | http://127.0.0.1:8000 |
| `DEFAULT_SOURCES` | app | [{"from":{"databaseName":"default","tableName":"otel_logs"},"kind":"log","timestampValueExpression":"Timestamp","name":"Logs","displayedTimestampValueExpression":"Timestamp","implicitColumnExpression":"Body","serviceNameExpression":"ServiceName","bodyExpression":"Body","eventAttributesExpression":"LogAttributes","resourceAttributesExpression":"ResourceAttributes","defaultTableSelectExpression":"Timestamp,ServiceName,SeverityText,Body","severityTextExpression":"SeverityText","severityNumberExpression":"SeverityNumber","eventNameExpression":"EventName","traceIdExpression":"TraceId","spanIdExpression":"SpanId","metadataMaterializedViews":{"kvRollupTable":"otel_logs_kv_rollup_15m","granularity":"15 minute"},"connection":"Local ClickHouse","traceSourceId":"Traces","metricSourceId":"Metrics"},{"from":{"databaseName":"default","tableName":"otel_traces"},"kind":"trace","timestampValueExpression":"Timestamp","name":"Traces","displayedTimestampValueExpression":"Timestamp","implicitColumnExpression":"SpanName","serviceNameExpression":"ServiceName","eventAttributesExpression":"SpanAttributes","resourceAttributesExpression":"ResourceAttributes","defaultTableSelectExpression":"Timestamp,ServiceName,StatusCode,round(Duration/1e6),SpanName","traceIdExpression":"TraceId","spanIdExpression":"SpanId","durationExpression":"Duration","durationPrecision":9,"parentSpanIdExpression":"ParentSpanId","spanNameExpression":"SpanName","spanKindExpression":"SpanKind","statusCodeExpression":"StatusCode","statusMessageExpression":"StatusMessage","spanEventsValueExpression":"Events","spanLinksValueExpression":"Links","metadataMaterializedViews":{"kvRollupTable":"otel_traces_kv_rollup_15m","granularity":"15 minute"},"connection":"Local ClickHouse","logSourceId":"Logs","sessionSourceId":"Sessions","metricSourceId":"Metrics"},{"from":{"databaseName":"default","tableName":""},"kind":"metric","timestampValueExpression":"TimeUnix","name":"Metrics","resourceAttributesExpression":"ResourceAttributes","metricTables":{"gauge":"otel_metrics_gauge","histogram":"otel_metrics_histogram","sum":"otel_metrics_sum","summary":"otel_metrics_summary","exponential histogram":"otel_metrics_exponential_histogram"},"connection":"Local ClickHouse","logSourceId":"Logs"},{"from":{"databaseName":"default","tableName":"hyperdx_sessions"},"kind":"session","timestampValueExpression":"TimestampTime","name":"Sessions","resourceAttributesExpression":"ResourceAttributes","connection":"Local ClickHouse","traceSourceId":"Traces"}] |
| `HYPERDX_API_PORT` | app | 8000 |
| `HYPERDX_APP_PORT` | app | 8080 |
| `HYPERDX_LOG_LEVEL` | app | info |
| `USAGE_STATS_ENABLED` | app | false |
| `TOKEN_ENCRYPTION_KEY` | app | (secret) |
| `EXPRESS_SESSION_SECRET` | app | (secret) |
| `PORT` | otel-collector | 4318 |
| `CLICKHOUSE_USER` | otel-collector | (secret) |
| `HYPERDX_LOG_LEVEL` | otel-collector | info |
| `CLICKHOUSE_PASSWORD` | otel-collector | (secret) |
| `HYPERDX_OTEL_EXPORTER_CLICKHOUSE_DATABASE` | otel-collector | default |
| `HYPERDX_OTEL_EXPORTER_CREATE_LEGACY_SCHEMA` | otel-collector | true |
| `MALLOC_CONF` | clickhouse | thp:never |
| `CLICKHOUSE_DB` | clickhouse | default |
| `CLICKHOUSE_USER` | clickhouse | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | clickhouse | 1 |

## Configuration

- **Start command:** `bash -c 'mkdir -p /data/db/hyperdx && exec /usr/local/bin/docker-entrypoint.sh mongod --dbpath /data/db/hyperdx --ipv6 --bind_ip_all'`
- **Volume:** `/data/db`
- **Healthcheck:** `/api/installation`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/hyperdx-2430-logs-traces-and-session-rep)
