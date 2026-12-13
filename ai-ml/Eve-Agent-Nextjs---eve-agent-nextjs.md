# Deploy Eve Agent + Next.js on Railway

Eve AI agent with a Next.js chat app: any model, sessions on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/eve-agent-nextjs)

## About

Eve is Vercel's open-source framework for durable backend AI agents. This template runs an Eve agent with a full
Next.js chat app in front of it, in one service: streaming replies with Markdown and code, tool calls shown as
cards, approvals and questions answered in the chat, and a link for every conversation. Sessions survive redeploys
on a volume and the password is generated when you deploy. You bring one model key: Claude, GPT, Gemini, Grok,
DeepSeek, Kimi, GLM, any OpenAI-compatible API, or Vercel AI Gateway.

The app is Eve's own web chat (`eve add channel/web`) on Next.js 16. `next start` serves the pages and, through
`eve/next`, runs the built agent next to them on a private port and forwards `/eve/v1/*` to it, so the browser,
the agent and the API share one domain. The agent keeps its sessions in `.eve/.workflow-data`, which is a volume
here, and a health check on `/eve/v1/health` keeps traffic on the running version until the new one is ready.

![The Next.js chat app](https://raw.githubusercontent.com/TriptoAfsin/eve-agent/main/docs/screenshots/next-chat-dark.png)

![Sign-in: the password is in Variables as ADMIN_PASSWORD](https://raw.githubusercontent.com/TriptoAfsin/eve-agent/main/docs/screenshots/next-sign-in.png)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| eve-next-js | [TriptoAfsin/eve-agent](https://github.com/TriptoAfsin/eve-agent) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MODEL` | - | Optional. Model ID for the key in use, e.g. claude-opus-5-5. Empty: the provider's default. |
| `XAI_API_KEY` | (secret) | Optional. xAI (Grok) key, from console.x.ai. Set at least one model key. |
| `ZAI_API_KEY` | (secret) | Optional. Z.ai (GLM) key, from z.ai. Set at least one model key. |
| `ADMIN_PASSWORD` | (secret) | Password for the chat app, generated for you. Copy it from here to sign in. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI (GPT) key, from platform.openai.com. Set at least one model key. |
| `SESSION_SECRET` | (secret) | Signs the chat app's sign-in cookie. Generated; change it to sign every browser out. |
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

[View on Railway →](https://railway.com/deploy/eve-agent-nextjs)
