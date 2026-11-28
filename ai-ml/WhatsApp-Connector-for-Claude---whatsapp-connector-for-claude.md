# Deploy WhatsApp Connector for Claude on Railway

Your own WhatsApp connector for Claude: chats, groups, files. Self-hosted.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whatsapp-connector-for-claude)

## About

WhatsApp Connector for Claude is your own private server that joins your WhatsApp as a linked device, like WhatsApp Web. Claude can then read your chats and groups, search them, read the PDFs and photos people share, and send messages and files for you, always asking first.

It is one small service. You choose an admin password on the deploy form; the encryption key is generated for you. A volume keeps your WhatsApp session and message index, encrypted, so restarts don't unlink you. Nobody else can reach your data: the server is yours alone.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| whatsapp | `ghcr.io/romaxnova/whatsapp-connector:stable` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Leave as it is. |
| `ADMIN_PASSWORD` | (secret) | Choose a password (12+ characters) for your connector's admin page. Keep it: you need it to link WhatsApp and approve Claude. |
| `DEFAULT_TIMEZONE` | Europe/Paris | Your time zone, e.g. Europe/Paris. |
| `TOKEN_ENCRYPTION_KEY` | (secret) | Generated for you. Encrypts your WhatsApp session. Never change it. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/whatsapp-connector-for-claude)
