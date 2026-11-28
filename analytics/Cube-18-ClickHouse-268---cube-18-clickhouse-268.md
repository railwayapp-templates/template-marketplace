# Deploy Cube 1.8 + ClickHouse 26.8 on Railway

Cube semantic layer on ClickHouse 26.8: Cube Store cluster and sample data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cube-18-clickhouse-268)

## About

Cube is the open-source semantic layer: define metrics and dimensions once, then query them from apps, BI tools and AI agents over REST and GraphQL with consistent numbers and fast cached answers. This template runs Cube Core 1.8.34 in its production layout. A private ClickHouse comes pre-connected, with a sample `orders` table (1000 rows) and a matching data model created on the first start.

A production Cube deployment has four parts: API instances, a refresh worker that builds pre-aggregations, Cube Store (router and workers) that stores and serves them, and storage that Cube Store's nodes share. This template wires all of them on Railway's private network, with a Railway Bucket as Cube Store's S3 storage. Only the API is public. Every request needs a JWT signed with a generated secret, and dev mode (the Playground) is off. The data model lives in a variable, so you can edit it in Railway without a repository, or move it to git later.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Cube Refresh Worker | `cubejs/cube:v1.8.34` | Worker |
| Cube Store Worker | `cubejs/cubestore:v1.8.34` | Worker |
| Cube API | `cubejs/cube:v1.8.34` | Web service |
| ClickHouse | `clickhouse/clickhouse-server:26.8` | Database |
| Cube Store Router | `cubejs/cubestore:v1.8.34` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Cube Refresh Worker | 4000 | Port of the worker's health endpoint (private) |
| `CUBE_MODEL` | Cube Refresh Worker | - | Same model as Cube API (auto-configured; edit it there) |
| `CUBE_RUN_SH` | Cube Refresh Worker | - | Same start script as Cube API (auto-configured) |
| `CUBEJS_DB_SSL` | Cube Refresh Worker | - | Same as Cube API (auto-configured; edit it there) |
| `CUBEJS_DB_HOST` | Cube Refresh Worker | - | Same as Cube API (auto-configured; edit it there) |
| `CUBEJS_DB_NAME` | Cube Refresh Worker | - | Same as Cube API (auto-configured; edit it there) |
| `CUBEJS_DB_PASS` | Cube Refresh Worker | - | Same as Cube API (auto-configured; edit it there) |
| `CUBEJS_DB_PORT` | Cube Refresh Worker | - | Same as Cube API (auto-configured; edit it there) |
| `CUBEJS_DB_TYPE` | Cube Refresh Worker | - | Same as Cube API (auto-configured; edit it there) |
| `CUBEJS_DB_USER` | Cube Refresh Worker | (secret) | Same as Cube API (auto-configured; edit it there) |
| `CUBE_CONFIG_JS` | Cube Refresh Worker | - | Same as Cube API (auto-configured; edit it there) |
| `CUBEJS_DEV_MODE` | Cube Refresh Worker | false | Keep false |
| `CUBEJS_LOG_LEVEL` | Cube Refresh Worker | - | Same as Cube API (auto-configured) |
| `CUBEJS_TELEMETRY` | Cube Refresh Worker | - | Same as Cube API (auto-configured) |
| `CUBEJS_API_SECRET` | Cube Refresh Worker | (secret) | Same as Cube API (auto-configured) |
| `CUBEJS_CUBESTORE_HOST` | Cube Refresh Worker | - | Same as Cube API (auto-configured) |
| `CUBEJS_CUBESTORE_PORT` | Cube Refresh Worker | - | Same as Cube API (auto-configured) |
| `CUBEJS_REFRESH_WORKER` | Cube Refresh Worker | true | Makes this instance the refresh worker: it builds and refreshes pre-aggregations in Cube Store and serves no API traffic |
| `CUBESTORE_WORKERS` | Cube Store Worker | - | Same worker list as the router (auto-configured) |
| `CUBESTORE_META_ADDR` | Cube Store Worker | - | Router metastore address (auto-configured) |
| `CUBESTORE_TELEMETRY` | Cube Store Worker | false | Send anonymous usage data to Cube |
| `CUBESTORE_SERVER_NAME` | Cube Store Worker | - | This worker's address in the cluster; must be listed in CUBESTORE_WORKERS (auto-configured) |
| `CUBESTORE_WORKER_PORT` | Cube Store Worker | 10001 | Port the router connects to |
| `CUBESTORE_MINIO_BUCKET` | Cube Store Worker | - | Railway Bucket that holds pre-aggregation files and metastore snapshots (auto-configured) |
| `CUBESTORE_MINIO_REGION` | Cube Store Worker | - | Bucket region (auto-configured) |
| `CUBESTORE_MINIO_SUB_PATH` | Cube Store Worker | cubestore | Folder in the bucket |
| `CUBESTORE_WORKER_BIND_ADDR` | Cube Store Worker | [::]:10001 | Worker listen address (IPv4 and IPv6) |
| `CUBESTORE_MINIO_ACCESS_KEY_ID` | Cube Store Worker | - | Bucket access key (auto-configured) |
| `CUBESTORE_MINIO_SERVER_ENDPOINT` | Cube Store Worker | - | Bucket S3 endpoint (auto-configured) |
| `CUBESTORE_MINIO_SECRET_ACCESS_KEY` | Cube Store Worker | (secret) | Bucket secret key (auto-configured) |
| `PORT` | Cube API | 4000 | Port of the Cube API (REST, GraphQL, /readyz). The public domain points here |
| `CUBE_MODEL` | Cube API | # Sample model for the `orders` table the template created in ClickHouse (1000 rows).
# Add cubes for your own tables below, or replace this file.
cubes:
  - name: orders
    sql_table: orders
    measures:
      - name: count
        type: count
      - name: total_amount
        sql: amount
        type: sum
      - name: average_amount
        sql: amount
        type: avg
    dimensions:
      - name: id
        sql: id
        type: number
        primary_key: true
      - name: status
        sql: status
        type: string
      - name: category
        sql: category
        type: string
      - name: city
        sql: city
        type: string
      - name: created_at
        sql: created_at
        type: time
    pre_aggregations:
      # Built by the refresh worker into Cube Store; matching queries never touch the database.
      - name: orders_by_month
        measures: [count, total_amount]
        dimensions: [status, category]
        time_dimension: created_at
        granularity: month
        refresh_key:
          every: 1 hour
        indexes:
          # Cube's ClickHouse adapter refuses rollups without an index; Cube Store uses it for filters.
          - name: by_status
            columns: [status]
 | Data model (Cube YAML: cubes and views), written to model/railway-model.yml at every start. Edit it here, then redeploy Cube API and Cube Refresh Worker. Empty: only the files in the image's model/ folder |
