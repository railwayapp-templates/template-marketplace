# Deploy OpenClaw on NixOS | (Just Updated) Self-Hosted AI Agent, Installs Tools with Nix on Railway

Self-hosted OpenClaw AI agent gateway with nix tools, token generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-on-nixos-or-just-updated-ai-age)

## About

**Built for an LLM agent to deploy and use.** OpenClaw is a self-hosted AI agent gateway: one long-running process that bridges your chat channels (WhatsApp, Telegram, Discord, Slack, Signal, iMessage, Matrix, Teams) to an LLM backend and a set of tool plugins, so you talk to one assistant from wherever you already are. This template runs it on **nix**, which is what makes it different: the agent has the whole nixpkgs collection available at runtime (`nix run nixpkgs#ffmpeg`, `nix profile add nixpkgs#pandoc`) without you rebuilding an image or redeploying. The deploy form has no fields to fill: the gateway token is generated, the gateway is bound to Railway's injected port, and the health endpoint answers as soon as the deploy is green.

OpenClaw wants to be always on: it holds channel connections open and answers whenever you message it, which is the workload a laptop is bad at and a small always-on container is good at. The template runs one service, a wrapper image (`ghcr.io/bon5co/openclaw-nixos-railway:latest`) built on the `nixos/nix` image with the newest `openclaw` release from npm installed on top, and rebuilt every week so a redeploy picks up the newest OpenClaw. A volume at `/home/node` holds everything stateful: OpenClaw splits state across `~/.openclaw` (config, workspace, sessions) and `~/.config/openclaw` (the OAuth-token encryption key), and a narrower mount quietly loses key material on redeploy. OpenClaw 2026.12 refuses gateway-authenticated calls that arrive through a proxy unless the proxy is listed in `gateway.trustedProxies` (otherwise `403 proxy_attribution_required`), so the entrypoint sets it to Railway's edge range `100.64.0.0/10` on every boot; add an `OPENCLAW_TRUSTED_PROXIES` variable (comma-separated CIDRs) to use another list. Nix packages the agent installs at runtime live in `/nix/store`, which is not on the volume: they are fetched again from the binary cache after a redeploy, which is a copy rather than a build.

**Memory floor: 1 GB.** Measured, not guessed: the Free plan's 0.5 GB is out-of-memory killed while unpacking the nixpkgs channel, and on 1 GB this image idles around 290 to 365 MB with headroom for the channel spike. Deploy it on Trial or Hobby. OpenClaw does no useful work without an LLM provider key (Anthropic, OpenAI, Google Gemini, OpenRouter, DeepSeek, Groq, Mistral, or an OpenAI-compatible endpoint): add one as a variable on the service.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `openclaw` service)
- Private URL: `http://openclaw.railway.internal:8080`
- Credentials: the variable `OPENCLAW_GATEWAY_TOKEN` on the `openclaw` service; the LLM provider key is yours to add and is not a template variable
- Auth: send `Authorization: Bearer TOKEN` on `POST /tools/invoke`; the Control UI at `/` and the WebSocket gateway take the same token
- Health: `GET /health` returns 200 and `"status":"live"` without credentials; `GET /ready` returns 200 once the gateway has finished starting

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openclaw | `ghcr.io/bon5co/openclaw-nixos-railway:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openclaw-on-nixos-or-just-updated-ai-age)
