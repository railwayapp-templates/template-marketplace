# Deploy OpenMausBot on Railway

Unofficial: self-hosted AI coding bot team on Claude Code and Codex

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmausbot-1)

## About

> **Unofficial community template.** Not affiliated with or endorsed by Supamaus Software Private Limited. OpenMausBot and MausBot are trademarks of Supamaus Software Private Limited.

OpenMausBot is an open-source, self-hosted team of AI coding bots. They run on your own Claude Code and Codex sign-ins, and each bot gets its own browser. This template runs the official OpenMausBot image behind a small built-in proxy, so you have it online in minutes with nothing to build.

OpenMausBot is designed to trust only connections from its own machine. This template adds Caddy inside the container to accept Railway's traffic and pass it to the server over a private Unix socket. Every visitor is treated as remote, so each device has to be paired with a one-time link before it gets access. There are no passwords to leak. A volume at `/data` keeps chats, engine sign-ins and paired devices across redeploys, and every redeploy pulls the newest official release.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openmausbot | [KiraQiez/openmausbot-railway](https://github.com/KiraQiez/openmausbot-railway) | Web service |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openmausbot-1)
