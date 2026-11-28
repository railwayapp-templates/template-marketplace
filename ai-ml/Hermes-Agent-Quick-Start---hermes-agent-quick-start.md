# Deploy Hermes Agent · Quick Start on Railway

Nous Research AI agent with web chat, memory and Telegram/Discord/Slack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-quick-start)

## About

Hermes Agent is Nous Research's open-source AI agent. It remembers across sessions, writes and reuses its own skills, runs scheduled jobs, and can talk to you in the browser, from Telegram, Discord or Slack, or through an OpenAI-compatible API. This template runs the official `nousresearch/hermes-agent` image with its web dashboard behind a generated password, and keeps all agent state on a persistent volume.

- **Official image, tracking upstream.** Runs `nousresearch/hermes-agent:latest` from Docker Hub. It is not a fork, wrapper or source build.
- **Gateway and dashboard together, supervised.** The image's own s6 supervisor runs the messaging gateway and the web dashboard in one service and restarts either if it crashes.
- **Locked down by default.**
  - The dashboard requires a login, with the password generated at deploy. There is no default password and no sign-up.
  - Unauthenticated requests to the dashboard API and the Chat terminal are refused.
- **Durable.**
  - Memory, skills, sessions, cron jobs, config, provider logins and API keys live in `/opt/data` on a Railway volume, so they survive restarts, redeploys and image upgrades.
  - The session-signing secret is a fixed variable, so you stay logged in across redeploys.
- **Private API server.**
  - The OpenAI-compatible API (`/v1/chat/completions`) listens only on Railway's private network.
  - It needs a generated bearer key, so other services in your project can use Hermes as a model without exposing it to the internet.
- **Safe messaging defaults.**
  - Telegram, Discord and Slack are optional.
  - Strangers who message your bot get a pairing code you must approve. The bot does not answer everyone.
- **Healthchecked.** Railway waits for `/api/health` before it routes traffic to a new deploy.

### Getting started

1. **Deploy the template.**
   - If you have an [OpenRouter](https://openrouter.ai/keys) key, paste it into `OPENROUTER_API_KEY`. That is the quickest way to get a working model.
   - Everything else is optional and can be added later.
2. **Copy your password.** When the deploy turns green, open the `hermes` service → **Variables** and copy `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD`.
3. **Sign in.** Open the service's public URL (Settings → Networking) and log in as `admin` with that password.
4. **Connect a model provider** if you did not set one at deploy. Pick one:
   - **API key:** open **API Keys** in the dashboard and paste an OpenRouter, OpenAI, Anthropic or other provider key.
   - **Nous Portal subscription:** install the [Railway CLI](https://docs.railway.com/cli) and run `railway ssh --service hermes`, then `hermes portal`. Open the link it prints, enter the code, and pick a model.
   - **Custom OpenAI-compatible endpoint:** set `OPENAI_BASE_URL` and `OPENAI_API_KEY` on the service.

   The default model is `anthropic/claude-opus-4.6`, which suits OpenRouter. For other providers, choose a model on the **Models** page or with `/model` in the Chat tab.
5. **Talk to your agent.**
   - Open the **Chat** tab and type a message. It is the full Hermes terminal UI in your browser.
   - If no provider is set yet, Chat shows a *Setup Required* panel offering `/setup`.
6. **Optional: message it from Telegram.**
   - Create a bot with [@BotFather](https://t.me/BotFather) and set `TELEGRAM_BOT_TOKEN` on the service. Railway redeploys automatically.
   - DM your bot. It replies with a pairing code. Approve the code on the dashboard's **Pairing** page, and from then on the bot answers you.
   - To skip pairing, put your numeric Telegram user ID in `TELEGRAM_ALLOWED_USERS`.
   - Discord and Slack work the same way with their own token variables. You can also configure any channel from the dashboard's **Channels** page.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes | `nousresearch/hermes-agent:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9119 | Port the web dashboard listens on. The public domain and the healthcheck use it. |
| `API_SERVER_KEY` | - | Bearer token required by the API server. Generated at deploy. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key, or the key for a custom OpenAI-compatible endpoint when OPENAI_BASE_URL is set. |
| `API_SERVER_HOST` | :: | Binds the API server on IPv6 so other services reach it at hermes.railway.internal:8642. |
| `OPENAI_BASE_URL` | - | Optional. Base URL of an OpenAI-compatible endpoint (vLLM, SGLang, LiteLLM, etc.). Leave empty for OpenAI itself. |
| `SLACK_APP_TOKEN` | (secret) | Optional. Slack app-level token (xapp-...), required for Socket Mode. |
| `SLACK_BOT_TOKEN` | (secret) | Optional. Slack bot token (xoxb-...). |
| `HERMES_DASHBOARD` | 1 | Runs the web dashboard (with the Chat tab) next to the gateway, both supervised by s6. |
| `DISCORD_BOT_TOKEN` | (secret) | Optional. Discord bot token. |
| `API_SERVER_ENABLED` | true | Enables the OpenAI-compatible API server on port 8642 (private network only). |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter API key (https://openrouter.ai/keys). Easiest way to get a working model. You can also add a key or log in to Nous Portal after deploy. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Optional. Telegram bot token from @BotFather. |
| `SLACK_ALLOWED_USERS` | - | Optional. Comma-separated Slack user IDs allowed to talk to the bot. |
| `DISCORD_ALLOWED_USERS` | - | Optional. Comma-separated Discord user IDs allowed to talk to the bot. |
| `TELEGRAM_ALLOWED_USERS` | - | Optional. Comma-separated Telegram user IDs allowed to talk to the bot. Others must be approved by pairing code. |
| `HERMES_DASHBOARD_PUBLIC_URL` | - | Public URL of the dashboard, used as the trusted host and OAuth callback base. |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | (secret) | Signs dashboard session cookies. Kept stable so logins survive restarts and redeploys. |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | (secret) | Dashboard login password, generated at deploy. Copy it from this service's Variables tab. |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | (secret) | Dashboard login username. |

## Configuration

- **Start command:** `/opt/hermes/docker/entrypoint-dispatch.sh gateway run`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-agent-quick-start)
