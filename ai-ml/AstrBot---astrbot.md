# Deploy AstrBot on Railway

Chatbot framework connecting LLMs to QQ, Telegram, Discord and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/astrbot)

## About

[AstrBot](https://github.com/AstrBotDevs/AstrBot) is an open-source agentic chatbot framework. It connects large language models to messaging platforms such as QQ, Telegram, Discord, Slack and Lark, with plugins, tools and a web dashboard.

This template runs the official `soulter/astrbot:latest` image with a persistent volume at `/AstrBot/data`, so configuration, plugins and conversation data survive redeploys. Open the public URL to reach the WebUI. The default dashboard login is `astrbot` / `astrbot`; change the password on first sign-in. Then add an LLM provider and a messaging platform in the dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AstrBot | `soulter/astrbot:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/AstrBot/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/astrbot)
