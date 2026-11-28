# Deploy OpenClaw with a browser setup wizard on Railway

OpenClaw with a browser setup wizard – Discord, Telegram & Slack ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-8)

## About

OpenClaw is a self-hosted AI agent that you chat with through Discord, Telegram or Slack. It can run commands, manage files and automate tasks using the model provider of your choice (Anthropic, OpenAI, OpenRouter and others). This template deploys it with a browser-based setup wizard, so no terminal is needed.

The template runs a small wrapper service on Railway's public port. The wrapper serves the setup wizard at `/setup` and starts the OpenClaw gateway internally. All configuration, credentials and workspace files are stored on a Railway volume at `/data`, so they survive redeploys.

After deploying:
1. Open `https:///setup`
2. Log in with the `SETUP_PASSWORD` from the service's Variables tab (username can be anything)
3. Pick your model provider, paste your API key and your Discord (or Telegram/Slack) bot token
4. Click **Run Setup**, then DM your bot and approve the pairing code in `/setup`

What's included:
- OpenClaw pinned to a tested release, so it won't break with upstream changes
- Persistent volume at `/data` for config, credentials and workspace
- Auto-generated setup password and gateway token per deployment
- Fixed Discord channel setup (uses the current `dmPolicy` config key)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openclaw-railway-template | [szelpe/openclaw-railway-template](https://github.com/szelpe/openclaw-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the setup wizard and gateway proxy listen on. Leave at 8080. |
| `SETUP_PASSWORD` | (secret) | Password for the /setup wizard. Generated automatically; find it in the Variables tab after deploying. |
| `OPENCLAW_STATE_DIR` | /data/.openclaw | Where OpenClaw stores config and credentials. Must be on the /data volume. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Internal auth token for the OpenClaw gateway. Generated automatically; no need to change. |
| `OPENCLAW_WORKSPACE_DIR` | /data/workspace | Where the agent’s workspace files are stored. Must be on the /data volume. |

## Configuration

- **Healthcheck:** `/setup/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, HTML, CSS, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openclaw-8)
