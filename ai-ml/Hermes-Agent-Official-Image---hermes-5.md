# Deploy Hermes Agent · Official Image on Railway

Nous Hermes self-hosted AI agent · OpenAI API, Discord Slack, memory

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-5)

## About

**A self-hosted Hermes Agent behind an OpenAI-compatible API — from 1 field.** This listing runs Hermes Agent **v1.0.8**, the current release in the official Nous image, while older wrappers still pin earlier builds. You deploy the official image `nousresearch/hermes-agent:v1.0.8`, digest pinned, choose one dashboard password, and wire up provider keys, models, Discord, Slack or Telegram afterwards in the Hermes dashboard — exactly where a developer expects to manage them.

> **Two listings, same agent, different focus.** This is the developer/API listing: gateway first, Discord and Slack for your team. Want a personal agent on Telegram instead? See the personal/Telegram listing: [Hermes](https://railway.com/deploy/hermes-4) — same official image, angled at memory and everyday chat.

This is a community template. It is not made by Nous Research and is not affiliated with Nous Research; it simply runs Nous's official image for you.

Railway runs the Hermes container as a service with a persistent volume at `/opt/data` and a healthcheck at `/api/health`. You manage the agent from its dashboard — keys in **KEYS**, model choice in **MODELS** — while Railway handles keeping the service online and reachable at its public URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes | `nousresearch/hermes-agent:v1.0.8@sha256:9e2becbb852d515be0261ae813bffbfc5bd0389446e90e7518f93b4d58be90a0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port for the Hermes web dashboard. |
| `EXA_API_KEY` | (secret) | Optional. Exa API key for web search. Add any one search key. |
| `GROQ_API_KEY` | (secret) | Optional. Groq API key. Add any ONE provider key to start chatting. |
| `API_SERVER_KEY` | - | Generated API key required to call the gateway API. Keep it secret. |
| `GOOGLE_API_KEY` | (secret) | Optional. Google (Gemini) API key. Add any ONE provider key to start chatting. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key. Add any ONE provider key to start chatting. |
| `TAVILY_API_KEY` | (secret) | Optional. Tavily API key for web search. Add any one search key. |
| `API_SERVER_HOST` | 0.0.0.0 | Bind address for the gateway API. |
| `API_SERVER_PORT` | 8642 | Port for the gateway API. |
| `SLACK_APP_TOKEN` | (secret) | Optional. Slack app-level token (xapp-...) for Socket Mode. Required with SLACK_BOT_TOKEN. |
| `SLACK_BOT_TOKEN` | (secret) | Optional. Slack bot token (xoxb-...). Leave empty if not using Slack. |
| `HERMES_DASHBOARD` | 1 | Enable the Hermes web dashboard. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key. Add any ONE provider key to start chatting. |
| `DISCORD_BOT_TOKEN` | (secret) | Optional. Discord bot token. Leave empty if not using Discord. |
| `FIRECRAWL_API_KEY` | (secret) | Optional. Firecrawl API key for web search. Add any one search key. |
| `API_SERVER_ENABLED` | true | Enable the OpenAI compatible gateway API. |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter API key. Add any ONE provider key to start chatting. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Optional. BotFather token. Leave empty if not using Telegram. |
| `SLACK_ALLOWED_USERS` | - | Optional. Comma-separated Slack user IDs allowed to chat. Required if Slack tokens are set. |
| `DISCORD_ALLOWED_USERS` | - | Optional. Comma-separated Discord user IDs allowed to chat. Required if DISCORD_BOT_TOKEN is set. |
| `HERMES_DASHBOARD_HOST` | 0.0.0.0 | Bind address for the Hermes web dashboard. |
| `HERMES_DASHBOARD_PORT` | 8080 | Port for the Hermes web dashboard. Public networking forwards to this port. |
| `TELEGRAM_ALLOWED_USERS` | - | Optional. Comma-separated Telegram user IDs allowed to chat. Required if TELEGRAM_BOT_TOKEN is set. |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | (secret) | Generated secret used to sign dashboard basic auth sessions. |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | (secret) | Generated password for dashboard basic auth. Find it in your service variables after deploying. |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | (secret) | Username for dashboard basic auth. |

## Configuration

- **Start command:** `/opt/hermes/docker/entrypoint-dispatch.sh gateway run`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-5)
