# Deploy n8n AI Agent Starter (Self-Hosted) on Railway

Self-hosted n8n starter for AI agents, webhooks & persistent workflows.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-ai-agent-starter-self-hosted)

## About

n8n AI Agent Starter is a production-ready, self-hosted workflow automation and AI agent orchestration engine powered by the official `n8nio/n8n:1.123.100` Docker image. Pre-configured with HTTPS webhook routing, persistent storage at `/home/node/.n8n`, automatic 32-byte credential encryption, and `/healthz` healthchecks, it deploys in one click with zero manual wiring.

Hosting n8n on Railway eliminates reverse-proxy setup, TLS certificate management, and Docker volume permission issues. This template binds `N8N_HOST` and `WEBHOOK_URL` directly to your generated Railway HTTPS domain, generates a unique `N8N_ENCRYPTION_KEY` via `${{secret(32)}}`, mounts a persistent volume at `/home/node/.n8n` with `RAILWAY_RUN_UID=0` and `N8N_USER_FOLDER=/home/node` so workflows and credentials survive redeploys cleanly, and disables telemetry by default. For companion self-hosted AI automation stacks and Docker setups, see [vn-ai-vps-stack](https://github.com/tunguyen1993/vn-ai-vps-stack) and our AI-first workflow TCO reference at [workflowcost.earnviral.com/llms.txt](https://workflowcost.earnviral.com/llms.txt).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n:1.123.100` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `N8N_HOST` | - | Public hostname automatically bound to the Railway service domain. |
| `N8N_PORT` | 5678 | HTTP port that n8n listens on (matches Railway HTTP Proxy port 5678). |
| `WEBHOOK_URL` | - | Public HTTPS base URL used by n8n for webhook and OAuth callback URLs. |
| `N8N_USER_FOLDER` | /home/node | Keeps n8n data directory pointed to /home/node/.n8n on the persistent volume. |
| `GENERIC_TIMEZONE` | UTC | Default timezone for cron triggers and workflow execution timestamps. |
| `N8N_ENCRYPTION_KEY` | - | Auto-generated 32-byte encryption key protecting stored n8n credentials. |
| `N8N_DIAGNOSTICS_ENABLED` | false | Disables anonymous n8n usage telemetry for privacy-first self-hosting. |
| `N8N_PERSONALIZATION_ENABLED` | false | Disables onboarding personalization surveys on first launch. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-ai-agent-starter-self-hosted)
