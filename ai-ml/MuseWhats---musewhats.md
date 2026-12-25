# Deploy MuseWhats on Railway

Your own WhatsApp MCP server for Muse. Deploy, scan QR, connect /mcp.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/musewhats)

## About

Your own WhatsApp MCP server for Muse. Deploy, scan the QR code with WhatsApp, then connect the /mcp link to Muse to read, reply, and post WhatsApp statuses.

This template deploys the MuseWhats MCP server from the public torytech/musewhats GitHub repository. It includes a persistent volume mounted at /data for WhatsApp session data, a public HTTP domain, and pre-configured variables. After deploying, scan the QR code shown by the service with WhatsApp to link your account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| musewhats | [torytech/musewhats](https://github.com/torytech/musewhats) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `AUTH0_DOMAIN` | dev-s0z8jbupqe3git8w.us.auth0.com | Auth0 tenant domain for Muse connector authentication. Pre-configured for MuseWhats. |
| `AUTH0_AUDIENCE` | https://musewhats-production.up.railway.app/mcp | Auth0 API audience for Muse connector authentication. Pre-configured for MuseWhats. |
| `MUSEWHATS_API_KEY` | (secret) | Your private key for MuseWhats, generated automatically when you deploy. You will give this same key to Muse. |
| `WHATSAPP_DATA_PATH` | /data | Path on the volume where WhatsApp session data is stored. Mounted at /data. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/musewhats)
