# Deploy Langflow on Railway

Self-hosted Langflow: build AI agents and RAG apps visually, with Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-self-hosted)

## About

![Langflow logo](https://raw.githubusercontent.com/langflow-ai/langflow/main/docs/static/img/langflow-logo-color-black-solid.svg)

Langflow is the open-source visual builder for AI agents and RAG apps, with **155,000+ GitHub stars**: drag components for models, vector stores, tools and memory onto a canvas, test them live, and expose any flow as an API or MCP server. Hosted agent platforms like Lindy start at $49.99 per user per month — self-host Langflow on Railway for ~$10–20/month plus your model usage.

---

Langflow runs Python components and can execute code, so a public instance needs a real login, a persistent database and a fixed secret for stored credentials. Run locally with defaults, it auto-logs everyone in as the superuser — fine on a laptop, dangerous on the internet.

On Railway, Langflow gets an HTTPS domain, a Postgres database and a generated `LANGFLOW_SECRET_KEY`. You add a superuser password and it's ready for your team.

**Set a superuser password before you deploy.** Current Langflow images turn auto-login off and refuse to start without `LANGFLOW_SUPERUSER_PASSWORD`. Set `LANGFLOW_SUPERUSER` and `LANGFLOW_SUPERUSER_PASSWORD`, keep `LANGFLOW_AUTO_LOGIN=false`, and consider `LANGFLOW_NEW_USER_IS_ACTIVE=false` so new accounts need approval.

Typical cost: **~$10–20/month** on Railway (Langflow uses about 1–2 GB of RAM), plus the model API usage you choose. Lindy's Team plan is $49.99 per active user per month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:latest` | Database |
| Langflow | `langflowai/langflow:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database |
| `PGPRIVATEHOST` | Postgres | - | Railway Private Domain |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PRIVATE_URL` | Postgres | - | URL to connect to Postgres database |
| `PORT` | Langflow | 7860 | Port Langflow listens on; the Railway domain points here. Leave it at 7860. |
| `LANGFLOW_PORT` | Langflow | - | Langflow's own port setting, mirrors PORT. |
| `LANGFLOW_LOG_LEVEL` | Langflow | debug | How much Langflow logs: debug, info, warning or error. |
| `LANGFLOW_SECRET_KEY` | Langflow | (secret) | Encrypts stored credentials. Generated; never change it. |
| `LANGFLOW_DATABASE_URL` | Langflow | - | Postgres connection for flows and users. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-self-hosted)