| `CUBE_RUN_SH` | Cube API | # Cube on Railway: writes the data model and the optional cube.js from variables,
# seeds the sample table when asked, then starts Cube.
set -eu
cd /cube/conf
log() { echo "cube-setup: $*"; }

[ "${#CUBEJS_API_SECRET}" -ge 32 ] || { echo "cube-setup: ERROR: CUBEJS_API_SECRET must be at least 32 characters" >&2; exit 1; }
if [ "${CUBEJS_DEV_MODE:-false}" = true ]; then
  log "WARNING: CUBEJS_DEV_MODE=true opens the Playground and accepts requests without a token. Never on a public domain."
fi

# Cube runs the refresh scheduler only when some CUBEJS_DB_* variable besides CUBEJS_DB_TYPE is set
# (DuckDB in memory needs none), so make sure one is.
export CUBEJS_DB_SSL="${CUBEJS_DB_SSL:-false}"

mkdir -p model
# CUBE_MODEL holds YAML cubes and views. A model baked into an image (model/ in a forked repo) stays
# untouched when CUBE_MODEL is empty.
if [ -n "${CUBE_MODEL:-}" ]; then
  printenv CUBE_MODEL > model/railway-model.yml
  log "wrote model/railway-model.yml from CUBE_MODEL ($(wc -c < model/railway-model.yml) bytes)"
fi
if [ -n "${CUBE_CONFIG_JS:-}" ]; then
  printenv CUBE_CONFIG_JS > cube.js
  log "wrote cube.js from CUBE_CONFIG_JS"
fi

if [ "${CUBE_SEED_SAMPLE_DATA:-false}" = true ] && [ -n "${CUBE_SEED_JS:-}" ]; then
  printenv CUBE_SEED_JS > /tmp/cube-seed.js
  node /tmp/cube-seed.js
fi

exec cubejs server
 | Start script: writes CUBE_MODEL and CUBE_CONFIG_JS, seeds the sample table if asked, then starts Cube (do not change) |
| `CUBE_API_URL` | Cube API | - | REST API base URL: POST or GET <this>/load with a JWT |
| `CUBE_SEED_JS` | Cube API | // Creates and fills the sample table `orders` (1000 rows, deterministic) when it is missing or empty.
// Runs before Cube starts when CUBE_SEED_SAMPLE_DATA=true. Postgres through `pg` (bundled with Cube's
// Postgres driver), ClickHouse through its HTTP interface. Waits up to 10 minutes for the database.
const type = process.env.CUBEJS_DB_TYPE;
const host = process.env.CUBEJS_DB_HOST;
const port = process.env.CUBEJS_DB_PORT;
const db = process.env.CUBEJS_DB_NAME;
const user = process.env.CUBEJS_DB_USER;
const pass = process.env.CUBEJS_DB_PASS;
const log = (m) => console.log(`cube-seed: ${m}`);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

