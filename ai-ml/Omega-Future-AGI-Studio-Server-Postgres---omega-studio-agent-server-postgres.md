# Deploy Omega (Future AGI): Studio + Server + Postgres. on Railway

Future AGI Omega 1.8: Studio UI, headless A2A Server and SSL Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omega-studio-agent-server-postgres)

## About

Omega is Future AGI's open-source agent framework for TypeScript and Python. Omega also runs LangGraph and CrewAI projects through its framework adapters, so this template is a self-hosted way to run those agent projects on your own Railway account instead of a managed hosting platform. This template deploys Omega 1.8.1 as three services: **Omega Studio** (the UI), a headless **Omega Server** (API with A2A support) and a **Postgres** run store. Run history stays durable in Postgres instead of living in a single SQLite file, and the server can be called from the stock LangGraph SDK, an A2A client or the Python `omega-client`.

The template starts three services. **Omega Studio** is the UI for running, inspecting, forking and approving agent runs. **Omega Server** is a headless API that your own code and other agents call, with its own token. **Postgres** is a private, SSL-protected run store in the `omega_studio` schema, shared so Studio and Server list, read, fork and cancel the same runs. Each Omega service idles at about 0.35 GB RAM and Postgres at about 0.12 GB, as measured on Railway.

### Quickstart (about 2 minutes)

1. Wait until **Omega Studio**, **Omega Server** and **Postgres** all show a green **Active** badge on the project canvas (about a minute).
2. Click **Omega Studio**. Its web address is shown under the service name (or open Settings, then Networking). Open the **Variables** tab and click the eye icon next to `OMEGA_SERVE_TOKEN` to reveal it, then copy it. This is Studio's own token: the Omega Server service has a different one.
3. Open the Studio address and paste the token when asked. To skip the prompt, open `https://YOUR-STUDIO-ADDRESS/#t=YOUR_STUDIO_TOKEN` instead. That link signs you in, so keep it private and do not share or bookmark it.
4. Try the **Order router** sample first. It needs no model key. Its CRM step fails once on purpose, so press Retry.
5. For the **Support**, **Draft and review** and **Research team** samples, add ONE model key to the Omega Studio **Variables**: `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or `GEMINI_API_KEY`. Railway redeploys Studio and the samples pick the key up. Optionally set `OMEGA_SAMPLE_MODEL` (for example `openrouter:openai/gpt-4o-mini`) to pin a model.
6. Only if you want to call Omega from your own code: use the **Omega Server** service's own `OMEGA_SERVE_TOKEN` (see below). You can ignore this at first.

Without a model key, the three model-backed samples fail with a message naming the variables to set. The token prompt is a safety feature: Studio runs agent code, so it is never left open on the public internet.

### Check the headless Omega Server

Replace `YOUR-OMEGA-SERVER-DOMAIN` with the public domain of the **Omega Server** service and `YOUR_SERVER_OMEGA_SERVE_TOKEN` with that service's own `OMEGA_SERVE_TOKEN`. The health check needs no token:

```bash
curl https://YOUR-OMEGA-SERVER-DOMAIN/health
```

Then list the agents the server exposes. Every other route needs the bearer token:

```bash
curl -H "Authorization: Bearer YOUR_SERVER_OMEGA_SERVE_TOKEN" \
  https://YOUR-OMEGA-SERVER-DOMAIN/studio/v1/entries
```

Or connect with the Python client (`pip install omega-client`, Python 3.10+):

```python
from omega_client import connect

client = connect("https://YOUR-OMEGA-SERVER-DOMAIN", "YOUR_SERVER_OMEGA_SERVE_TOKEN")
print(client.entries())
```

### Use it with LangGraph, CrewAI and A2A

- **LangGraph SDK:** the server answers LangGraph-compatible routes at its root. Point the stock LangGraph SDK at the server's base URL (without `/studio/v1`); the SDK sends the token as `x-api-key`. The server's `/openapi.json` lists those routes and needs no token. See [Stream an Omega agent with the LangGraph SDK](https://docs.futureagi.com/docs/omega/deploy/frameworks/langgraph).
- **LangGraph and CrewAI projects:** Omega's docs describe adapters that run [LangGraph](https://docs.futureagi.com/docs/omega/deploy/frameworks/langgraph) and [CrewAI](https://docs.futureagi.com/docs/omega/deploy/frameworks/crewai) projects (the CrewAI adapter targets CrewAI 1.15.41). The template deploys Omega's stock sample project; it has not been tested with your own LangGraph or CrewAI project, so check the adapter docs for what your project needs.
- **A2A:** see [Use a deployment through A2A](https://docs.futureagi.com/docs/omega/deploy/a2a-endpoint).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Omega Server | `ghcr.io/future-agi/omega-server:1.8.1` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Omega Studio | `ghcr.io/future-agi/omega-studio:1.8.1` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `OMEGA_SERVE_TOKEN` | Omega Server | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `OMEGA_SERVE_TOKEN` | Omega Studio | (secret) |

## Configuration

- **Start command:** `sh -c 'exec node -- /app/packages/cli/dist/index.js serve --project /app/project --host 0.0.0.0 --port 4100 --store /data/server.sqlite --public-origin "https://$RAILWAY_PUBLIC_DOMAIN" --no-studio'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'exec node -- /app/packages/cli/dist/index.js serve --project /app/project --host 0.0.0.0 --port 4110 --store /data/studio.sqlite --public-origin "https://$RAILWAY_PUBLIC_DOMAIN" --studio'`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/omega-studio-agent-server-postgres)
