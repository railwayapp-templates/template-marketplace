# Deploy GBrain on Railway

GBrain: Garry Tan's agent memory on Postgres, over MCP for Claude and Codex

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gbrain)

## About

[GBrain](https://github.com/garrytan/gbrain) is the agent memory Garry Tan built for his own OpenClaw and Hermes agents: pages for people, companies and ideas, a knowledge graph between them, and hybrid keyword plus semantic search, served to your AI clients over MCP. This template runs GBrain 0.60.311.0 on Railway with Postgres and pgvector, the HTTP MCP server (OAuth 2.1 and an admin dashboard) and the jobs worker, so Claude Code, Codex, ChatGPT and Claude Desktop share one brain from any machine.

GBrain defaults to PGLite, a Postgres that runs inside the process. Upstream recommends real Postgres with pgvector for a brain that several clients or machines use, so that's what this template sets up: `gbrain init` runs on the first start against the Postgres service, and the brain's markdown lives in a git repo on the volume at `/data/brain`.

The server runs `gbrain serve --http`. Nothing on it is open without a credential: `/mcp` needs a bearer token or an OAuth client, and the admin dashboard at `/admin` takes the owner credential, `GBRAIN_ADMIN_BOOTSTRAP_TOKEN`, generated per deploy. Upstream hides that credential from logs on headless starts, so read it from the variable. In the dashboard you mint an API key per client (API keys, then + API Key) and connect:

```
claude mcp add gbrain -t http https:///mcp -H "Authorization: Bearer "
```

Codex takes `codex mcp add gbrain --url https:///mcp --bearer-token-env-var GBRAIN_REMOTE_TOKEN`. ChatGPT and Claude Desktop use OAuth; register the client on the dashboard's Agents page.

Semantic search needs an embedding key. Set `OPENROUTER_API_KEY` (or `OPENAI_API_KEY`, or `VOYAGE_API_KEY` for GBrain's default Voyage embeddings) before the first start, and GBrain picks the provider from it; with no key, search is keyword-only. The jobs worker (`gbrain jobs supervisor`) runs in the same container and handles embedding, sync and agent jobs. `GBRAIN_AUTOPILOT=true` runs autopilot instead, the maintenance loop that also extracts facts and enriches pages overnight. It's off by default because it spends model tokens on every cycle.

Before publishing I tested it on Railway. `/health` answered, `/mcp` returned 401 without a token, and the admin login refused a wrong credential. I signed in to the dashboard with the generated owner credential, minted an API key and connected over MCP. I wrote two pages with `put_page`, one about a rooftop saffron garden and one about a billing calendar, then asked "What flower ends up in the employees lunch?", which shares no word with either page. The garden page came back first, and "When are the tax filings due?" put the billing page first. GBrain picked OpenRouter's `text-embedding-3-small` from the key without being told. After restarting GBrain and Postgres, the owner credential still worked and both pages came back for both questions, in the same order.

Idle, GBrain (server and worker together) used about 0.25 GB of RAM and Postgres under 0.1 GB. Embeddings are cheap next to chat: `text-embedding-3-small` through OpenRouter is listed at $0.02 per million tokens.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GBrain | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /gbrain) | Web service |
| Postgres | `pgvector/pgvector:pg17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | GBrain | 8080 | Port Railway routes to |
| `GBRAIN_MODEL` | GBrain | - | Optional: chat model as provider:model, e.g. openrouter:openai/gpt-5-mini. Empty uses GBrain's default for your key |
| `GBRAIN_MCP_URL` | GBrain | - | MCP endpoint for your AI clients |
| `OPENAI_API_KEY` | GBrain | (secret) | Optional: OpenAI key instead (embeddings and chat) |
| `VOYAGE_API_KEY` | GBrain | (secret) | Optional: Voyage key (GBrain's default embeddings and reranker) |
| `GBRAIN_ADMIN_URL` | GBrain | - | Admin dashboard: sign in with GBRAIN_ADMIN_BOOTSTRAP_TOKEN |
| `GBRAIN_AUTOPILOT` | GBrain | false | true runs autopilot (sync, extraction, embedding, the dream cycle) instead of the plain worker. It spends model tokens |
| `ANTHROPIC_API_KEY` | GBrain | (secret) | Optional: Anthropic key for chat features (fact extraction, think, query expansion) |
| `GBRAIN_PUBLIC_URL` | GBrain | - | Public URL used as the OAuth issuer; set your custom domain here if you add one |
| `OPENROUTER_API_KEY` | GBrain | (secret) | Optional: OpenRouter key for embeddings (semantic search) and chat features. Without any key, search is keyword-only |
| `GBRAIN_DATABASE_URL` | GBrain | - | Postgres + pgvector over the private network |
| `GBRAIN_HTTP_CORS_ORIGIN` | GBrain | https://claude.ai,https://chatgpt.com | Browser origins allowed for the OAuth handshake (Claude Desktop, ChatGPT) |
| `GBRAIN_HTTP_TRUST_PROXY` | GBrain | 1 | Trust Railway's proxy for client IPs (rate limits) and HTTPS |
| `GBRAIN_ADMIN_BOOTSTRAP_TOKEN` | GBrain | (secret) | Owner credential for the admin dashboard (generated). Keep it private |
| `POSTGRES_DB` | Postgres | gbrain | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Tags:** gbrain, agent-memory, mcp, claude-code, codex, knowledge-graph · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/gbrain)