const PG = {
  create: `CREATE TABLE IF NOT EXISTS orders (
    id integer PRIMARY KEY, created_at timestamp NOT NULL, status text NOT NULL,
    category text NOT NULL, city text NOT NULL, amount numeric(10,2) NOT NULL)`,
  count: `SELECT count(*)::int AS n FROM orders`,
  insert: `INSERT INTO orders
    SELECT g,
      timestamp '2025-01-01' + make_interval(days => (g * 37) % 365, hours => (g * 7) % 24),
      CASE WHEN g % 10 < 6 THEN 'completed' WHEN g % 10 < 8 THEN 'shipped'
           WHEN g % 10 < 9 THEN 'processing' ELSE 'cancelled' END,
      (ARRAY['Electronics','Books','Home','Toys','Sports'])[(g / 10) % 5 + 1],
      (ARRAY['Berlin','London','New York','Paris','Tokyo','Toronto'])[g % 6 + 1],
      5 + ((g * 7919) % 50000) / 100.0
    FROM generate_series(1, 1000) AS g`,
};

const CH = {
  create: `CREATE TABLE IF NOT EXISTS orders (
    id UInt32, created_at DateTime('UTC'), status LowCardinality(String),
    category LowCardinality(String), city LowCardinality(String), amount Decimal(10, 2))
    ENGINE = MergeTree ORDER BY (created_at, id)`,
  count: `SELECT count() FROM orders`,
  insert: `INSERT INTO orders
    SELECT number,
      toDateTime('2025-01-01 00:00:00', 'UTC') + ((number * 37) % 365) * 86400 + ((number * 7) % 24) * 3600,
      multiIf(number % 10 < 6, 'completed', number % 10 < 8, 'shipped', number % 10 < 9, 'processing', 'cancelled'),
      ['Electronics','Books','Home','Toys','Sports'][intDiv(number, 10) % 5 + 1],
      ['Berlin','London','New York','Paris','Tokyo','Toronto'][number % 6 + 1],
      toDecimal64(5, 2) + toDecimal64((number * 7919) % 50000, 2) / 100
    FROM numbers(1, 1000)`,
};

async function pgRun(sqls) {
  const { Client } = require('pg');
  const c = new Client({ host, port: Number(port || 5432), database: db, user, password: pass,
    ssl: process.env.CUBEJS_DB_SSL === 'true' ? { rejectUnauthorized: false } : false });
  await c.connect();
  try {
    await c.query(sqls.create);
    const n = (await c.query(sqls.count)).rows[0].n;
    if (n > 0) return n;
    await c.query(sqls.insert);
    return -(await c.query(sqls.count)).rows[0].n;
  } finally {
    await c.end();
  }
}

async function chQuery(sql) {
  const url = `http://${host}:${port || 8123}/?database=${encodeURIComponent(db || 'default')}`;
  const r = await fetch(url, { method: 'POST', body: sql,
    headers: { 'X-ClickHouse-User': user || 'default', 'X-ClickHouse-Key': pass || '' } });
  const t = await r.text();
  if (!r.ok) throw new Error(`ClickHouse ${r.status}: ${t.slice(0, 300)}`);
  return t.trim();
}

async function chRun(sqls) {
  await chQuery(sqls.create);
  const n = Number(await chQuery(sqls.count));
  if (n > 0) return n;
  await chQuery(sqls.insert);
  return -Number(await chQuery(sqls.count));
}

async function main() {
  const run = { postgres: () => pgRun(PG), clickhouse: () => chRun(CH) }[type];
  if (!run) {
    log(`no sample data for CUBEJS_DB_TYPE=${type}; skipped`);
    return;
  }
  const end = Date.now() + 10 * 60 * 1000;
  for (;;) {
    try {
      const n = await run();
      log(n < 0 ? `created orders with ${-n} sample rows` : `orders already has ${n} rows; left as is`);
      return;
    } catch (e) {
      if (Date.now() > end) {
        log(`giving up: ${e.message}`);
        process.exit(1);
      }
      log(`waiting for ${type} at ${host}:${port}: ${e.message}`);
      await sleep(5000);
    }
  }
}

main();
 | Sample data script used when CUBE_SEED_SAMPLE_DATA=true (do not change) |
