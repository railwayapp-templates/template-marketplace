# Deploy AgentRun on Railway

Open-source managed-agents server: self-improving agents and workflows

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-agentrun-server)

## About

This template deploys AgentRun, an open-source managed-agents server with a web console, on one Railway service with a persistent volume.

Running AgentRun on Railway keeps your agents, runs and saved secrets on a server you control, in one service with a volume at /data. This is independent community packaging of Parcha-ai/agentrun and is not affiliated with or endorsed by the upstream authors.

Railway handles the container, HTTPS domain, volume, health check and restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agentrun | `ghcr.io/onepush-dev/agentrun:0.1.0-beta.35` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `AGENTRUN_TOKEN` | (secret) | Generated API token (48 chars). Paste it as the setup code at /setup to set the owner password; scripts and the CLI use it as AGENTRUN_API_KEY. |
| `AGENTRUN_SEAL_KEY` | - | Generated 32-byte base64 key that seals saved model keys, MCP credentials and trigger secrets. Keep it: the store refuses to start under another key. |
| `AGENTRUN_PUBLIC_URL` | - | Public HTTPS address of the console (your Railway domain). Keeps setup code-guarded and makes the printed links and webhook URLs correct. |

## Configuration

- **Healthcheck:** `/v2/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-agentrun-server)
