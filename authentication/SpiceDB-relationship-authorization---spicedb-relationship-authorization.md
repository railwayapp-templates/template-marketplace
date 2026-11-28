# Deploy SpiceDB relationship authorization on Railway

Durable relationship-based authorization with PostgreSQL.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/spicedb-relationship-authorization)

## About

SpiceDB is an Apache-2.0 permissions database inspired by Google Zanzibar. This template runs the official distroless SpiceDB 1.57.1 image as a non-root user with no shell, backed by PostgreSQL over TLS, with generated API authentication, Watch support, and a public HTTP gateway that holds no credentials.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SpiceDB Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| SpiceDB | `authzed/spicedb:v1.57.1@sha256:9ea6df2d3cca23ed63aa7205639cf6babaaf1dc9a264ffb1f50c6455658fd6ba` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16@sha256:adef7728e0a3e5e697273db45480f0d0e84100652cd228f60e7bf5bca287772e` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SpiceDB Gateway | 8080 | - |
| `UPSTREAM` | SpiceDB Gateway | - | Private SpiceDB REST endpoint, read by Caddy from its environment. |
| `GATEWAY_CONFIG` | SpiceDB Gateway | :8080 {
  reverse_proxy http://{$UPSTREAM}
} | Caddy REST proxy configuration. Health checks use SpiceDB's unauthenticated /healthz route. |
| `PORT` | SpiceDB | 8443 | - |
| `SPICEDB_HTTP_ADDR` | SpiceDB | :8443 | - |
| `SPICEDB_HTTP_ENABLED` | SpiceDB | true | Enables the REST gateway on port 8443. |
| `SPICEDB_DATASTORE_ENGINE` | SpiceDB | postgres | - |
| `SPICEDB_DATASTORE_CONN_URI` | SpiceDB | - | Private PostgreSQL connection over TLS (sslmode=require) used by migrations and SpiceDB. |
| `SPICEDB_GRPC_PRESHARED_KEY` | SpiceDB | - | Generated administrator bearer key for REST and gRPC clients. |
| `SPICEDB_SKIP_RELEASE_CHECK` | SpiceDB | true | - |
| `SPICEDB_TELEMETRY_ENDPOINT` | SpiceDB | - | Empty by default to disable upstream telemetry. |
| `SPICEDB_DATASTORE_CONN_POOL_READ_MAX_OPEN` | SpiceDB | 10 | - |
| `SPICEDB_DATASTORE_CONN_POOL_READ_MIN_OPEN` | SpiceDB | 2 | - |
| `SPICEDB_DATASTORE_CONN_POOL_WRITE_MAX_OPEN` | SpiceDB | 5 | - |
| `SPICEDB_DATASTORE_CONN_POOL_WRITE_MIN_OPEN` | SpiceDB | 2 | - |
| `PORT` | Postgres | 5432 | - |
| `POSTGRES_DB` | Postgres | spicedb | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated PostgreSQL password. |
| `POSTGRES_INITDB_ARGS` | Postgres | -c track_commit_timestamp=on | Enables commit timestamps for the SpiceDB Watch API. |

## Configuration

- **Start command:** `/bin/sh -ec 'printf "%s\n" "$GATEWAY_CONFIG" >/tmp/Caddyfile; exec caddy run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/usr/local/bin/spicedb serve`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/spicedb-relationship-authorization)
