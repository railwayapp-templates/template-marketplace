# Deploy Craft Agents Server on Railway

Headless Craft Agents server with web UI, persistent volume and HTTPS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/craft-agents-server)

## About

Craft Agents is an open-source (Apache 2.0) agent workspace from Craft Docs, built on the Claude Agent SDK and Pi SDK. It connects agents to MCP servers, REST APIs and local tools, with sessions, skills, sources, permission modes and automations. This template runs the headless server, with a built-in web UI and a remote endpoint for the desktop app.

The headless server keeps agent sessions running independently of your laptop. The Craft Agents desktop app connects to it as a thin client, or you can use the built-in web UI in a browser. Session logic, tool execution and LLM calls all run on the server. Hosting it needs a persistent volume for workspaces, sessions, credentials and LLM connections, plus TLS for the WebSocket RPC channel. In this template, Railway's edge provides HTTPS/WSS, a volume holds state across redeploys, and the start command takes ownership of the volume and then drops to a non-root user, because the Claude Agent SDK won't run as root. Railway uses the /health endpoint for zero-surprise deploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| craft-agents-server | `ghcr.io/craft-ai-agents/craft-agents-server:0.15.11` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOME` | /home/craftagents | Home directory for the server process. Keeps tools that write under ~ (git, CLI caches) on the expected path when the container starts as root. |
| `PORT` | 9100 | Tells Railway which port to run the /health check against. The server itself listens on CRAFT_RPC_PORT (default 9100); keep both the same. |
| `CRAFT_RPC_HOST` | 0.0.0.0 | Address the server binds for RPC, WebSocket and web UI. Must be a non-loopback address so Railway's proxy can reach it. 127.0.0.1 makes the service unreachable. |
| `CRAFT_RPC_PORT` | 9100 | Port the server binds for RPC, WebSocket and web UI. Must match the public networking target port and PORT. |
| `CRAFT_CONFIG_DIR` | /home/craftagents/.craft-agent | Directory for server state (workspaces, sessions, LLM connections, credentials). Must match the volume mount path or data is lost on redeploy. |
| `CRAFT_SERVER_TOKEN` | (secret) | Auth token for the Craft Agents server. Desktop clients use it to connect. It's also the web UI login if no password is set. Generated per deploy; keep it secret. |
| `CRAFT_WEBUI_WS_URL` | - | WebSocket URL the browser uses to reach the server. It must be wss:// on the public domain, because Railway handles TLS at the edge. Update it if you add a custom domain. |
| `CRAFT_WEBUI_PASSWORD` | (secret) | Optional, shorter password for web UI login. If left blank, the web UI uses CRAFT_SERVER_TOKEN |
| `CRAFT_WEBUI_SECURE_COOKIE` | true | Forces the Secure flag on the web UI session cookie. Required because the container only sees HTTP behind Railway's HTTPS proxy. |

## Configuration

- **Start command:** `sh -c 'chown -R craftagents:craftagents /home/craftagents/.craft-agent && exec setpriv --reuid=craftagents --regid=craftagents --init-groups bun run packages/server/src/index.ts --allow-insecure-bind'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/craftagents/.craft-agent`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/craft-agents-server)
