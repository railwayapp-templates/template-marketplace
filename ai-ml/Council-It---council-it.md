# Deploy Council It on Railway

Sovereign multi-agent AI deliberation hub with Blind Round 1 & MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/council-it)

## About

Council It is an open-source, sovereign multi-agent AI deliberation platform that brings Anthropic Claude, OpenAI GPT, Google Gemini, and local Ollama models into a single structured War Room with deterministic governance and zero vendor lock-in.

Hosting Council It deploys a two-service stack on Railway: **Postgres** for durable council state, migrations, and Decision Memory, and **`councilit-hub`** (Node 22 + `poppler-utils` + `ffmpeg` + built War Room PWA + Streamable HTTP MCP server).

Every council runs a deterministic **Protocol Keeper** (pure code, never an LLM) enforcing:
- **Blind Round 1 Sealing:** Models submit independent initial stances without seeing peer answers, preventing anchoring bias.
- **Chair Synthesis & Round 2 Critique:** Structured cross-examination with Quorate anti-whitewashing checks so minority objections cannot be quietly erased.
- **Zero Silent Paid Spillover:** Hard per-council budget ceilings with CAS-persisted spend reservations and explicit paid-seat opt-in.
- **First-Run Owner Bootstrap Wizard:** After deployment, copy `COUNCIL_MASTER_SECRET` from Railway Variables, open your generated URL, and claim ownership in one click — no CLI setup required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| councilit-hub | [jeffhuber/councilit](https://github.com/jeffhuber/councilit) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `PORT` | councilit-hub | 8787 |
| `NODE_ENV` | councilit-hub | production |
| `RESEND_API_KEY` | councilit-hub | (secret) |
| `AI_GATEWAY_API_KEY` | councilit-hub | (secret) |
| `OPENROUTER_API_KEY` | councilit-hub | (secret) |
| `COUNCIL_MASTER_SECRET` | councilit-hub | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, Python, CSS, PLpgSQL, JavaScript, Shell, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/council-it)
