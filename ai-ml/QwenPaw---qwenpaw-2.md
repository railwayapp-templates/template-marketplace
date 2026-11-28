# Deploy QwenPaw on Railway

Personal AI assistant with web console, skills and chat channels

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/qwenpaw-2)

## About

[QwenPaw](https://github.com/agentscope-ai/QwenPaw) is a personal AI assistant from AgentScope. It runs in your own environment, has a web console, skills (documents, browser, scheduled tasks) and can connect to chat channels such as DingTalk, Feishu, QQ and Discord.

This template runs the official `agentscope/qwenpaw:latest` image on port 8088 with a persistent volume at `/app/working` (config, memory, skills and provider keys). Because the agent can run commands and read files, the template turns on QwenPaw's login: an admin username and a random password are generated for you and shown in the service's **Variables** tab (`QWENPAW_AUTH_USERNAME`, `QWENPAW_AUTH_PASSWORD`). Open the public URL, sign in with them, then add an LLM provider and its API key in the console settings (or use a local model endpoint).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| QwenPaw | `agentscope/qwenpaw:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `QWENPAW_AUTH_PASSWORD` | (secret) |
| `QWENPAW_AUTH_USERNAME` | (secret) |

## Configuration

- **Start command:** `sh -c 'export QWENPAW_SECRET_DIR=/app/working/.secret; exec /entrypoint.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/working`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/qwenpaw-2)
