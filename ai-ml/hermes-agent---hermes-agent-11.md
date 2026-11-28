# Deploy hermes-agent on Railway

Hermes Agent with OpenViking memory backend, scales to zero when idle

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-11)

## About

Hermes Agent is an open-source, autonomous AI agent developed by Nous Research. It features cross-session persistent memory, autonomous skill self-creation, and a unified multi-platform messaging gateway (Telegram, Discord, Slack). Unlike basic chatbots, Hermes executes complex workflows, runs terminal commands, and continually improves its capabilities over time.

Deploying Hermes Agent via this template sets up a serverless, cost-optimized agent stack on Railway. The architecture pairs the Hermes Agent container with OpenViking as a persistent long-term context and memory backend. To avoid public exposure, the deployment runs behind a Tailscale forwarder sidecar, providing secure, encrypted mesh networking access for your agent services. Railway manages automatic scaling and provisions the services to spin down down when idle, minimizing compute overhead and hosting costs while keeping memory state fully persisted across restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes-agent | [hlysine/hermes-agent-railway-template](https://github.com/hlysine/hermes-agent-railway-template) | Web service |
| openviking | [hlysine/openviking-railway-template](https://github.com/hlysine/openviking-railway-template) | Database |
| tailscale-forwarder | `ghcr.io/brody192/tailscale-forwarder:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | hermes-agent | 8080 | API port |
| `ADMIN_PASSWORD` | hermes-agent | (secret) | A custom password to login to Hermes dashboard |
| `ADMIN_USERNAME` | hermes-agent | (secret) | A custom username to login to Hermes dashboard |
| `OPENROUTER_API_KEY` | hermes-agent | (secret) | OpenRouter API key |
| `OPENVIKING_API_KEY` | hermes-agent | (secret) | Generate a user API key once OpenViking is deployed |
| `OPENVIKING_ENDPOINT` | hermes-agent | - | Internal URL to OpenViking server |
| `TELEGRAM_WEBHOOK_URL` | hermes-agent | - | Public URL to receive Telegram webhooks |
| `TELEGRAM_WEBHOOK_SECRET` | hermes-agent | (secret) | Random secret to pass to Telegram |
| `HERMES_TELEGRAM_DISABLE_FALLBACK_IPS` | hermes-agent | true | Disable fallback IPs to disable 30s keep-alive probes, letting the service sleep |
| `PORT` | openviking | 1933 | OpenViking port is hardcoded and cannot be changed |
| `OPENROUTER_API_KEY` | openviking | (secret) | OpenRouter API key |
| `OPENVIKING_API_BASE` | openviking | https://openrouter.ai/api/v1 | OpenAI-compatible gateway base |
| `OPENVIKING_WITH_BOT` | openviking | 0 | `1` also runs the VikingBot gateway |
| `OPENVIKING_VLM_MODEL` | openviking | qwen/qwen3.7-flash | Chat/vision model for semantic extraction. Confirm the exact slug on OpenRouter; use a vision-capable model if ingesting images |
| `OPENVIKING_ROOT_API_KEY` | openviking | (secret) | A random secret key to serve as root API key |
| `OPENVIKING_EMBEDDING_MODEL` | openviking | qwen/qwen3-embedding-8b | Dense embedding model |
| `OPENVIKING_EMBEDDING_DIMENSION` | openviking | 4096 | Must match the embedding model's vector size |
| `TS_AUTHKEY` | tailscale-forwarder | - | Generate a [Tailscale auth key](https://tailscale.com/docs/features/access-control/auth-keys) with `Reusable` enabled |
| `TS_HOSTNAME` | tailscale-forwarder | - | MagicDNS host name exposed to your Tailnet |
| `TS_EPHEMERAL` | tailscale-forwarder | false | Set to false to maintain a stable identity in your Tailnet |
| `TS_STATE_DIR` | tailscale-forwarder | - | A persistent volume is required for non-ephemeral connection |
| `CONNECTION_MAPPING_01` | tailscale-forwarder | - | Connect to the Hermes Agent |
| `CONNECTION_MAPPING_02` | tailscale-forwarder | - | Connect to OpenViking |

## Configuration

- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/app/.openviking`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hermes-agent-11)
