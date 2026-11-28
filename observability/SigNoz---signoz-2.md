# Deploy SigNoz on Railway

Open-source Datadog alternative: traces, metrics, logs on ClickHouse

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/signoz-2)

## About

SigNoz is an open-source observability platform, an alternative to Datadog, New Relic and Grafana's LGTM stack. It shows traces, metrics and logs in one app, with service maps, dashboards, alerts and exception tracking, and it is native to OpenTelemetry: any app instrumented with an OpenTelemetry SDK can send data to it.

SigNoz has three parts: the SigNoz app (UI, query API and alerts), an OpenTelemetry collector that receives data, and ClickHouse, which stores it. ClickHouse needs a Keeper for SigNoz's replicated tables and SigNoz's histogram function, and the ClickHouse schema has to be created on the first start and migrated after upgrades. A fresh SigNoz lets the first visitor sign up as admin, and a public collector accepts data from anyone who finds the URL.

This template creates your admin account at deploy and turns off sign-up, protects the collector's OTLP endpoint with a generated token, and gives ClickHouse a password and no public endpoint. ClickHouse runs an embedded Keeper and the collector runs the schema migrations on every start, so the stack is three services, all on volumes or stateless, with pinned versions and healthchecks.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SigNoz | `signoz/signoz:v0.151.0` | Web service |
| Collector | `signoz/signoz-otel-collector:v0.144.18` | Web service |
| ClickHouse | `clickhouse/clickhouse-server:25.12.11` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SigNoz | 8080 | Port SigNoz listens on |
| `SIGNOZ_USER_ROOT_EMAIL` | SigNoz | admin@example.com | Email of the admin account, created at deploy. You log in with it; change it to your own before deploying |
| `SIGNOZ_SQLSTORE_PROVIDER` | SigNoz | sqlite | Metadata store (users, dashboards, alerts) |
| `SIGNOZ_USER_ROOT_ENABLED` | SigNoz | true | Creates the admin from the two variables above and turns off public sign-up. Keep true |
| `SIGNOZ_USER_ROOT_ORG_NAME` | SigNoz | default | Organization name of the admin account. Don't change it after the first deploy |
| `SIGNOZ_USER_ROOT_PASSWORD` | SigNoz | (secret) | Admin password (generated). Read it here after deploy. Changing it and redeploying resets the admin password |
| `SIGNOZ_GLOBAL_EXTERNAL__URL` | SigNoz | - | Public URL of SigNoz, used in links and invites |
| `SIGNOZ_SQLSTORE_SQLITE_PATH` | SigNoz | /var/lib/signoz/signoz.db | SQLite file on the volume |
| `SIGNOZ_GLOBAL_INGESTION__URL` | SigNoz | - | OTLP endpoint shown in SigNoz's onboarding |
| `SIGNOZ_TELEMETRYSTORE_PROVIDER` | SigNoz | clickhouse | Telemetry store |
| `SIGNOZ_TELEMETRYSTORE_CLICKHOUSE_DSN` | SigNoz | - | ClickHouse connection over the private network |
| `PORT` | Collector | 13133 | Collector health check port |
| `SIGNOZ_HOST` | Collector | - | SigNoz private host; the collector gets pipeline settings from it (OpAMP, port 4320) |
| `COLLECTOR_CONFIG` | Collector | # SigNoz collector pipeline (from SigNoz Foundry's Railway config), with bearer
# token auth on the OTLP receiver.
extensions:
  bearertokenauth/otlp:
    scheme: Bearer
    token: ${env:SIGNOZ_INGEST_TOKEN}
  signoz_health_check:
    endpoint: 0.0.0.0:13133
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        auth:
          authenticator: bearertokenauth/otlp
      http:
        endpoint: 0.0.0.0:4318
        auth:
          authenticator: bearertokenauth/otlp
connectors:
  signozmeter:
    dimensions:
    - name: service.name
    - name: deployment.environment
    - name: host.name
    metrics_flush_interval: 1h
processors:
  batch:
    send_batch_max_size: 55000
    send_batch_size: 50000
    timeout: 5s
  batch/meter:
    send_batch_max_size: 25000
    send_batch_size: 20000
    timeout: 5s
  signozspanmetrics/delta:
    aggregation_temporality: AGGREGATION_TEMPORALITY_DELTA
    dimensions:
    - default: default
      name: service.namespace
    - default: default
      name: deployment.environment
    - name: signoz.collector.id
    - name: service.version
    dimensions_cache_size: 100000
    enable_exp_histogram: true
    latency_histogram_buckets: [100us, 1ms, 2ms, 6ms, 10ms, 50ms, 100ms, 250ms, 500ms, 1000ms, 1400ms, 2000ms, 5s, 10s, 20s, 40s, 60s]
    metrics_exporter: signozclickhousemetrics
    metrics_flush_interval: 60s
