# Deploy Hindsight (w/ access key) on Railway

Agent memory over MCP and REST behind your access key, kept in Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hindsight-w-access-key)

## About

Hindsight gives AI agents long-term memory they store and recall over REST or MCP. This template locks the API, MCP and web UI behind one access key you choose, and keeps memories in a private Postgres that survives redeploys.

![Hindsight agent memory behind your access key](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@2587b2dbe107c01fbbef4d72c02ebfe26c120377/hindsight/banner.png)

Choose your access key on the deploy form, with your LLM provider and its key. Sign in to Hindsight UI with the access key, or connect an agent below. Needs the Hobby plan: Hindsight API idles at about 1.7 GB.

### Connect Claude Code

1. In your Railway project, click **Hindsight API** and copy its public URL.
2. In a terminal, run this with your URL and access key. `my-project` is the memory bank; Hindsight creates it on first use.

```
claude mcp add --transport http hindsight https://YOUR-API-URL/mcp/my-project/ --header "Authorization: Bearer YOUR-ACCESS-KEY"
```

3. Run `claude mcp list`: **hindsight** shows as Connected, and Claude Code can now retain, recall and reflect.

### Connect n8n

1. In your workflow's **AI Agent** node, click **+** under **Tool** and add **MCP Client Tool**.
2. Set **Endpoint** to `https://YOUR-API-URL/mcp/my-bank/` and **Authentication** to **Bearer Auth**, then create a credential with your access key as the **Bearer Token**. If n8n runs in this Railway project, the endpoint can be `http://hindsight-api.railway.internal:8888/mcp/my-bank/` instead.
3. Set **Tools to Include** to **Selected** and pick `retain`, `recall` and `reflect`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hindsight UI | `ghcr.io/vectorize-io/hindsight-control-plane:1.3.0` | Web service |
| Hindsight API | `ghcr.io/vectorize-io/hindsight-api:1.3.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Hindsight UI | 9999 | Port of the web UI. |
| `HINDSIGHT_CP_ACCESS_KEY` | Hindsight UI | - | Sign-in key of the web UI: the access key from the deploy form. |
| `HINDSIGHT_CP_DATAPLANE_API_KEY` | Hindsight UI | (secret) | The UI calls the API with the same access key. |
| `HINDSIGHT_CP_DATAPLANE_API_URL` | Hindsight UI | - | The API over the private network. |
| `PORT` | Hindsight API | 8888 | Port of the Hindsight API (REST at /v1, MCP at /mcp/BANK_ID/). |
| `HF_HUB_OFFLINE` | Hindsight API | 1 | The embedding and reranking models ship inside the image; start without calling Hugging Face. |
| `HINDSIGHT_API_LLM_MODEL` | Hindsight API | - | Optional. Model name; leave empty for the provider's recommended default (openai: gpt-4o-mini). |
| `HINDSIGHT_API_WORKER_ID` | Hindsight API | hindsight-api | Stable worker name, so queued memory tasks resume after a redeploy. |
| `HINDSIGHT_API_LLM_API_KEY` | Hindsight API | (secret) | API key for that provider. For a provider without a key (a local Ollama), type any text. |
| `HINDSIGHT_API_DATABASE_URL` | Hindsight API | - | Private Postgres (pgvector) holding every memory. |
| `HINDSIGHT_API_LLM_BASE_URL` | Hindsight API | - | Optional. Custom endpoint for OpenAI-compatible APIs or a self-hosted model; leave empty for the provider default. |
| `HINDSIGHT_API_LLM_PROVIDER` | Hindsight API | openai | LLM provider that extracts facts from what you store and answers reflect: openai, anthropic, gemini, groq, openrouter, deepseek, ollama and more (see Hindsight docs, Configuration). |
| `HINDSIGHT_API_TENANT_API_KEY` | Hindsight API | (secret) | Your access key: choose a long random string (20+ characters). You sign in to Hindsight UI with it, and API and MCP clients send it as a Bearer token. Keep it secret. |
| `HINDSIGHT_API_TENANT_EXTENSION` | Hindsight API | hindsight_api.extensions.builtin.tenant:ApiKeyTenantExtension | Turns on Hindsight's built-in API key check for the REST API and MCP. |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hindsight-w-access-key)
