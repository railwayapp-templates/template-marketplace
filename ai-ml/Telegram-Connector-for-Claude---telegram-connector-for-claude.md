# Deploy Telegram Connector for Claude on Railway

Your own Telegram connector for Claude: chats, groups, files. Self-hosted.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/telegram-connector-for-claude)

## About

Telegram Connector for Claude is your own private server that logs in to your Telegram account like another Telegram app, through Telegram's official client API. Claude can then read and search your chats, groups and channels back to their first message, read the files people share, and send messages and files for you, always asking first.

It is one small service. You choose an admin password on the deploy form; the encryption key is generated for you. A volume keeps your Telegram session, encrypted, so restarts don't log you out. Messages stay on Telegram and are fetched when asked for. Nobody else can reach your account: the server is yours alone.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| telegram | `ghcr.io/romaxnova/telegram-connector:stable` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Leave as it is. |
| `ADMIN_PASSWORD` | (secret) | Choose a password (12+ characters) for your connector's admin page. Keep it: you need it to log in to Telegram and approve Claude. |
| `DEFAULT_TIMEZONE` | Europe/Paris | Your time zone, e.g. Europe/Paris. |
| `TOKEN_ENCRYPTION_KEY` | (secret) | Generated for you. Encrypts your Telegram session. Never change it. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/telegram-connector-for-claude)
