# Deploy OpenClaw · Quick Start on Railway

Personal AI assistant gateway with web UI, Telegram and Discord

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-quick-start)

## About

OpenClaw (formerly Clawdbot and Moltbot) is an open-source personal AI assistant. It runs as a gateway that you chat with from its web Control UI, Telegram, Discord and other channels. This template runs the official OpenClaw image behind a generated token, keeps all state on a volume, and is set up on first boot, so you can go from deploy to chatting in a few minutes.

- **Official image, tracking upstream.** One service from `ghcr.io/openclaw/openclaw:latest`. Nothing is built from source and there is no wrapper app in front of the gateway.
- **Token-protected gateway.** `OPENCLAW_GATEWAY_TOKEN` is generated at deploy. Authenticated HTTP routes return `401` when the token is missing or wrong, and WebSocket connections fail with `token mismatch`. Each new browser also needs a one-time device approval before it can use the gateway.
- **Browser origin locked to your domain.** The Control UI only accepts connections from the service's own HTTPS origin. Railway's proxy range is trusted, so WebSocket connections through Railway's edge work.
- **Everything durable on a volume.** Config, sessions, paired devices, agent databases and the agent workspace live under `/data`. Redeploys keep them, and the same token keeps working.
- **Set up on first boot.** The start command runs OpenClaw's headless onboarding: workspace files, token auth, and a default model if you supplied a key. Provider keys stay in Railway variables and are never written to the volume.
- **Upgrade migrations still run.** The start command keeps the image's own entrypoint, which runs `openclaw doctor --fix` before every gateway start.
- **Optional channels.** Add a Telegram or Discord bot token and that channel turns on at startup.
- **Healthcheck.** Railway waits for `/startupz`. A broken channel token does not block a deploy, so you can still reach the UI to fix it.

### Getting started

1. **Deploy.** All inputs are optional. If you have one, paste an LLM key (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OPENROUTER_API_KEY` or `GEMINI_API_KEY`). You can also add `TELEGRAM_BOT_TOKEN` or `DISCORD_BOT_TOKEN`. The first boot takes about a minute.
2. **Copy the token.** In the `openclaw` service, open **Variables** and copy `OPENCLAW_GATEWAY_TOKEN`.
3. **Open the Control UI.** Open the service's public URL, paste the token into **Gateway secret** and connect. The page shows **pairing required** along with a command such as `openclaw devices approve 1b2c...`.
4. **Approve this browser from the container.** Install the [Railway CLI](https://docs.railway.com/cli), run `railway link` and pick this project, then run the command the page showed:
   ```bash
   railway ssh --service openclaw -- openclaw devices approve REQUEST_ID
   ```
   The page connects by itself within a few seconds. To see pending requests, run `railway ssh --service openclaw -- openclaw devices list`. You approve each browser profile once.
5. **Add a model key if you skipped it.** You can add a key under **Models** in the Control UI. Or set one of the key variables in Railway and deploy: if no default model has been chosen yet, the start command sets that provider's default model on the next boot.
6. **Chat.** Open **Chat** in the Control UI and send a message.
7. **Telegram or Discord (optional).** DM your bot. It replies with a pairing code. Approve the code with:
   ```bash
   railway ssh --service openclaw -- openclaw pairing approve telegram CODE
   ```
   Use `discord` in place of `telegram` for Discord. To add other channels, run `openclaw channels add` in an interactive `railway ssh --service openclaw` session.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openclaw | `ghcr.io/openclaw/openclaw:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Same port, so Railway routes the public domain to the gateway. |
| `GEMINI_API_KEY` | (secret) | Optional. Google Gemini API key. Used if no other provider key is set. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key. Used for the default model if no Anthropic key is set. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key. If set, the default model is Anthropic's. The key stays in this variable and is not written to disk. |
| `DISCORD_BOT_TOKEN` | (secret) | Optional. Discord bot token. Turn on Message Content Intent for the bot. If set, the Discord channel turns on at startup. |
| `OPENCLAW_STATE_DIR` | /data/.openclaw | Config, credentials, sessions, paired devices and agent databases. Lives on the volume. |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter API key (default model openrouter/auto). Used if no Anthropic or OpenAI key is set. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Optional. Telegram bot token from @BotFather. If set, the Telegram channel turns on at startup and DMs need a one-time pairing approval. |
| `OPENCLAW_NO_RESPAWN` | 1 | Keeps gateway restarts inside the running process, the setting upstream recommends for containers. |
| `OPENCLAW_GATEWAY_PORT` | 8080 | Port the gateway listens on for HTTP, WebSocket and the Control UI. The public domain targets it. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Gateway token, generated at deploy. Paste it into Gateway secret on the Control UI login screen. CLI and API clients use it too. |
| `OPENCLAW_PUBLIC_ORIGIN` | - | The HTTPS origin browsers use. The config's gateway.publicOrigin reads it, so the Control UI only accepts this origin. Change it if you add a custom domain. |
| `OPENCLAW_WORKSPACE_DIR` | /data/workspace | The agent's workspace (AGENTS.md, SOUL.md, memory files). Lives on the volume. |

## Configuration

- **Start command:** `sh -c 'set -e; S="${OPENCLAW_STATE_DIR:-/data/.openclaw}"; P="${OPENCLAW_GATEWAY_PORT:-8080}"; mkdir -p "$S" "${OPENCLAW_WORKSPACE_DIR:-/data/workspace}"; N=0; [ -f "$S/openclaw.json" ] || N=1; A=skip; [ -n "$GEMINI_API_KEY" ] && A=gemini-api-key; [ -n "$OPENROUTER_API_KEY" ] && A=openrouter-api-key; [ -n "$OPENAI_API_KEY" ] && A=openai-api-key; [ -n "$ANTHROPIC_API_KEY" ] && A=apiKey; if [ $N = 1 ] || { [ $A != skip ] && ! openclaw config get agents.defaults.model.primary >/dev/null 2>&1; }; then echo "[railway] onboarding: auth-choice=$A"; openclaw onboard --non-interactive --accept-risk --mode local --auth-choice $A --secret-input-mode ref --gateway-auth token --gateway-token-ref-env OPENCLAW_GATEWAY_TOKEN --gateway-bind lan --gateway-port "$P" --skip-channels --skip-search --skip-skills --skip-ui --skip-health --no-install-daemon; fi; if [ $N = 1 ]; then openclaw config set --batch-json "[{\"path\":\"gateway.publicOrigin\",\"value\":\"\${OPENCLAW_PUBLIC_ORIGIN}\"},{\"path\":\"gateway.trustedProxies\",\"value\":[\"100.64.0.0/10\"]}]"; fi; exec tini -s -- node /app/docker-entrypoint.mjs node /app/openclaw.mjs gateway --allow-unconfigured --bind lan --port "$P" --ambient-channels'`
- **Healthcheck:** `/startupz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openclaw-quick-start)
