# Deploy ClickStack 2.47 on Railway

Open-source observability on ClickHouse: logs, traces, metrics, replays

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickstack-243)

## About

ClickStack is ClickHouse's open-source observability stack: the HyperDX UI for logs, traces, metrics and session replays, an OpenTelemetry collector, and ClickHouse for storage. It is an alternative to Datadog, New Relic and Elastic, with fast full-text and SQL search over all your telemetry, and it is native to OpenTelemetry: any app instrumented with an OpenTelemetry SDK can send data to it.

ClickStack has four parts: HyperDX (UI, API and alerts), an OpenTelemetry collector that receives data and gets its pipeline from HyperDX over OpAMP, ClickHouse, which stores the data, and MongoDB for users, dashboards and alerts. A fresh HyperDX lets the first visitor create the admin account, and the databases need passwords and must stay off the public internet.

This template creates your admin account at deploy so sign-up is closed, turns on API-key authentication for the collector's OTLP endpoint, and keeps ClickHouse and MongoDB private and password-protected. Versions are pinned, the services listen on Railway's IPv6 private network, and ClickHouse keeps its own system logs small.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `clickhouse/clickhouse-server:26.8.41.14-alpine` | Database |
| Collector | `hyperdx/hyperdx-otel-collector:2.47.0` | Web service |
| MongoDB | `mongo:7.0.48` | Database |
| HyperDX | `hyperdx/hyperdx:2.47.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ClickHouse | 8123 | ClickHouse HTTP port (healthcheck) |
| `CLICKHOUSE_DB` | ClickHouse | default | Database for telemetry |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user for HyperDX and the collector |
| `CLICKHOUSE_RUN_SH` | ClickHouse | # ClickHouse for ClickStack on Railway: keeps ClickHouse's internal log tables
# small, then starts the official entrypoint (which creates the user from
# CLICKHOUSE_USER / CLICKHOUSE_PASSWORD on the first start).
# The image listens on IPv6 and IPv4, which Railway's private network needs.
set -eu
rm -rf /var/lib/clickhouse/lost+found
cat > /etc/clickhouse-server/config.d/railway.xml <<'XML'
<clickhouse>
    <listen_host>::</listen_host>
    <logger><level>warning</level><console>true</console></logger>
    <timezone>UTC</timezone>
    <mark_cache_size>536870912</mark_cache_size>
    <trace_log remove="remove"/>
    <text_log remove="remove"/>
    <metric_log remove="remove"/>
    <asynchronous_metric_log remove="remove"/>
    <processors_profile_log remove="remove"/>
    <query_metric_log remove="remove"/>
    <query_thread_log remove="remove"/>
    <query_views_log remove="remove"/>
    <asynchronous_insert_log remove="remove"/>
    <opentelemetry_span_log remove="remove"/>
    <session_log remove="remove"/>
    <latency_log remove="remove"/>
    <query_log replace="1">
        <database>system</database>
        <table>query_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <engine>ENGINE = MergeTree PARTITION BY event_date ORDER BY (event_time) TTL event_date + interval 3 day SETTINGS ttl_only_drop_parts=1</engine>
    </query_log>
    <part_log><ttl>event_date + INTERVAL 3 DAY DELETE</ttl></part_log>
    <error_log><ttl>event_date + INTERVAL 7 DAY DELETE</ttl></error_log>
</clickhouse>
XML
exec /entrypoint.sh
 | Start script: small internal log tables, then the official entrypoint |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Lets the user manage access |
| `PORT` | Collector | 13133 | Collector health check port |
| `CLICKHOUSE_USER` | Collector | (secret) | ClickHouse user |
| `OPAMP_SERVER_URL` | Collector | - | HyperDX OpAMP server: the collector gets its pipeline and the accepted API keys from it |
| `HYPERDX_LOG_LEVEL` | Collector | info | Log level |
| `CLICKHOUSE_ENDPOINT` | Collector | - | ClickHouse native endpoint (private network) |
| `CLICKHOUSE_PASSWORD` | Collector | (secret) | ClickHouse password |
| `OTLP_PRIVATE_GRPC_ENDPOINT` | Collector | - | OTLP/gRPC endpoint for apps in the same Railway project (API key still required) |
| `OTLP_PRIVATE_HTTP_ENDPOINT` | Collector | - | OTLP/HTTP endpoint for apps in the same Railway project (API key still required) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Collector | - | Public OTLP/HTTP endpoint. Copy to your apps, with the ingestion API key from HyperDX (Team Settings) as the authorization header |
| `HYPERDX_OTEL_EXPORTER_TABLES_TTL` | Collector | 720h | How long telemetry is kept |
| `HYPERDX_OTEL_EXPORTER_CLICKHOUSE_DATABASE` | Collector | default | ClickHouse database for logs, traces, metrics and sessions |
| `HYPERDX_OTEL_EXPORTER_CREATE_LEGACY_SCHEMA` | Collector | true | Let the exporter create the tables (as in the upstream compose file) |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB root password (generated) |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user |
| `PORT` | HyperDX | 8080 | Port Railway routes the public domain to |
| `MONGO_URI` | HyperDX | - | MongoDB connection for users, dashboards, alerts and saved searches (private network) |
| `FRONTEND_URL` | HyperDX | - | Public URL of HyperDX. Change it when you add a custom domain |
| `HYPERDX_RUN_SH` | HyperDX | # HyperDX (ClickStack UI + API + OpAMP server) on Railway.
# Starts the official entrypoint, then creates the admin account from
# HYPERDX_ADMIN_EMAIL / HYPERDX_ADMIN_PASSWORD on the first start. HyperDX
# allows only one team, so once the admin exists nobody else can sign up
# (new users need an invitation). Creating the team also turns on API-key
# authentication on the collector's OTLP endpoint.
set -u
sh /etc/local/entry.sh &
MAIN=$!
node -e '
const api = "http://127.0.0.1:" + (process.env.HYPERDX_API_PORT || "8000");
const email = process.env.HYPERDX_ADMIN_EMAIL, password = process.env.HYPERDX_ADMIN_PASSWORD;
const log = (m) => console.log("hyperdx-setup: " + m);
(async () => {
  if (!email || !password) { log("HYPERDX_ADMIN_EMAIL or HYPERDX_ADMIN_PASSWORD empty, skipping admin creation"); return; }
  for (let i = 0; i < 180; i++) {
    try {
      const r = await fetch(api + "/installation");
      if (r.ok) {
        const j = await r.json();
        if (j.isTeamExisting) { log("team already exists, sign-up closed"); return; }
        const p = await fetch(api + "/register/password", { method: "POST", headers: { "content-type": "application/json" },
          body: JSON.stringify({ email, password, confirmPassword: password }) });
        const t = await p.text();
        if (p.ok) { log("admin " + email + " created, sign-up closed"); return; }
        if (p.status === 409) { log("team already exists, sign-up closed"); return; }
        log("admin creation failed: " + p.status + " " + t.slice(0, 200)); return;
      }
    } catch (e) {}
    await new Promise((r) => setTimeout(r, 2000));
  }
  log("API did not start within 6 minutes; admin not created");
})();
' &
wait $MAIN
 | Start script: starts HyperDX and creates the admin account on the first start |
| `DEFAULT_SOURCES` | HyperDX | [{"from":{"databaseName":"default","tableName":"otel_logs"},"kind":"log","timestampValueExpression":"Timestamp","name":"Logs","displayedTimestampValueExpression":"Timestamp","implicitColumnExpression":"Body","serviceNameExpression":"ServiceName","bodyExpression":"Body","eventAttributesExpression":"LogAttributes","resourceAttributesExpression":"ResourceAttributes","defaultTableSelectExpression":"Timestamp,ServiceName,SeverityText,Body","severityTextExpression":"SeverityText","severityNumberExpression":"SeverityNumber","eventNameExpression":"EventName","traceIdExpression":"TraceId","spanIdExpression":"SpanId","metadataMaterializedViews":{"kvRollupTable":"otel_logs_kv_rollup_15m","granularity":"15 minute"},"connection":"Local ClickHouse","traceSourceId":"Traces","metricSourceId":"Metrics"},{"from":{"databaseName":"default","tableName":"otel_traces"},"kind":"trace","timestampValueExpression":"Timestamp","name":"Traces","displayedTimestampValueExpression":"Timestamp","implicitColumnExpression":"SpanName","serviceNameExpression":"ServiceName","eventAttributesExpression":"SpanAttributes","resourceAttributesExpression":"ResourceAttributes","defaultTableSelectExpression":"Timestamp,ServiceName,StatusCode,round(Duration/1e6),SpanName","traceIdExpression":"TraceId","spanIdExpression":"SpanId","durationExpression":"Duration","durationPrecision":9,"parentSpanIdExpression":"ParentSpanId","spanNameExpression":"SpanName","spanKindExpression":"SpanKind","statusCodeExpression":"StatusCode","statusMessageExpression":"StatusMessage","spanEventsValueExpression":"Events","spanLinksValueExpression":"Links","metadataMaterializedViews":{"kvRollupTable":"otel_traces_kv_rollup_15m","granularity":"15 minute"},"connection":"Local ClickHouse","logSourceId":"Logs","sessionSourceId":"Sessions","metricSourceId":"Metrics"},{"from":{"databaseName":"default","tableName":""},"kind":"metric","timestampValueExpression":"TimeUnix","name":"Metrics","resourceAttributesExpression":"ResourceAttributes","metricTables":{"gauge":"otel_metrics_gauge","histogram":"otel_metrics_histogram","sum":"otel_metrics_sum","summary":"otel_metrics_summary","exponential histogram":"otel_metrics_exponential_histogram"},"connection":"Local ClickHouse","logSourceId":"Logs"},{"from":{"databaseName":"default","tableName":"hyperdx_sessions"},"kind":"session","timestampValueExpression":"TimestampTime","name":"Sessions","resourceAttributesExpression":"ResourceAttributes","connection":"Local ClickHouse","traceSourceId":"Traces"}] | Log, trace, metric and session sources created for the team on first start |
| `HYPERDX_APP_URL` | HyperDX | - | Public URL of HyperDX (same as FRONTEND_URL) |
| `HYPERDX_API_PORT` | HyperDX | 8000 | Port of the API inside the container (the UI proxies /api to it) |
| `HYPERDX_APP_PORT` | HyperDX | 8080 | Port of the web UI (public) |
| `HYPERDX_LOG_LEVEL` | HyperDX | info | Log level |
| `HYPERDX_OPAMP_PORT` | HyperDX | 4320 | Port of the OpAMP server; the collector gets its pipeline and API keys from it over the private network |
| `DEFAULT_CONNECTIONS` | HyperDX | - | ClickHouse connection created for the team on first start (private network) |
| `HYPERDX_ADMIN_EMAIL` | HyperDX | admin@example.com | Email of the admin account, created on the first start. You log in with it |
| `USAGE_STATS_ENABLED` | HyperDX | false | Send anonymous usage statistics to HyperDX |
| `TOKEN_ENCRYPTION_KEY` | HyperDX | (secret) | Encrypts stored Slack and OAuth tokens (generated, 32 bytes hex) |
| `EXPRESS_SESSION_SECRET` | HyperDX | (secret) | Session signing key (generated) |
| `HYPERDX_ADMIN_PASSWORD` | HyperDX | (secret) | Admin password (generated). Read it here after deploy. Changing it later has no effect: change it in HyperDX |
| `HYPERDX_APP_LISTEN_HOSTNAME` | HyperDX | :: | Address the web UI listens on (IPv6 and IPv4) |

## Configuration

- **Start command:** `/bin/sh -c "printenv CLICKHOUSE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip_all --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`
- **Start command:** `/bin/sh -c "printenv HYPERDX_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api/health`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/clickstack-243)
