# Deploy OpenCodex on Railway

Use Codex CLI and Claude Code with any LLM through one keyed proxy hub

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencodex)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/opencodex?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=opencodex)

[OpenCodex](https://github.com/lidge-jun/opencodex) is a universal provider proxy for OpenAI Codex and Claude Code. It lets Codex CLI, the Codex app and SDK, Claude Code and other OpenAI- or Anthropic-compatible clients use any LLM: Claude, Gemini, Grok, DeepSeek, Kimi, Qwen, GLM, OpenRouter, Ollama and any OpenAI-compatible gateway, translating between the Responses, Chat Completions and Anthropic Messages APIs. This template runs OpenCodex 2.100.4 on Railway as a **hub**: provider keys, model routing and usage live on one always-on service, and every machine you code on reaches it over HTTPS with an API key.

This is a community template, not made or supported by the OpenCodex authors.

Deploying gives you one service with a volume and a public HTTPS domain. Everything on it is locked behind the `OPENCODEX_API_AUTH_TOKEN` variable, generated at deploy time: requests without it get `401`, and OpenCodex itself refuses to start on a public address without a key.

**1. Open the dashboard.** Visit your Railway domain. The dashboard asks to pair this browser and shows an `ocx gui pair --origin …` command. Run it on the hub from your computer with the [Railway CLI](https://docs.railway.com/guides/cli):

```bash
railway ssh -- ocx gui pair --origin https://‹your-domain›
```

Paste the one-time code into the dashboard. Pairing only works over HTTPS, which Railway's domain provides.

**2. Add providers** in the dashboard (Providers → Add) with your API keys, or from the shell: `railway ssh` then `ocx provider add openrouter --api-key ‹key› --live`. Keys stay on the hub's volume and never go to your clients. Enable the models you want under Models.

**3. Point your tools at the hub.** For Codex CLI, add to `~/.codex/config.toml`:

```toml
model_provider = "opencodex"
model = "‹provider›/‹model›"

[model_providers.opencodex]
name = "OpenCodex"
base_url = "https://‹your-domain›/v1"
env_key = "OPENCODEX_API_KEY"
wire_api = "responses"
```

and `export OPENCODEX_API_KEY=‹your OPENCODEX_API_AUTH_TOKEN›`. For Claude Code, run it with `ANTHROPIC_BASE_URL=https://‹your-domain›` and `ANTHROPIC_AUTH_TOKEN=‹token›`, then pick a hub model with `--model ‹provider›/‹model›`. Any OpenAI-compatible app works with `https://‹your-domain›/v1` and the token as its API key.

**Or join a machine the OpenCodex way.** Install OpenCodex locally (`npm install -g --allow-scripts=bun @bitkyc08/opencodex`), run `railway ssh -- ocx hub invite` and run the `ocx connect` line it prints on your machine. The hub then issues that machine its own key, which you can revoke later in the dashboard's Connect → API Keys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opencodex | [two-workspaces/opencodex](https://github.com/two-workspaces/opencodex) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 10100 | Port the hub listens on. Do not change. |
| `PUBLIC_URL` | - | Optional. Public HTTPS origin of the hub when you add a custom domain, e.g. https://llm.example.com. Empty uses the Railway domain. |
| `OPENCODEX_API_AUTH_TOKEN` | (secret) | The hub's API key. Every client (Codex, Claude Code, curl) sends it as a Bearer token or in x-opencodex-api-key. Requests without it get 401. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** TypeScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/opencodex)
