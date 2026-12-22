# Deploy Dormouse on Railway

Digital Personal Assistant

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dormouse)

## About

Dormouse is your own small helper that never forgets: reminders that nag until you tap Done, yes/no questions answered with a tap on your phone, daily digests and page watchers. It comes with Voilà, a chat app where you just ask for what you need. Everything runs on your own server, not someone else's app.

This template runs one Dormouse service from its published Docker image, with a volume at /data for your reminders and settings and a public https address. Nothing needs configuring. When it's running, open the address and press **Make it mine**: your browser is signed in and you get your personal sign-in link to keep. Dormouse then walks you through getting notifications on your phone, and Voilà opens at the same address. It makes a backup of your data every day. It's light: about 100 MB of memory and almost no CPU.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| samyakbhuta/dormouse:latest | `ghcr.io/samyakbhuta/dormouse:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port dormouse listens on. Leave as is. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/dormouse)
