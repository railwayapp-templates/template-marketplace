# Deploy Docker Agentic Cloud CI Bridge on Railway

MCP server running approved CI tasks in Docker Agentic Cloud sandboxes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docker-agentic-cloud-ci-bridge)

## About

An MCP server that runs operator-approved CI tasks for exact commits in Docker Agentic Cloud sandboxes. AI agents can start builds, read status and logs, and fetch declared artifacts. They cannot run arbitrary commands or read secret values.

The bridge is a single Node.js service. It authenticates every request with a bearer API key, launches one sandbox per build through your Docker account, and deletes it afterwards. Job records live on a volume mounted at `/data`. Keep the volume attached: request de-duplication and the one-build-at-a-time rule depend on it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| docker-ci-bridge | [VrilLabs/docker-cloud-ci-mcp](https://github.com/VrilLabs/docker-cloud-ci-mcp) | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `BRIDGE_API_KEY` | (secret) |

## Configuration

- **Volume:** `/data`

**Category:** Automation · **Languages:** JavaScript

[View on Railway →](https://railway.com/deploy/docker-agentic-cloud-ci-bridge)
