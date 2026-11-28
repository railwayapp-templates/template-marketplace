# Deploy Letta on Railway

Stateful AI agent server with memory, token-protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/letta-1)

## About

[Letta](https://github.com/letta-ai/letta) (formerly MemGPT) builds stateful agents with long-term memory that learn and improve over time.

This template runs the official `letta/letta:latest` image as the Letta App Server (WebSocket) with agent state on a persistent volume at `/root/.letta`. Access requires a capability token: a random `LETTA_APP_SERVER_TOKEN` is generated into the service variables (read it in the Variables tab). Add your model provider key (for example `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`) as a service variable after deploying. Connect Letta Code or the Letta Agent SDK to `wss://` with the token. Agents can run shell commands on this service, so keep the token private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Letta | `letta/letta:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LETTA_APP_SERVER_TOKEN` | (secret) |

## Configuration

- **Start command:** `sh -c 'printf "%s" "$LETTA_APP_SERVER_TOKEN" > /tmp/app-server-token; exec letta server --backend local --listen ws://0.0.0.0:4500 --ws-auth capability-token --ws-token-file /tmp/app-server-token'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.letta`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/letta-1)
