# Deploy Tripwright on Railway

Travel-planning memory for AI assistants, over MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tripwright)

## About

Tripwright is an open-source trip-planning memory service for AI assistants. It keeps your trip, your requirements and the exact words they came from, looks up transport and weather, and saves a plan change only after the change passes its checks. It speaks MCP (the Model Context Protocol, the open standard that lets AI apps call outside tools), so it works with Claude, ChatGPT, Claude Code, Codex and other MCP clients.

There is no hosted Tripwright service and no signup: each person runs their own copy. This template deploys that copy as one service built from the project's Dockerfile. A volume at `/data` keeps your trips in a local Git repository, Railway gives the service a public domain, and the health check at `/healthz` decides when a deploy is live.

When the deploy finishes, Railway has made a login key for you (the `TRIPWRIGHT_URL_KEY` variable) and put your complete connection address, `https:///mcp/`, in the `TRIPWRIGHT_ADDRESS` variable. Open the service's **Variables** tab, copy that address, and add it to your assistant. The address is your only login: anyone who has it can read and change your trips, so keep it private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Tripwright | [zlxdengtianhei/tripwright](https://github.com/zlxdengtianhei/tripwright) | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `TRIPWRIGHT_ADDRESS` | Your connection address: copy it into Claude, ChatGPT or your coding agent. The service does not read it. |
| `TRIPWRIGHT_URL_KEY` | Login key in your connection address. Generated for your deployment; keep it private. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Python, HTML, CSS, JavaScript, Go Template, Dockerfile

[View on Railway →](https://railway.com/deploy/tripwright)
