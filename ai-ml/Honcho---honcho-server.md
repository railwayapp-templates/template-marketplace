# Deploy Honcho on Railway

Honcho memory server for AI agents: peers, sessions and reasoning recall

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/honcho-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/honcho-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=honcho)

[Honcho](https://github.com/plastic-labs/honcho) is Plastic Labs' memory server for AI agents. Your app sends it the messages of each conversation; Honcho's background worker reasons over them and builds a lasting picture of every user and agent (facts, preferences, conclusions, summaries), and your agent asks it questions in plain language ("what does this user care about?") or pulls ready-made context for its next prompt. It is the memory layer behind the Hermes Agent Honcho plugin and works with any agent through the Python and TypeScript SDKs, the REST API or MCP. It is licensed AGPL-3.0. This template runs Honcho 3.6.2 on Railway: the API, the deriver worker and Postgres with pgvector, with API keys required from the first boot.

This is a community template, not made or supported by Plastic Labs.

Before deploying, paste an LLM key into `LLM_OPENAI_API_KEY`. An OpenAI key works as is. For OpenRouter, paste an OpenRouter key there and set `LLM_OPENAI_BASE_URL=https://openrouter.ai/api/v1`; the models then default to `openai/gpt-5.4-mini` and `openai/text-embedding-3-small` on OpenRouter. `LLM_MODEL` sets one model for every memory feature (it must support tool calling).

Deploy and wait for the green check (the first boot creates the database tables). Then open the **Honcho** service's deploy logs: they print the **admin key**. Use it with your Railway domain:

```
HONCHO_BASE_URL=https://‹your-honcho-domain›
HONCHO_API_KEY=‹admin key from the deploy logs›
```

```python
from honcho import Honcho
honcho = Honcho(base_url="https://‹your-honcho-domain›", api_key="‹admin key›", workspace_id="my-app")
```

The admin key reaches every workspace. For an app or a teammate, mint a narrower key with `POST /v3/keys?workspace_id=my-app` (or `&peer_id=...`, `&expires_at=...`) using the admin key. Interactive API docs are at `/docs`.

**Why keys are required:** upstream Honcho starts with authentication off, so anyone who found the address could read every stored memory. This template turns it on with a generated `AUTH_JWT_SECRET`; requests without a valid key get 401. Changing the secret invalidates every key, the admin key included (a new one is printed on the next boot).

**LLM costs:** Honcho calls your provider in the background for every batch of messages (the deriver), for summaries, for periodic "dreams" that consolidate memory, and for each chat query. The defaults use small, cheap models; watch your provider's usage page in the first days.

**Your data:** everything is in the Postgres service on its volume. Redeploys keep it, and new Honcho versions migrate it on start.

**Other providers:** Honcho also speaks Anthropic and Gemini natively. Set `LLM_ANTHROPIC_API_KEY` or `LLM_GEMINI_API_KEY` plus the per-feature `*_MODEL_CONFIG__TRANSPORT` and `*_MODEL_CONFIG__MODEL` variables from upstream's `.env.template` on both the Honcho and Deriver services. Embeddings need OpenAI, Gemini or an OpenAI-compatible endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:0.8.7-pg17` | Database |
| Honcho | [two-workspaces/honcho](https://github.com/two-workspaces/honcho) | Web service |
| Deriver | [two-workspaces/honcho](https://github.com/two-workspaces/honcho) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | honcho | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `PORT` | Honcho | 8000 | Port the API listens on; the Railway domain points here. |
| `LLM_MODEL` | Honcho | - | Optional: one model name for every memory feature (deriver, summaries, dreams, chat); it must support tool calling. Empty keeps Honcho's defaults. |
| `HONCHO_ROLE` | Honcho | api | Runs the API in this service. Leave it. |
| `AUTH_USE_AUTH` | Honcho | true | Requires a key on every API call. The admin key is printed in this service's deploy logs. Leave it on. |
| `AUTH_JWT_SECRET` | Honcho | (secret) | Signs API keys, including the admin key. Generated; changing it invalidates every key. |
| `DB_CONNECTION_URI` | Honcho | - | Postgres with pgvector over the private network; leave as is. |
| `LLM_OPENAI_API_KEY` | Honcho | (secret) | Required: an OpenAI key (Honcho's default models are gpt-5.4-mini and text-embedding-3-small). An OpenRouter key works too with LLM_OPENAI_BASE_URL set below. |
| `LLM_OPENAI_BASE_URL` | Honcho | - | Optional: an OpenAI-compatible endpoint. For OpenRouter use https://openrouter.ai/api/v1 (models then default to openai/gpt-5.4-mini). Leave empty for OpenAI. |
| `LLM_MODEL` | Deriver | - | Taken from the Honcho service. |
| `HONCHO_ROLE` | Deriver | deriver | Runs Honcho's background worker, which turns messages into memory. Leave it. |
| `DB_CONNECTION_URI` | Deriver | - | Same database as the API. |
| `LLM_OPENAI_API_KEY` | Deriver | (secret) | Taken from the Honcho service; set the key there. |
| `LLM_OPENAI_BASE_URL` | Deriver | - | Taken from the Honcho service. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/honcho-server)