exporters:
  clickhousetraces:
    datasource: ${env:SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN}/signoz_traces
    low_cardinal_exception_grouping: ${env:LOW_CARDINAL_EXCEPTION_GROUPING}
    use_new_schema: true
    timeout: 45s
    sending_queue:
      enabled: false
  clickhouselogsexporter:
    dsn: ${env:SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN}/signoz_logs
    use_new_schema: true
    timeout: 45s
    sending_queue:
      enabled: false
  signozclickhousemetrics:
    dsn: ${env:SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN}/signoz_metrics
    timeout: 45s
    sending_queue:
      enabled: false
  signozclickhousemeter:
    dsn: ${env:SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN}/signoz_meter
    timeout: 45s
    sending_queue:
      enabled: false
  metadataexporter:
    dsn: ${env:SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN}/signoz_metadata
    enabled: true
    timeout: 45s
    cache:
      provider: in_memory
service:
  extensions: [signoz_health_check, bearertokenauth/otlp]
  telemetry:
    logs:
      encoding: json
  pipelines:
    traces:
      receivers: [otlp]
      processors: [signozspanmetrics/delta, batch]
      exporters: [clickhousetraces, signozmeter, metadataexporter]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [signozclickhousemetrics, signozmeter, metadataexporter]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [clickhouselogsexporter, signozmeter, metadataexporter]
    metrics/meter:
      receivers: [signozmeter]
      processors: [batch/meter]
      exporters: [signozclickhousemeter]
 | Collector pipeline (OpenTelemetry collector YAML) |
| `COLLECTOR_RUN_SH` | Collector | # SigNoz OpenTelemetry collector on Railway.
# Runs the ClickHouse schema migrations (idempotent: creates the tables on the
# first start, applies new ones after an upgrade), then starts the collector.
# OTLP needs "Authorization: Bearer $SIGNOZ_INGEST_TOKEN" on gRPC and HTTP.
set -eu
cat > /tmp/opamp.yaml <<EOF
server_endpoint: ws://${SIGNOZ_HOST}:4320/v1/opamp
EOF
printenv COLLECTOR_CONFIG > /tmp/config.yaml
C=/signoz-otel-collector
for i in $(seq 1 60); do $C migrate ready && break; echo "collector-setup: waiting for ClickHouse ($i)"; sleep 5; done
$C migrate bootstrap
$C migrate sync up
$C migrate async up
echo "collector-setup: migrations done"
exec $C --config=/tmp/config.yaml --manager-config=/tmp/opamp.yaml --copy-path=/tmp/collector-config.yaml
 | Start script: runs ClickHouse schema migrations, then the collector |
| `SIGNOZ_INGEST_TOKEN` | Collector | (secret) | Bearer token your apps send with OTLP data (generated). Requests without it get 401 |
| `OTEL_EXPORTER_OTLP_HEADERS` | Collector | - | Header value for your app's OTEL_EXPORTER_OTLP_HEADERS |
| `OTLP_PRIVATE_GRPC_ENDPOINT` | Collector | - | OTLP/gRPC endpoint for apps in the same Railway project (token still required) |
| `OTLP_PRIVATE_HTTP_ENDPOINT` | Collector | - | OTLP/HTTP endpoint for apps in the same Railway project (token still required) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Collector | - | Public OTLP/HTTP endpoint. Copy to your app |
| `SIGNOZ_OTEL_COLLECTOR_TIMEOUT` | Collector | 10m | Timeout of the schema migrations |
| `LOW_CARDINAL_EXCEPTION_GROUPING` | Collector | false | Group exceptions by type and service only |
| `SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN` | Collector | - | ClickHouse connection over the private network |
| `PORT` | ClickHouse | 8123 | ClickHouse HTTP port (healthcheck) |
| `CLICKHOUSE_RUN_SH` | ClickHouse | # ClickHouse for SigNoz on Railway.
# Writes the server config (generated password, embedded ClickHouse Keeper for
# SigNoz's replicated tables), installs SigNoz's histogramQuantile function on
# the volume, then starts the official entrypoint.
set -eu
D=/var/lib/clickhouse
rm -rf "$D/lost+found"
mkdir -p "$D/user_scripts" "$D/coordination/log" "$D/coordination/snapshots"
V="${HISTOGRAM_QUANTILE_VERSION:-v0.0.1}"
if [ ! -x "$D/user_scripts/histogramQuantile" ] || [ "$(cat "$D/user_scripts/.version" 2>/dev/null)" != "$V" ]; then
  U="https://github.com/SigNoz/signoz/releases/download/histogram-quantile%2F$V/histogram-quantile_linux_amd64.tar.gz"
  (wget -q -O /tmp/hq.tgz "$U" || curl -fsSL -o /tmp/hq.tgz "$U")
  tar -xzf /tmp/hq.tgz -C /tmp
  mv /tmp/histogram-quantile "$D/user_scripts/histogramQuantile"
  chmod +x "$D/user_scripts/histogramQuantile"
  echo "$V" > "$D/user_scripts/.version"
  echo "clickhouse-setup: histogramQuantile $V installed"
