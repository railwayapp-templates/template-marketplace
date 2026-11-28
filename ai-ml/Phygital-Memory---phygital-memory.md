# Deploy Phygital Memory on Railway

Your notes on your own server, for the AI on your phone.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/phygital-memory)

## About

Phygital Memory is an open source notes app that becomes your second brain. Phygital Memory Server is the same app on a server you own, so the AI apps on your phone (Claude, ChatGPT and others) can reach your notes even when your computer is off. Your notes stay plain files you own, encrypted when you want.

This template runs the official Phygital Memory Server image with a disk at /data for your memories and settings. Railway gives it an HTTPS address, and the server picks it up by itself. On the first visit, the page asks for the setup code from the deploy log, then you choose the server's passphrase. You get the same screens as the desktop app in your browser, and an AI door at your address with /mcp at the end. Every AI app starts read only until you allow edits. The service updates itself overnight when a new release is out.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Phygital Memory | `ghcr.io/phygital-brain/phygital-memory:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8790 | The port the server listens on. Leave it as it is. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/phygital-memory)
