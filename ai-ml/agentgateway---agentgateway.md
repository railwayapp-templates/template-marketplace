# Deploy agentgateway on Railway

LLM, MCP, and A2A gateway with Postgres analytics and a built-in UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentgateway)

## About

agentgateway is an open-source agentic proxy for AI agents, MCP servers, and A2A traffic. It routes LLM, MCP, and agent-to-agent traffic through one Rust data plane with a built-in admin UI, per-request cost analytics, virtual keys, and budgets — no agent framework lock-in.

Hosting runs the gateway as one service next to a managed PostgreSQL database. The configuration file is the read-only baseline; every edit made in the admin UI is stored in hybrid mode inside PostgreSQL, so UI changes and analytics survive redeploys without a volume. Each proxied LLM request is logged to Postgres for the cost dashboard and key budgets. The gateway listens on port `4000`, serves the admin UI at `/ui`, and exposes an unauthenticated `/healthz` route for the Railway health check. The UI is locked by default and unlocks with one environment variable holding an htpasswd credential.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agentgateway | [codestorm-official/agentgateway](https://github.com/codestorm-official/agentgateway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SESSION_KEY` | agentgateway | - | Required. Stable UI session key. Must be 64 hex characters (32 bytes). |
| `DATABASE_URL` | agentgateway | - | Required. Reference to the Railway PostgreSQL service. |
| `AGW_UI_HTPASSWD` | agentgateway | admin:x | Required. Admin UI credential (htpasswd line). The default below keeps the UI LOCKED. Unlock it after the first deploy - see section 5. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/agentgateway)
