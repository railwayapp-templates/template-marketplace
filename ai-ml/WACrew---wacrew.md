# Deploy WACrew on Railway

Open-source WhatsApp AI agent with a chat panel and an MCP server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wacrew)

## About

WACrew is an open-source WhatsApp AI agent. It connects to your own WhatsApp account by QR code, keeps the history of the chats you pick in a web panel, and lets AI clients like Claude and Cursor use them through an MCP server. Every reply the agent writes goes through a review before it is sent, at a human pace.

WACrew only records what arrives while it is running, so it needs to stay online. This template runs the prebuilt image `ghcr.io/sumioshi/wacrew` as a single service with a volume at `/data`, where the WhatsApp session, messages and media live. Redeploys and image updates keep that volume, so you scan the QR code once. The panel has a login. The username is `admin`, and the password is generated for you in the `PANEL_PASS` variable. After the deploy, open the public URL, sign in, go to `/config`, scan the QR code and pick the chats to follow.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wacrew | `ghcr.io/sumioshi/wacrew:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the panel listens on. Keep 3000. |
| `AUTH_DIR` | /data/auth | Where the WhatsApp session is stored, inside the /data volume. |
| `DATA_DIR` | /data/data | Where messages and media are stored, inside the /data volume. |
| `NODE_ENV` | production | Runtime mode. Keep production. |
| `PANEL_PASS` | - | Password for the WACrew panel. Generated for you; copy it from this variable after deploy. |
| `PANEL_USER` | (secret) | Username for the WACrew panel login. |
| `WAC_DATA_DIR` | /data/data | Data folder read by the MCP server. Same as DATA_DIR. |
| `GROUPS_CONFIG` | /data/groups.config.json | File with the chats you choose to follow, inside the /data volume. |
| `WAC_CONTROL_PORT` | 4310 | Internal port between the collector and the panel. Keep 4310. |
| `WAC_GROUPS_CONFIG` | /data/groups.config.json | Chat settings file read by the MCP server. Same as GROUPS_CONFIG. |
| `TRANSCRIBE_BACKEND` | openrouter | Audio transcription engine. openrouter needs OPENROUTER_API_KEY; without it audio is not transcribed. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/wacrew)
