# Deploy GoModel AI Gateway on Railway

Fast open-source AI gateway: one OpenAI-compatible API for 20+ providers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gomodel-ai-gateway)

## About

[GoModel](https://github.com/ENTERPILOT/GoModel) is a fast, open-source AI gateway written in Go: one OpenAI- and Anthropic-compatible endpoint in front of OpenAI, Anthropic, Gemini, OpenRouter, Groq, xAI, DeepSeek, Ollama and 20+ other providers, with an admin dashboard for usage, costs, request logs, budgets, rate limits, managed API keys and an MCP gateway. It is a lightweight alternative to LiteLLM. This template deploys the official `enterpilot/gomodel:0.2.9` image as one service with a SQLite database on a persistent volume, and generates the master key that protects it. No inputs are needed.

GoModel is a single static binary. On Railway it runs as one service behind a public HTTPS domain:

- **Auth from the first second.** The template generates `GOMODEL_MASTER_KEY` (48 characters). Model routes (`/v1/*`), provider passthrough routes, the admin API and `/mcp` answer 401 without it or a managed key. Only `/health`, `/health/ready`, `/version` and the dashboard's static sign-in shell are public. Do not delete the variable: with no master key, GoModel runs without authentication.
- **Providers are added in the dashboard**, so the deploy asks for nothing. Open `https://YOUR-DOMAIN/admin/dashboard`, sign in with the master key, and add provider credentials there. They are stored encrypted at rest with a generated `GOMODEL_ENCRYPTION_KEY`. You can also set provider variables such as `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` on the service instead.
- **Persistent state.** The SQLite database (request logs, usage, managed keys, budgets, dashboard-managed providers) and captured media live on a 1 GB volume at `/app/data`, so they survive redeploys.

**First login:** in Railway, open the `gomodel` service → Variables → copy `GOMODEL_MASTER_KEY`. Use it as the bearer token for API calls, and paste it into the dashboard's sign-in. Then create managed API keys for your apps rather than handing out the master key.

```bash
curl https://YOUR-DOMAIN/v1/chat/completions \
  -H "Authorization: Bearer YOUR-MASTER-OR-MANAGED-KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Hello"}]}'
```

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gomodel | [RockinPaul/gomodel_railway_template](https://github.com/RockinPaul/gomodel_railway_template) | Web service |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/gomodel-ai-gateway)
