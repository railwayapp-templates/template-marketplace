# Deploy Switchboard on Railway

Your private WhatsApp, LinkedIn and Instagram connector for Claude

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/switchboard)

## About

Switchboard is a private connector that lets Claude read your WhatsApp, LinkedIn and Instagram messages and draft replies for you, in Claude chat, Cowork, scheduled tasks and Claude Code. Claude reads and drafts, but nothing is sent until you tap confirm on a page showing the exact message and recipient.

Switchboard runs as one small service on Railway with a 1 GB volume for its settings and drafts. It connects to your messaging accounts through Unipile, which links WhatsApp by QR code. After deploying, you add two values in Railway's Variables: your Unipile API key and a long password from your password manager. Then you add Switchboard as a custom connector in Claude, sign in once with that password, and you're live. Sends are capped at 30 a day per channel by default to keep your accounts safe, and only you can sign in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| switchboard | `ghcr.io/ai-makeover/switchboard:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | The port the server listens on. Leave it at 8000. |
| `AUTH_MODE` | password | How you sign in to your connector. Leave it as password. |
| `ENABLED_CHANNELS` | whatsapp | Which channels to switch on, comma separated: whatsapp, linkedin, instagram. |
| `UNIPILE_API_BASE` | https://api.unipile.com | Your Unipile API address. Keep the default unless your Unipile dashboard shows a different one. |
| `UNIPILE_API_VERSION` | v2 | v2 for new Unipile accounts, v1 for older ones. |
| `WHATSAPP_ACCOUNT_ID` | - | Your WhatsApp account ID from the Unipile dashboard, after you link WhatsApp by QR code. |
| `LINKEDIN_SENDS_PER_DAY` | 30 | The daily cap on LinkedIn messages. 30 is a safe default. |
| `WHATSAPP_SENDS_PER_DAY` | 30 | The most WhatsApp messages Switchboard will send in a day. 30 keeps your number safe. |
| `INSTAGRAM_SENDS_PER_DAY` | 30 | The daily cap on Instagram DMs. 30 is a safe default. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/switchboard)
