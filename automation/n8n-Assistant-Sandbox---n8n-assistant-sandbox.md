# Deploy n8n Assistant Sandbox on Railway

Makes n8n's AI Assistant work on Railway: code sandbox and web search.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-assistant-sandbox)

## About

n8n's AI Assistant builds and fixes workflows from a chat, but it needs a code sandbox that Railway can't normally run. Add this template to your n8n's project and the Assistant works, with web search included.

![Your n8n connected to n8n Assistant Sandbox and web search](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@382afb870e2e4bf9f9982ba0249cd56bc010a0f4/n8n-assistant-sandbox/banner.png)

Needs n8n 2.44 or later and the Hobby plan: the Sandbox uses up to 0.9 GB while the Assistant builds a workflow.

### Connect it to your n8n

1. In your n8n's project, click **Add**, then **Template**, pick **n8n Assistant Sandbox** and click **Deploy Template**.
2. Open your n8n service and look at its **Variables** tab. If `N8N_ENCRYPTION_KEY` isn't listed, go to its **Console** tab, type `cat ~/.n8n/config`, press Enter and copy the `encryptionKey` value. Without it, the redeploy below locks n8n out of its own data.
3. Back in the **Variables** tab, click **Raw Editor**. If you copied a key, add `N8N_ENCRYPTION_KEY=the-key-you-copied` on a new line. Paste this block below it, then click **Update Variables**:

```
N8N_INSTANCE_AI_SANDBOX_ENABLED=true
N8N_INSTANCE_AI_SANDBOX_PROVIDER=n8n-sandbox
N8N_INSTANCE_AI_SANDBOX_API_URL=http://${{Sandbox.RAILWAY_PRIVATE_DOMAIN}}:8080
N8N_SANDBOX_SERVICE_URL=http://${{Sandbox.RAILWAY_PRIVATE_DOMAIN}}:8080
N8N_SANDBOX_SERVICE_API_KEY=${{Sandbox.SANDBOX_API_KEYS}}
N8N_INSTANCE_AI_SEARXNG_URL=http://${{SearXNG.RAILWAY_PRIVATE_DOMAIN}}:8080
```

4. Click **Deploy** on the bar that lists your changes, and wait for n8n to restart.
5. In n8n, open **Assistant** and click **Get started**. The sandbox and web search are already set up: choose your AI provider and paste its API key (how to get an OpenAI key is below).

![Add the template to your n8n's project and paste the block](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@382afb870e2e4bf9f9982ba0249cd56bc010a0f4/n8n-assistant-sandbox/connect-to-n8n.png)

![Create an OpenAI key and paste it into n8n's Assistant](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@382afb870e2e4bf9f9982ba0249cd56bc010a0f4/n8n-assistant/connect-openai.png)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Sandbox | `ghcr.io/mikedepo/n8n-assistant-sandbox:0.1.0` | Worker |
| SearXNG | `ghcr.io/searxng/searxng:2026.11.28-b98615a25` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SANDBOX_API_KEYS` | Sandbox | (secret) | Generated. Your n8n reads it through a reference variable, so you never copy it. |
| `SEARXNG_SECRET` | SearXNG | (secret) | Generated. SearXNG signs its cookies with it. |

## Configuration

- **Healthcheck:** `/healthz`
- **Start command:** `sh -c "mkdir -p /etc/searxng && echo dXNlX2RlZmF1bHRfc2V0dGluZ3M6CiAgZW5naW5lczoKICAgIHJlbW92ZTogW2FobWlhLCB0b3JjaCwgZHVja2R1Y2tnbywgd2lraXBlZGlhLCB3aWtpZGF0YSwgb3BlbnN0cmVldG1hcF0Kc2VydmVyOgogIGxpbWl0ZXI6IGZhbHNlCiAgaW1hZ2VfcHJveHk6IGZhbHNlCiAgcHVibGljX2luc3RhbmNlOiBmYWxzZQpzZWFyY2g6CiAgZm9ybWF0czogW2h0bWwsIGpzb25dCmVuZ2luZXM6CiAgLSBuYW1lOiBiaW5nCiAgICBkaXNhYmxlZDogZmFsc2UK | base64 -d > /etc/searxng/settings.yml && : > /etc/searxng/limiter.toml && exec /usr/local/searxng/entrypoint.sh"`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-assistant-sandbox)
