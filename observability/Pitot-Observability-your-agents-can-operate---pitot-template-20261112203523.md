# Deploy Pitot: Observability your agents can operate. on Railway

Self-hosted OpenTelemetry observability with an AI agent and MCP server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pitot-template-20261112203523)

## About

Pitot is single-binary observability your agents can operate. Send OpenTelemetry traces, logs and metrics to one service, store them as Parquet you own, and investigate them with Pitot's built-in agent or your own agent over MCP.

This template runs the official `labstack/pitot` image as one Railway service with a persistent volume at `/var/lib/pitot/data`. That volume holds telemetry Parquet, rebuildable DuckDB query state and the SQLite control database (users, dashboards, alerts). The template generates the sign-in secret and a first ingest token, sets `PITOT_PUBLIC_URL` to the service's Railway domain so MCP works out of the box, and checks `/healthz` on every deploy.

After the first deploy:

1. Open the service's **Deploy Logs** and find the `PITOT SETUP` block. Replace `http://127.0.0.1:7520` in its URL with your Railway domain (`https://.up.railway.app`) and open it within one hour to create the administrator.
2. Copy `PITOT_INGEST_TOKEN` from the service's **Variables** tab. Setup does not display it again because the template already set it.
3. Point an OpenTelemetry exporter at the service:

   ```sh
   export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
   export OTEL_EXPORTER_OTLP_ENDPOINT=https://
   export OTEL_EXPORTER_OTLP_HEADERS="authorization=Bearer%20"
   ```

   Services in the same Railway project can skip the public internet and use `http://pitot.railway.internal:7520`, which also carries OTLP/gRPC.
4. Connect your own agent over MCP: `claude mcp add --transport http pitot https:///mcp`.

To enable the built-in agent, set `PITOT_AI_PROVIDER` to `anthropic` or `openai` and add `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`.

Pitot has no passwords. Sessions end after 12 hours idle or 7 days total; for later sign-ins, set `PITOT_SMTP_HOST`, `PITOT_SMTP_USERNAME`, `PITOT_SMTP_PASSWORD` and `PITOT_SMTP_FROM` to receive email codes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Pitot | `labstack/pitot:2026.11.7-alpha` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 7520 |
| `PITOT_ADDR` | :7520 |
| `PITOT_DATA_DIR` | /var/lib/pitot/data |
| `PITOT_INGEST_TOKEN` | (secret) |
| `PITOT_RETENTION_DAYS` | 30 |
| `PITOT_AUTH_CODE_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/pitot/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/pitot-template-20261112203523)
