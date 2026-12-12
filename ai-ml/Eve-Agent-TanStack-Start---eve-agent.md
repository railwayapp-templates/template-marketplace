# Deploy Eve Agent + TanStack Start on Railway

Vercel Eve AI agent: chat page at /chat, any model, a volume and auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/eve-agent)

## About

Eve is Vercel's open-source framework for durable backend AI agents. This template runs an Eve agent on Railway with
a built-in chat page: sessions survive redeploys on a volume, the admin password is generated when you deploy, and
the agent's shell and file tools work without Docker. You bring one model key: Claude, GPT, Gemini, Grok, DeepSeek,
Kimi, GLM, any OpenAI-compatible API, or Vercel AI Gateway.

An Eve agent is a Node service (`eve build`, then `eve start`) that keeps its sessions and workflow state in
`.eve/.workflow-data`. On Railway that folder is a volume, so a redeploy keeps every conversation. One service serves
the chat page at `/chat` and the Eve HTTP API at `/eve/v1/*`, both behind the admin password. A health check on
`/eve/v1/health` keeps traffic on the running version until the new one is ready.

![The chat page at /chat](https://raw.githubusercontent.com/TriptoAfsin/eve-agent/main/docs/screenshots/chat-dark.png)

![Sign-in: the password is in Variables as ADMIN_PASSWORD](https://raw.githubusercontent.com/TriptoAfsin/eve-agent/main/docs/screenshots/sign-in.png)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agent | [TriptoAfsin/eve-agent](https://github.com/TriptoAfsin/eve-agent) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MODEL` | - | Optional. Model ID for the key in use, e.g. claude-opus-5-5. Empty: the provider's default. |
| `XAI_API_KEY` | (secret) | Optional. xAI (Grok) key, from console.x.ai. Set at least one model key. |
| `ZAI_API_KEY` | (secret) | Optional. Z.ai (GLM) key, from z.ai. Set at least one model key. |
| `ADMIN_PASSWORD` | (secret) | Admin password, generated for you. Copy it from here to sign in at /chat. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI (GPT) key, from platform.openai.com. Set at least one model key. |
| `DEEPSEEK_API_KEY` | (secret) | Optional. DeepSeek key, from platform.deepseek.com. Set at least one model key. |
| `MOONSHOT_API_KEY` | (secret) | Optional. Moonshot AI (Kimi) key, from platform.moonshot.ai. Set at least one model key. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic (Claude) key, from console.anthropic.com. Set at least one model key. |
| `AI_GATEWAY_API_KEY` | (secret) | Optional. Vercel AI Gateway key: one key for every provider. Set at least one model key. |
| `MODEL_CONTEXT_WINDOW` | - | Optional. Context window in tokens, only for a model the agent says it doesn't know. |
| `OPENAI_COMPATIBLE_API_KEY` | (secret) | Optional. Key for any OpenAI-compatible API (OpenRouter, Groq, ...). Needs the URL and MODEL. |
| `OPENAI_COMPATIBLE_BASE_URL` | - | Optional. That API's base URL, e.g. https://openrouter.ai/api/v1. |
| `GOOGLE_GENERATIVE_AI_API_KEY` | (secret) | Optional. Google Gemini key, from aistudio.google.com. Set at least one model key. |

## Configuration

- **Healthcheck:** `/eve/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.eve/.workflow-data`

**Category:** AI/ML · **Languages:** TypeScript, CSS, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/eve-agent)
