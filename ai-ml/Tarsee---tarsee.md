# Deploy Tarsee on Railway

24/7 AI agent on Claude, ChatGPT or any API key. Web, chat apps, voice.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tarsee)

## About

Tarsee is your own AI agent, running 24/7, that you talk to from anywhere: web, Telegram, Discord, WhatsApp, Slack, email or voice. It remembers everything, runs tools and schedules tasks. Run it on your Claude or ChatGPT plan, on your own API key (Anthropic, OpenAI, OpenRouter or DeepSeek), or free on a model you run yourself. It's a lightweight Node.js server with no build step.

Tarsee deploys as a single Docker container on Railway with a persistent volume at `/data`. The only variable you need to change is your 4-digit PIN (`SETUP_PASSWORD`); the encryption key and Node env are pre-configured. Open the URL, log in with your PIN, and the setup wizard asks you to choose your AI: sign in once with your Claude or ChatGPT plan, or paste an API key, click Test, then Use this AI. Prefer variables? Set `TARSEE_AI_PROVIDER` plus that AI's key in Railway and the wizard is skipped. Sign-ins are kept on the volume and keys are stored encrypted, so both survive restarts and redeploys. Tarsee needs about 500 MB of RAM. Voice works right away: on first boot it downloads its local voice (Phonon, about 72 MB) to the volume, and Edge TTS speaks in the meantime. To get new features, connect your service to `projectservan8n/Tarsee` under Settings > Source: every push to main then deploys, and your data on `/data` is kept.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Tarsee | [projectservan8n/Tarsee](https://github.com/projectservan8n/Tarsee) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `NODE_ENV` | production | Runtime mode. Leave as production. |
| `ENCRYPTION_KEY` | - | AES-256 key that encrypts your stored API keys. Auto-generated, don't change it after the first deploy or saved keys stop working. |
| `SETUP_PASSWORD` | (secret) | 4-digit PIN you use to log in to the Tarsee web UI. Required: the server won't start without it. |
| `TARSEE_STATE_DIR` | /data/tarsee | Where Tarsee keeps its data on the /data volume. Leave as /data/tarsee. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, CSS, HTML, Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/tarsee)
