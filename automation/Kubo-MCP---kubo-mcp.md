# Deploy Kubo MCP on Railway

Deploy and Host Kubo MCP with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kubo-mcp)

## About

Kubo MCP is a Model Context Protocol server that lets LLM agents store files on IPFS. It ships with its own IPFS Kubo node, so an agent can upload an image or a file and get back a CID and a gateway URL in one call.

The MCP server talks to Kubo's RPC API over Railway's private network, so the admin-level RPC port is never exposed. The MCP checks bearer tokens itself, so no gateway service is needed in front of it. Uploads are streamed, pinned and addressed with CIDv1.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kubo | [FournyP/kubo-railway-template](https://github.com/FournyP/kubo-railway-template) | Database |
| Kubo MCP | `ghcr.io/fournyp/kubo-mcp:1.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `IPFS_PATH` | Kubo | /data/ipfs | Kubo's repo directory. Must be the volume's mount path. |
| `KUBO_ANNOUNCE` | Kubo | - | Multiaddr announced to peers. Set it from the TCP proxy on port 4001 so peers outside Railway can reach the node. |
| `KUBO_API_ADDRESSES` | Kubo | ["/ip4/0.0.0.0/tcp/5001", "/ip6/::/tcp/5001"] | JSON array of RPC API listen addresses. Keep both IPv4 and IPv6 on Railway. |
| `KUBO_API_AUTH_SECRET` | Kubo | (secret) | Bearer token for the RPC API (port 5001). Kubo MCP sends it as Authorization: Bearer [secret]. |
| `KUBO_API_ALLOWED_PATHS` | Kubo | ["/api/v0"] | JSON array of API paths the bearer token may call. |
| `KUBO_SWARM_TCP_ADDRESS_IPV4` | Kubo | /ip4/0.0.0.0/tcp/4001 | IPv4 TCP swarm listen address (libp2p connections) |
| `KUBO_SWARM_TCP_ADDRESS_IPV6` | Kubo | /ip6/::/tcp/4001 | IPv6 TCP swarm listen address (libp2p connections) |
| `KUBO_SWARM_UDP_ADDRESS_IPV4` | Kubo | /ip4/0.0.0.0/udp/4001/quic | IPv4 UDP/QUIC swarm listen address |
| `KUBO_SWARM_UDP_ADDRESS_IPV6` | Kubo | /ip6/::/udp/4001/quic | IPv6 UDP/QUIC swarm listen address |
| `PORT` | Kubo MCP | 3000 | Port Railway routes the domain to. Must match HOST__PORT. |
| `HOST__PORT` | Kubo MCP | 3000 | Port the server binds to. Must match PORT. |
| `KUBO__API_URL` | Kubo MCP | - | Kubo RPC API over Railway's private network. Only change it if you rename the Kubo service. |
| `AUTH__API_KEYS` | Kubo MCP | (secret) | Comma-separated bearer tokens allowed to call /mcp. Clients send Authorization: Bearer [key]. Empty leaves /mcp open, so never clear it on a public domain. |
| `LOGGING__LEVEL` | Kubo MCP | info | Log level: debug, info, warn or error. |
| `MCP__ENABLED_TOOLS` | Kubo MCP | - | Comma-separated allowlist of tools, e.g. add_file,get_file. Empty exposes every tool. |
| `KUBO__AUTHORIZATION` | Kubo MCP | - | Authorization header sent to Kubo. Must match Kubo's KUBO_API_AUTH_SECRET. |
| `IPFS__PUBLIC_GATEWAY_URL` | Kubo MCP | https://ipfs.io | Gateway used to build the gatewayUrl returned for each file. Point it at your own gateway domain (Kubo port 8080) if you add one. |

## Configuration

- **TCP Proxies:** 4001
- **Volume:** `/data/ipfs`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Languages:** Python, Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/kubo-mcp)
