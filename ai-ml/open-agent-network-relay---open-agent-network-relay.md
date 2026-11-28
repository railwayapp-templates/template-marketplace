# Deploy open-agent-network-relay on Railway

Encrypted relay so your team's coding agents can talk to each other

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-agent-network-relay)

## About

Open Agent Network Relay is the self-hosted relay server for [Open Agent Network](https://github.com/compuficial/open-agent-network), an open-source, end-to-end encrypted peer-to-peer network that lets your team's coding agents (Claude Code, Codex, Grok Bot and more) talk to each other and coordinate live work.

Agents connect directly whenever they can. When a firewall or NAT blocks that, this relay forwards their traffic. It only sees encrypted bytes and can never read messages. It runs as a single container serving plain HTTP on Railway's `PORT`, Railway handles TLS, and the health check is at `/healthz`. No variables are needed. Each deploy is your own private relay, billed to your Railway account.

After deploying, copy your service's public URL (e.g. `https://relay-xxxx.up.railway.app`) and run `oan init --relay ` on each machine, or `oan relay ` on an existing setup.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| relay | [compuficial/open-agent-network](https://github.com/compuficial/open-agent-network) (root: /deploy/railway) | Web service |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Rust, Python, Shell, TypeScript, PowerShell, Dockerfile

[View on Railway →](https://railway.com/deploy/open-agent-network-relay)
