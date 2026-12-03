# Deploy Caveman proxy on Railway

Caveman's token-saving proxy for AI apps and SDK agents, locked by a key.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/caveman-proxy-unofficial)

## About

Caveman's proxy shrinks tool output, logs and JSON in your AI API calls, so requests use fewer input tokens. This template runs it on your own URL, locked by a proxy token generated per deploy.

Not affiliated with or endorsed by Caveman.

![Caveman proxy on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@b6233a1/caveman/banner.png)

Official image pinned to bin-v5.1.0, with a volume and health check. Nothing to sign in to: the URL shows `cave_unauthorized` by design; `/health/ready` shows it's up. Only non-streaming requests get compressed, so Claude Code and Codex pass through unchanged.

### Call it from your code

1. On the canvas, click **caveman-proxy**. Copy its URL from **Settings**, **Networking**, and the value of `CAVEMAN_AUTH_TOKEN` from **Variables**: that is your proxy token.
2. Point your SDK at the proxy and send the token in the `x-cave-api-key` header, next to your own provider key. Anthropic in Python:

```python
from anthropic import Anthropic

client = Anthropic(
    base_url="https://YOUR_PROXY_URL",
    api_key="YOUR_ANTHROPIC_KEY",
    default_headers={"x-cave-api-key": "YOUR_PROXY_TOKEN"},
)
```

3. For OpenAI use `base_url="https://YOUR_PROXY_URL/openai/v1"`; for Gemini call `https://YOUR_PROXY_URL/gemini/v1beta/models/MODEL:generateContent`. A response header `x-cave-optimization: caveman-compression` shows the request was compressed.
4. Set a provider key on the deploy form instead, and clients send only the proxy token.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| caveman-proxy | `ghcr.io/juliusbrussee/caveman-proxy:bin-v5.1.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8787 | The port Railway health-checks (/health/ready). |
| `CAVEMAN_HOME` | /data | State on the volume: spend records and the recovery store. |
| `CAVEMAN_MODE` | compress | compress shrinks eligible context before it reaches the provider; record forwards every request unchanged. |
| `CAVEMAN_LISTEN` | 0.0.0.0:8787 | Listen address inside the container. Keep 0.0.0.0:8787. |
| `GEMINI_API_KEY` | (secret) | Optional. Set it and anyone with the proxy token uses this key for Gemini. Leave empty and each client sends its own key. |
| `OPENAI_API_KEY` | (secret) | Optional. Set it and anyone with the proxy token uses this key for OpenAI. Leave empty and each client sends its own key. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Set it and anyone with the proxy token uses this key for Anthropic. Leave empty and each client sends its own key. |
| `CAVEMAN_AUTH_TOKEN` | (secret) | Proxy token, generated per deploy. Every client sends it in the x-cave-api-key header (or as Authorization: Bearer); requests without it get 401. |
| `CAVEMAN_METRICS_TOKEN` | (secret) | Generated per deploy. Send it as Authorization: Bearer to read /metrics. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/caveman-proxy-unofficial)