| `CUBEJS_DB_SSL` | Cube API | false | true to connect to the database over TLS |
| `CUBEJS_DB_HOST` | Cube API | - | Database host |
| `CUBEJS_DB_NAME` | Cube API | - | Database name |
| `CUBEJS_DB_PASS` | Cube API | - | Database password |
| `CUBEJS_DB_PORT` | Cube API | - | Database port |
| `CUBEJS_DB_TYPE` | Cube API | clickhouse | Database driver: postgres, clickhouse, mysql, bigquery, snowflake, duckdb, ... (https://docs.cube.dev/admin/connect-to-data/data-sources) |
| `CUBEJS_DB_USER` | Cube API | (secret) | Database user. Some sources (e.g. Postgres) stage pre-aggregations in a prod_pre_aggregations schema before Cube Store loads them, so the user needs write access there |
| `CUBE_CONFIG_JS` | Cube API | - | Optional cube.js configuration (JavaScript), written to cube.js at every start, e.g. for queryRewrite (row-level security) or contextToAppId (multi-tenancy). Empty: configured by environment variables |
| `CUBEJS_DEV_MODE` | Cube API | false | Keep false. true opens the Playground and lets requests through without a valid token |
| `CUBEJS_LOG_LEVEL` | Cube API | info | Log level: error, warn, info or trace |
| `CUBEJS_TELEMETRY` | Cube API | false | Send anonymous usage data to Cube (true/false) |
| `CUBEJS_API_SECRET` | Cube API | (secret) | Secret that signs and verifies API tokens (JWT, HS256), generated. Every request needs 'Authorization: Bearer <JWT signed with this secret>'. Changing it invalidates all tokens |
| `CUBEJS_CUBESTORE_HOST` | Cube API | - | Cube Store router on the private network (auto-configured) |
| `CUBEJS_CUBESTORE_PORT` | Cube API | 3030 | Cube Store router HTTP port (auto-configured) |
| `CUBE_SEED_SAMPLE_DATA` | Cube API | true | true: before Cube starts, create the sample table `orders` (1000 rows) in Postgres or ClickHouse when it is missing or empty. Never touches other tables |
| `PORT` | ClickHouse | 8123 | HTTP port ClickHouse listens on (private network only) |
| `CLICKHOUSE_DB` | ClickHouse | railway | Database created on first start; Cube reads it |
| `CLICKHOUSE_URL` | ClickHouse | - | Connection URL for other services in the project (private network) |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | User created on first start (replaces 'default') |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | User password (generated) |
| `CLICKHOUSE_SKIP_USER_SETUP` | ClickHouse | 0 | Keep 0: 1 leaves the default user without a password |
| `PORT` | Cube Store Router | 3031 | Status port (/livez, /readyz); Railway's healthcheck uses it |
| `CUBESTORE_WORKERS` | Cube Store Router | - | Comma-separated worker addresses. To add a worker, duplicate Cube Store Worker, give it a new name and append ${{<name>.RAILWAY_PRIVATE_DOMAIN}}:10001 here and in every worker |
| `CUBESTORE_META_PORT` | Cube Store Router | 9999 | Metastore port the workers connect to |
| `CUBESTORE_TELEMETRY` | Cube Store Router | false | Send anonymous usage data to Cube |
| `CUBESTORE_SERVER_NAME` | Cube Store Router | - | This router's address in the cluster (auto-configured) |
| `CUBESTORE_MINIO_BUCKET` | Cube Store Router | - | Railway Bucket that holds pre-aggregation files and metastore snapshots (auto-configured) |
| `CUBESTORE_MINIO_REGION` | Cube Store Router | - | Bucket region (auto-configured) |
| `CUBESTORE_HTTP_BIND_ADDR` | Cube Store Router | [::]:3030 | Cube API connects here (IPv4 and IPv6) |
| `CUBESTORE_META_BIND_ADDR` | Cube Store Router | [::]:9999 | Metastore listen address (IPv4 and IPv6) |
| `CUBESTORE_MINIO_SUB_PATH` | Cube Store Router | cubestore | Folder in the bucket |
| `CUBESTORE_STATUS_BIND_ADDR` | Cube Store Router | [::]:3031 | Status listen address (IPv4 and IPv6) |
| `CUBESTORE_MINIO_ACCESS_KEY_ID` | Cube Store Router | - | Bucket access key (auto-configured) |
| `CUBESTORE_MINIO_SERVER_ENDPOINT` | Cube Store Router | - | Bucket S3 endpoint (auto-configured) |
| `CUBESTORE_MINIO_SECRET_ACCESS_KEY` | Cube Store Router | (secret) | Bucket secret key (auto-configured) |

## Configuration

- **Start command:** `/bin/bash -c 'printenv CUBE_RUN_SH > /tmp/cube-run.sh && exec bash /tmp/cube-run.sh'`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'if [ -n "$RAILWAY_CH_SYSTEM_LOGS_XML" ]; then printf "%s" "$RAILWAY_CH_SYSTEM_LOGS_XML" > /etc/clickhouse-server/config.d/railway-system-logs.xml; fi; exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/cube-18-clickhouse-268)
