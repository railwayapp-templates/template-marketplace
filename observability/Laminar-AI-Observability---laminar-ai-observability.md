# Deploy Laminar AI Observability on Railway

Laminar LLM tracing and evals with ClickHouse behind a password gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laminar-ai-observability)

## About

Laminar is an open source observability platform built for AI agents. It records every LLM call, tool call and agent step as OpenTelemetry traces, lets you search and query them with SQL, run evals, build datasets from real traces and chart cost, latency and token usage on custom dashboards. One line of SDK code traces the Vercel AI SDK, LangChain, OpenAI, Anthropic, Gemini, Browser Use and more.

Hosting Laminar means running five containers together: the Next.js dashboard, the Rust app server that ingests traces, ClickHouse for spans and traces, Postgres for users, projects and API keys, and Quickwit for full text search. This template deploys upstream's lightweight self-hosting stack pinned to release `v0.3.4`, gives ClickHouse, Quickwit and Postgres their own volumes, generates every secret, runs all migrations on first boot and adds a small Caddy gateway as the only public service. The gateway puts the dashboard behind a generated login and forwards only the SDK API under `/v1`, where every request needs a project API key. That matters because a self-hosted Laminar signs in anyone with any email and no password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |
| laminar-app-server | `ghcr.io/lmnr-ai/app-server:v0.3.4` | Worker |
| laminar-frontend | `ghcr.io/lmnr-ai/frontend:v0.3.4` | Worker |
| laminar-gateway | `caddy:2.11-alpine` | Web service |
| Quickwit | `quickwit/quickwit:v0.9.1` | Database |
| ClickHouse | `clickhouse/clickhouse-server:26.5.7.64` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | laminar | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private-network connection string used by the Laminar services. |
| `PORT` | laminar-app-server | 8000 | App server HTTP port (REST API, OTLP/HTTP ingestion, /health). Railway's healthcheck probes it. |
| `GRPC_PORT` | laminar-app-server | 8001 | App server gRPC ingestion port (private network only in this template). |
| `ENVIRONMENT` | laminar-app-server | LITE | Upstream lightweight mode: in-process queue instead of RabbitMQ. Do not change to FULL without adding RabbitMQ. |
| `LLM_API_KEY` | laminar-app-server | (secret) | Optional. API key for LLM_PROVIDER. |
| `DATABASE_URL` | laminar-app-server | - | Postgres connection string. |
| `LLM_BASE_URL` | laminar-app-server | - | Optional. Base URL of an OpenAI compatible gateway. |
| `LLM_PROVIDER` | laminar-app-server | - | Optional. Same value as on the dashboard service. Enables server side AI features. |
| `CLICKHOUSE_URL` | laminar-app-server | - | ClickHouse HTTP endpoint on the private network (includes the port). |
| `AEAD_SECRET_KEY` | laminar-app-server | (secret) | Exactly 32 bytes as 64 hex characters. Encrypts stored LLM provider credentials. Never rotate it or stored credentials become unreadable. |
| `CLICKHOUSE_USER` | laminar-app-server | (secret) | ClickHouse user. |
| `NEXT_PUBLIC_URL` | laminar-app-server | - | Public origin of the dashboard, used in links. |
| `NEXT_INTERNAL_URL` | laminar-app-server | - | Private URL of the dashboard, used to fetch its JWKS for CLI tokens. |
| `CLICKHOUSE_RO_USER` | laminar-app-server | (secret) | User for the SQL editor and the SQL API. Upstream compose uses the same user as CLICKHOUSE_USER; point it at a dedicated read-only ClickHouse user to harden. |
| `WAIT_POSTGRES_HOST` | laminar-app-server | - | Host the start command waits for (port 5432) before starting the app server, like depends_on in the upstream compose file. |
| `WAIT_QUICKWIT_HOST` | laminar-app-server | - | Host the start command waits for (port 7281). The app server connects to Quickwit once at boot and disables search if it is not up. |
| `CLICKHOUSE_PASSWORD` | laminar-app-server | (secret) | ClickHouse password. |
| `QUICKWIT_INGEST_URL` | laminar-app-server | - | Quickwit gRPC ingest endpoint. |
| `QUICKWIT_SEARCH_URL` | laminar-app-server | - | Quickwit REST endpoint (full text search). |
| `SHARED_SECRET_TOKEN` | laminar-app-server | (secret) | Shared token from the upstream compose file. |
| `CLICKHOUSE_RO_PASSWORD` | laminar-app-server | (secret) | Password for CLICKHOUSE_RO_USER. |
| `QUICKWIT_SPANS_INDEX_ID` | laminar-app-server | spans_v2 | Quickwit index that spans are written to. |
| `PORT` | laminar-frontend | 5667 | Dashboard listen port (Next.js reads PORT). Railway's healthcheck probes it. |
| `HOSTNAME` | laminar-frontend | :: | Next.js bind host. :: is dual stack, so both the IPv4 healthcheck and the IPv6 private network reach it. |
| `BACKEND_URL` | laminar-frontend | - | Private URL of the app server HTTP API. |
| `ENVIRONMENT` | laminar-frontend | LITE | Upstream lightweight mode (docker-compose.yml): no RabbitMQ or Redis, migrations run on boot. Do not change to FULL without adding those services. |
| `LLM_API_KEY` | laminar-frontend | (secret) | Optional. API key for LLM_PROVIDER. |
| `DATABASE_URL` | laminar-frontend | - | Postgres connection string. Migrations run automatically on boot. |
| `LLM_BASE_URL` | laminar-frontend | - | Optional. Base URL of an OpenAI compatible gateway. |
| `LLM_PROVIDER` | laminar-frontend | - | Optional. openai, gemini, bedrock, azure_chat_completions, azure_responses or azure_anthropic. Enables chat with trace and SQL with AI. |
| `NEXTAUTH_URL` | laminar-frontend | - | Public origin of the dashboard (the gateway domain). Better Auth uses it for cookies and origin checks. Update it if you add a custom domain. |
| `AUTH_GITHUB_ID` | laminar-frontend | - | Optional. GitHub OAuth client id. With both GitHub variables set the any email sign in form is replaced by GitHub sign in. |
| `BACKEND_RT_URL` | laminar-frontend | - | Private URL of the app server realtime (SSE) port. |
| `CLICKHOUSE_URL` | laminar-frontend | - | ClickHouse HTTP endpoint on the private network (includes the port). |
| `AEAD_SECRET_KEY` | laminar-frontend | (secret) | Encrypts stored LLM provider credentials. Must match the app server. |
| `CLICKHOUSE_USER` | laminar-frontend | (secret) | ClickHouse user. |
| `NEXTAUTH_SECRET` | laminar-frontend | (secret) | Signs session cookies and JWTs. |
| `NEXT_PUBLIC_URL` | laminar-frontend | - | Public origin of the dashboard, used in links. |
| `AUTH_GITHUB_SECRET` | laminar-frontend | (secret) | Optional. GitHub OAuth client secret. |
| `CLICKHOUSE_RO_USER` | laminar-frontend | (secret) | User for the SQL editor and the SQL API. Upstream compose uses the same user as CLICKHOUSE_USER; point it at a dedicated read-only ClickHouse user to harden. |
| `CLICKHOUSE_PASSWORD` | laminar-frontend | (secret) | ClickHouse password. |
| `PUBLIC_API_BASE_URL` | laminar-frontend | - | Public base URL of the SDK API shown in the dashboard. |
| `QUICKWIT_SEARCH_URL` | laminar-frontend | - | Quickwit REST endpoint. The dashboard creates the search indexes on boot. |
| `SHARED_SECRET_TOKEN` | laminar-frontend | (secret) | Shared token from the upstream compose file. Must match the app server. |
| `CLICKHOUSE_RO_PASSWORD` | laminar-frontend | (secret) | Password for CLICKHOUSE_RO_USER. |
| `LAMINAR_TELEMETRY_DISABLED` | laminar-frontend | true | Laminar's anonymous self-host usage telemetry. Off in this template; set to false to opt in. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | laminar-frontend | true | Alpine image: needed to resolve Railway private domains. |
| `PORT` | laminar-gateway | 8080 | Port the gateway listens on. Railway probes /gateway-health on it. |
| `UI_PASSWORD` | laminar-gateway | (secret) | Password for the browser login prompt. Generated on deploy. Laminar's self-hosted sign in accepts any email with no password, so this prompt is the only thing protecting the dashboard. |
| `UI_USERNAME` | laminar-gateway | (secret) | Username for the browser login prompt in front of the Laminar dashboard. |
| `API_UPSTREAM` | laminar-gateway | - | Private address of the Laminar app server. Only /v1/* (the project API key authenticated SDK surface) is forwarded, without basic auth. |
| `FRONTEND_UPSTREAM` | laminar-gateway | - | Private address of the Laminar dashboard. Everything except /v1/* goes here, behind basic auth. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | laminar-gateway | true | Alpine image: needed to resolve Railway private domains. |
| `PORT` | Quickwit | 7280 | Quickwit REST port, used by Railway's healthcheck (/health/livez). gRPC ingest is on 7281. |
| `QW_DATA_DIR` | Quickwit | /quickwit/qwdata | Index data directory (on the volume). |
| `QW_LISTEN_ADDRESS` | Quickwit | 0.0.0.0 | Bind address (the image default). Quickwit has no authentication, so this service has no public domain. |
| `QW_DISABLE_TELEMETRY` | Quickwit | 1 | Turns off Quickwit's anonymous usage telemetry. |
| `PORT` | ClickHouse | 8123 | ClickHouse HTTP port, used by Railway's healthcheck (/ping). |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user created on first boot by the image entrypoint. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Generated ClickHouse password. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `bash -c 'for i in $(seq 1 90); do (exec 3<>/dev/tcp/$WAIT_POSTGRES_HOST/5432) 2>/dev/null && (exec 3<>/dev/tcp/$WAIT_QUICKWIT_HOST/7281) 2>/dev/null && break; sleep 2; done; exec ./app-server'`
- **Healthcheck:** `/health`
- **Healthcheck:** `/api/auth/ok`
- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VUlfVVNFUk5BTUU6P1VJX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtVSV9QQVNTV09SRDo/VUlfUEFTU1dPUkQgaXMgcmVxdWlyZWR9Igo6ICIke0ZST05URU5EX1VQU1RSRUFNOj9GUk9OVEVORF9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCjogIiR7QVBJX1VQU1RSRUFNOj9BUElfVVBTVFJFQU0gaXMgcmVxdWlyZWR9IgpIQVNIPSIkKGNhZGR5IGhhc2gtcGFzc3dvcmQgLS1wbGFpbnRleHQgIiRVSV9QQVNTV09SRCIpIgpwcmludGYgJyVzXG4nIFwKICAneycgXAogICcgIGF1dG9faHR0cHMgb2ZmJyBcCiAgJyAgYWRtaW4gb2ZmJyBcCiAgJyAgc2VydmVycyB7JyBcCiAgJyAgICBwcm90b2NvbHMgaDEgaDJjJyBcCiAgJyAgfScgXAogICd9JyBcCiAgIjokUE9SVCB7IiBcCiAgJyAgaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7JyBcCiAgJyAgICByZXNwb25kICJvayIgMjAwJyBcCiAgJyAgfScgXAogICcgIEBpbmdlc3QgcGF0aCAvdjEgL3YxLyonIFwKICAnICBoYW5kbGUgQGluZ2VzdCB7JyBcCiAgIiAgICByZXZlcnNlX3Byb3h5ICRBUElfVVBTVFJFQU0iIFwKICAnICB9JyBcCiAgJyAgaGFuZGxlIHsnIFwKICAnICAgIGJhc2ljX2F1dGggeycgXAogICIgICAgICAkVUlfVVNFUk5BTUUgJEhBU0giIFwKICAnICAgIH0nIFwKICAiICAgIHJldmVyc2VfcHJveHkgJEZST05URU5EX1VQU1RSRUFNIHsiIFwKICAnICAgICAgaGVhZGVyX3VwIC1BdXRob3JpemF0aW9uJyBcCiAgJyAgICB9JyBcCiAgJyAgfScgXAogICd9JyA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlCmV4ZWMgY2FkZHkgcnVuIC0tY29uZmlnIC9ldGMvY2FkZHkvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGUK | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `quickwit run`
- **Healthcheck:** `/health/livez`
- **Volume:** `/quickwit/qwdata`
- **Start command:** `bash -c 'mkdir -p /etc/clickhouse-server/config.d /etc/clickhouse-server/users.d && echo PD94bWwgdmVyc2lvbj0iMS4wIj8+CjxjbGlja2hvdXNlPgogICAgPCEtLSBSYWlsd2F5IHByaXZhdGUgbmV0d29ya2luZyBpcyBJUHY2OiBsaXN0ZW4gb24gZXZlcnkgYWRkcmVzcy4gLS0+CiAgICA8bGlzdGVuX2hvc3Q+Ojo8L2xpc3Rlbl9ob3N0PgogICAgPGxpc3Rlbl90cnk+MTwvbGlzdGVuX3RyeT4KICAgIDxsb2dnZXI+CiAgICAgICAgPGxldmVsPndhcm5pbmc8L2xldmVsPgogICAgICAgIDxjb25zb2xlPnRydWU8L2NvbnNvbGU+CiAgICA8L2xvZ2dlcj4KICAgIDwhLS0gU2FtZSBhcyB1cHN0cmVhbSBjbGlja2hvdXNlLXNlcnZlci1jb25maWcueG1sOiBkcm9wIGludGVybmFsIHRlbGVtZXRyeSBsb2dzLiAtLT4KICAgIDx0cmFjZV9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8dGV4dF9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8cGFydF9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8bWV0cmljX2xvZyByZW1vdmU9IjEiLz4KICAgIDxhc3luY2hyb25vdXNfbWV0cmljX2xvZyByZW1vdmU9IjEiLz4KICAgIDxiYWNrZ3JvdW5kX3NjaGVkdWxlX3Bvb2xfbG9nIHJlbW92ZT0iMSIvPgogICAgPHF1ZXJ5X21ldHJpY19sb2cgcmVtb3ZlPSIxIi8+CiAgICA8cXVlcnlfdGhyZWFkX2xvZyByZW1vdmU9IjEiLz4KICAgIDxxdWVyeV92aWV3c19sb2cgcmVtb3ZlPSIxIi8+CiAgICA8c2Vzc2lvbl9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8Y3Jhc2hfbG9nIHJlbW92ZT0iMSIvPgogICAgPG9wZW50ZWxlbWV0cnlfc3Bhbl9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8em9va2VlcGVyX2xvZyByZW1vdmU9IjEiLz4KICAgIDxibG9iX3N0b3JhZ2VfbG9nIHJlbW92ZT0iMSIvPgogICAgPHByb2Nlc3NvcnNfcHJvZmlsZV9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8YXN5bmNocm9ub3VzX2luc2VydF9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8cXVlcnlfbG9nPgogICAgICAgIDx0dGw+ZXZlbnRfZGF0ZSArIElOVEVSVkFMIDMgREFZIERFTEVURTwvdHRsPgogICAgPC9xdWVyeV9sb2c+CiAgICA8ZXJyb3JfbG9nPgogICAgICAgIDx0dGw+ZXZlbnRfZGF0ZSArIElOVEVSVkFMIDMgREFZIERFTEVURTwvdHRsPgogICAgPC9lcnJvcl9sb2c+CjwvY2xpY2tob3VzZT4K | base64 -d > /etc/clickhouse-server/config.d/lmnr.xml && echo PD94bWwgdmVyc2lvbj0iMS4wIj8+CjxjbGlja2hvdXNlPgogICAgPHByb2ZpbGVzPgogICAgICAgIDxkZWZhdWx0PgogICAgICAgICAgICA8ZGF0ZV90aW1lX2lucHV0X2Zvcm1hdCByZXBsYWNlPSJyZXBsYWNlIj5iZXN0X2VmZm9ydDwvZGF0ZV90aW1lX2lucHV0X2Zvcm1hdD4KICAgICAgICA8L2RlZmF1bHQ+CiAgICA8L3Byb2ZpbGVzPgo8L2NsaWNraG91c2U+Cg== | base64 -d > /etc/clickhouse-server/users.d/lmnr.xml && exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/laminar-ai-observability)
