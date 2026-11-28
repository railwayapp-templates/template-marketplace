# Deploy GBrain on Railway

Give Claude Code, Codex and ChatGPT one shared memory over MCP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gbrain-agent-memory)

## About

![GBrain logo](https://github.com/garrytan.png)

GBrain is an open source **memory and knowledge base for AI agents**, created by Garry Tan. It stores your notes and your company's docs as pages for people, companies, projects and ideas, links them into a knowledge graph, and gives agents hybrid keyword and semantic search over all of it through MCP. Claude Code, Codex, ChatGPT, Claude Desktop, Cursor and other MCP clients check the brain before they answer, and anything you ask one agent to remember is available to the others in the next session. GBrain is MIT licensed with about 33,400 GitHub stars and ships new releases many times a week; this template builds GBrain 0.60.311.0 on Postgres with pgvector, with its HTTP MCP server, OAuth 2.1, an admin dashboard and a background jobs worker. Hosted memory services usually charge per request or per seat. GBrain on Railway costs about $5–15/month, plus any embedding or model usage you choose to add.

---

Coding agents forget everything between sessions, and each tool keeps its own small memory. GBrain gives them one shared, searchable memory that you own. Running it on a server instead of your laptop means every machine and every hosted assistant can reach the same brain.

**One brain for every agent.** Claude Code, Codex, ChatGPT, Claude Desktop and other MCP clients read and write the same pages.

**Pages and a knowledge graph.** Notes about people, companies, meetings and decisions are linked, so agents can follow relationships instead of guessing.

**Hybrid search.** Keyword search works with no API keys. Add an embedding key and GBrain adds semantic search and reranking.

**Remote MCP with OAuth.** The HTTP MCP server supports OAuth 2.1, so hosted clients such as ChatGPT and Claude Desktop can connect securely.

**Admin dashboard.** Manage clients, tokens and settings from a web dashboard, signed in with an owner token.

**Background jobs.** A worker handles embedding, syncing and extraction jobs. Autopilot mode adds a maintenance cycle that tidies and enriches the brain.

**Markdown you own.** The brain's content is kept as Markdown files in a git repository on the volume, alongside the database index.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg17` | Database |
| GBrain | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /gbrain) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | gbrain | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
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

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** gbrain, agent-memory, mcp, claude-code, codex, knowledge-graph · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/gbrain-agent-memory)
