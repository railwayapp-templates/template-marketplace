# Deploy Paperclip on Railway

Open-source orchestration for teams of AI agents with goals and budgets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-9)

## About

[Paperclip](https://github.com/paperclipai/paperclip) is a Node.js server and React UI for orchestrating a team of AI agents: define goals, hire agents, set budgets and track work and costs from one dashboard.

This template runs the official `ghcr.io/paperclipai/paperclip:latest` image in authenticated mode with a persistent volume at `/paperclip` and its embedded PostgreSQL database. The volume holds the database, uploads, the local secrets key and agent workspaces. Session-signing secrets are generated for you. Open the public URL right after the deploy, create an account, and claim the instance as its first admin in the browser (the first account to claim wins, so do it before sharing the link). To make agents do real work, add a provider key such as `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` under the service variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Paperclip | `ghcr.io/paperclipai/paperclip:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `BETTER_AUTH_SECRET` | (secret) |
| `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paperclip-9)
