# Deploy nami on Railway

OpenTelemetry collector, DuckDB, and read-only MCP server for AI agents.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nami)

## About

[nami](https://github.com/ANcpLua/nami) is an open-source, single-container OpenTelemetry collector and read-only MCP server built for AI coding agents. It pairs a .NET 11 NativeAOT collector backed by embedded DuckDB 2.0 with a Bun stateless Streamable HTTP MCP host (2026-07-28 spec) so agents can inspect traces, logs, metrics, sessions, and OTel semantic conventions directly.

Hosting nami requires one container (`ghcr.io/ancplua/nami:latest`, multi-arch `linux/amd64` and `linux/arm64`) attached to a persistent Railway Volume at `/data`. This template configures dual-stack IPv6 (`NAMI_BIND_ADDRESS=::`) so sibling Railway services ingest OTLP traces, metrics, and logs over Railway's private network (`http://${{nami.RAILWAY_PRIVATE_DOMAIN}}:4318`) with zero public egress, while exposing a read-key-protected Streamable HTTP `/mcp` endpoint and unauthenticated `/health` readiness check on port `5100`. Separate `NAMI_INGEST_KEY` and `NAMI_READ_KEY` secrets are generated automatically with `${{secret(32)}}`, while Railway's volume-backed non-overlapping deploy behavior and `RAILWAY_RUN_UID=0` keep DuckDB's single-writer volume lock clean across redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nami | `ghcr.io/ancplua/nami:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5100 | Public HTTP port for /mcp and /health. |
| `NAMI_READ_KEY` | - | Auto-generated read-only key for AI agents connecting to your public /mcp endpoint. |
| `NAMI_DATA_PATH` | /data/nami.duckdb | DuckDB database file path on the persistent /data volume. |
| `NAMI_INGEST_KEY` | - | Auto-generated write-only OTLP ingest key; reference as ${{nami.NAMI_INGEST_KEY}} from sibling services. |
| `NAMI_BIND_ADDRESS` | :: | Dual-stack IPv6/IPv4 bind for Railway private network (*.railway.internal) and public proxy. |
| `NAMI_OTLP_AUTH_MODE` | ApiKey | Enforces x-otlp-api-key authentication on OTLP ingest and /mcp. |
| `NAMI_OTLP_PROJECT_KEYS` | - | Maps NAMI_INGEST_KEY (ingest) and NAMI_READ_KEY (read) roles for the default project. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/nami)
