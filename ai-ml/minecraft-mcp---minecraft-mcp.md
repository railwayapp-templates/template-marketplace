# Deploy minecraft-mcp on Railway

MCP server that gives AI agents RCON control of your Minecraft server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/minecraft-mcp)

## About

Minecraft Server MCP on Railway gives your AI agents (Claude, Cursor, ChatGPT connectors) direct RCON control of a Minecraft Java server: run commands, manage the whitelist, check who is online — over the standard Model Context Protocol at a private, per-deploy secret URL.

**[Deploy Minecraft Server MCP on Railway](https://railway.com/deploy/minecraft-mcp)**

This template deploys one small stateless service (about 60 MB of RAM, no volume) that speaks the vanilla Minecraft RCON protocol (TCP 25575, implemented directly from the wiki.vg spec) and exposes three MCP tools — `mc_command`, `mc_players`, `mc_status` — over streamable-HTTP. The MCP endpoint lives at `https://YOUR-DOMAIN/YOUR-SECRET-PATH/mcp` where the secret path segment is generated automatically per deploy; an optional `MCP_TOKEN` variable adds a Bearer check for clients that can send headers. The RCON target is fixed at deploy time via variables (`RCON_HOST` / `RCON_PORT` / `RCON_PASSWORD`) and is never rewritten per request; RCON itself stays on Railway's private network.

Destructive commands (`stop`, `save-off`, `ban`, `ban-ip`, `banlist`, `kick`, `op`, `deop`) are blocked by default behind `ALLOW_DESTRUCTIVE=false` — blocked commands return guidance text and are never sent to the server. Flip the variable to enable them.

This MCP server does not host Minecraft itself — pair it with a Minecraft Java service in the same project (pairing table below). Bedrock Edition has no RCON, so Java servers only. RCON returns empty output for many successful commands (and cannot detect unknown commands), so a typo'd command can look like silent success — both behaviors are disclosed here and in the README.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mcp | [lNamelessl/minecraft-mcp](https://github.com/lNamelessl/minecraft-mcp) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SECRET_PATH` | (secret) |
| `RCON_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/minecraft-mcp)
