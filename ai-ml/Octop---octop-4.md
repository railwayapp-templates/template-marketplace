# Deploy Octop on Railway

Self-hosted multi-user AI assistant with dashboard, agents, chat apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/octop-4)

## About

[Octop](https://github.com/TencentCloud/Octop) is an open-source, self-hosted AI assistant for households, small teams and individuals. One server provides a web dashboard, multiple agents, chat channel integrations (Feishu, DingTalk, Telegram, Discord and more) and scheduled automation.

This template runs the official `ghcr.io/tencentcloud/octop:latest` image with a persistent volume at `/data/.octop` for the built-in SQLite database, so users, agents and workspaces survive redeploys. Sign in as `admin` with the generated password: open the service's Variables tab and copy `OCTOP_DEFAULT_PASSWORD`. Then add your LLM provider key in the dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Octop | `ghcr.io/tencentcloud/octop:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `OCTOP_DEFAULT_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/.octop`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/octop-4)