fi
chown -R clickhouse:clickhouse "$D/user_scripts" "$D/coordination"

cat > /etc/clickhouse-server/signoz_function.yaml <<'EOF'
functions:
  argument:
  - name: buckets
    type: Array(Float64)
  - name: counts
    type: Array(Float64)
  - name: quantile
    type: Array(Float64)
  command: ./histogramQuantile
  format: CSV
  name: histogramQuantile
  return_type: Float64
  type: executable
EOF

cat > /etc/clickhouse-server/signoz.yaml <<EOF
# Based on the config SigNoz Foundry generates for Railway, with a password,
# an embedded Keeper and shorter system-log retention.
listen_host: '::'
http_port: ${PORT:-8123}
tcp_port: 9000
interserver_http_port: 9009
path: /var/lib/clickhouse/
tmp_path: /var/lib/clickhouse/tmp/
user_files_path: /var/lib/clickhouse/user_files/
format_schema_path: /var/lib/clickhouse/format_schemas/
user_scripts_path: /var/lib/clickhouse/user_scripts/
user_defined_executable_functions_config: '*_function.yaml'
display_name: signoz
logger:
  console: 1
  level: warning
macros:
  shard: "00"
  replica: "00"
remote_servers:
  cluster:
    shard:
    - replica:
        host: localhost
        port: 9000
        user: default
        password: '${CLICKHOUSE_PASSWORD}'
distributed_ddl:
  path: /clickhouse/task_queue/ddl
zookeeper:
  node:
  - host: localhost
    port: 9181
keeper_server:
  tcp_port: 9181
  server_id: 1
  log_storage_path: /var/lib/clickhouse/coordination/log
  snapshot_storage_path: /var/lib/clickhouse/coordination/snapshots
  coordination_settings:
    operation_timeout_ms: 10000
    session_timeout_ms: 30000
    raft_logs_level: warning
  raft_configuration:
    server:
    - id: 1
      hostname: localhost
      port: 9234
user_directories:
  users_xml:
    path: /etc/clickhouse-server/signoz.yaml
profiles:
  default:
    allow_simdjson: 0
    load_balancing: random
    log_queries: 1
users:
  default:
    password: '${CLICKHOUSE_PASSWORD}'
    networks:
      ip: ::/0
    profile: default
    quota: default
    access_management: 1
    named_collection_control: 1
    show_named_collection: 1
    show_named_collection_secrets: 1
quotas:
  default:
    interval:
      duration: 3600
      errors: 0
      execution_time: 0
      queries: 0
      read_rows: 0
      result_rows: 0
query_log:
  partition_by: toYYYYMM(event_date)
  flush_interval_milliseconds: 30000
  ttl: event_date + INTERVAL 3 DAY DELETE
part_log:
  ttl: event_date + INTERVAL 3 DAY DELETE
error_log:
  ttl: event_date + INTERVAL 3 DAY DELETE
session_log:
  ttl: event_date + INTERVAL 1 DAY DELETE
EOF
export CLICKHOUSE_CONFIG=/etc/clickhouse-server/signoz.yaml
exec /entrypoint.sh
 | Start script: writes the config, installs histogramQuantile, starts ClickHouse |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Password of the ClickHouse default user (generated). SigNoz and the collector use it |
| `CLICKHOUSE_SKIP_USER_SETUP` | ClickHouse | 1 | Users come from the config written by CLICKHOUSE_RUN_SH |
| `HISTOGRAM_QUANTILE_VERSION` | ClickHouse | v0.0.1 | Version of SigNoz's histogramQuantile function, installed on the volume |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/signoz`
- **Start command:** `/bin/sh -c "printenv COLLECTOR_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/`
- **Start command:** `/bin/sh -c "printenv CLICKHOUSE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/signoz-2)
