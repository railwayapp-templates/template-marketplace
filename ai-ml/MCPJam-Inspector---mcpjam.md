# Deploy MCPJam Inspector on Railway

Inspect, debug, and evaluate MCP servers with MCPJam on Railway.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mcpjam)

## About

MCPJam Inspector is an open-source testing and evaluation platform for MCP server developers. Inspect tools, resources, prompts, and OAuth exchanges with full JSON-RPC traces, run cross-client evaluations, and preview MCP and ChatGPT app widgets — all from a browser, with no desktop app or local tunnel.

Hosting turns the Inspector into one always-on web service. It serves a browser UI and API, then connects out to the MCP servers you configure from that UI. Access is gated by a private sign-in link printed in the service logs; a fixed session token keeps that link valid across restarts. The deployment is a single stateless service — no database, cache, or persistent volume — behind Railway-managed HTTPS on one public domain. One replica is intentional: session state and local tooling are instance-scoped. The Inspector only reaches MCP servers that are network-reachable from its container: public HTTPS endpoints directly, and same-project servers over Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MCPJam Inspector | [codestorm-official/mcpjam-inspector](https://github.com/codestorm-official/mcpjam-inspector) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MCPJAM_ALLOWED_HOSTS` | - | Hostname allowed to open the Inspector. Add custom domains as a comma-separated list. |
| `MCPJAM_SESSION_TOKEN` | (secret) | URL-safe session secret (32 chars). Keeps the private access link stable across restarts. Rotate if exposed. |
| `MCPJAM_LOCAL_BROWSER_ENABLED` | false | Disables local agent browser tools inside the container. |
| `MCPJAM_ALLOW_WILDCARD_ORIGINS` | false | Only enable if the allowlist uses a wildcard domain. |
| `MCPJAM_INSPECTOR_FRONTEND_URL` | - | Public browser origin used for access links and origin checks. |
| `MCPJAM_LOCAL_COMPUTER_ENABLED` | false | Disables model-driven shell and computer tools inside the container. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/mcpjam)
