# Deploy Daymark on Railway

A private habit tracker for one person, on your own server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/daymark)

## About

Daymark is a private habit tracker for one person. Each habit is a key: tap it to check it off, count something or add minutes. A plant grows as you meet the day's goals and blooms when you've met them all.

![Daymark on a computer: today's progress beside a key for each habit](https://raw.githubusercontent.com/joeychilson/daymark/main/.github/screenshots/today-light.png)

Daymark runs as one small service with its own address. Your journal is a single file on the included volume, and it's backed up every day. New versions install by themselves between 08:00 and 12:00 UTC, which you can change or turn off in the service's settings.

There are no accounts, analytics or outside requests. An owner key is made for you when you deploy, and only that key or a passkey you add can open your journal in the app. Anyone with access to your Railway project can also read the file, so share the project only with people you trust.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Daymark | `ghcr.io/joeychilson/daymark:latest` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `OWNER_KEY` | Opens your journal. Copy it into your password manager and never share it. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/daymark)
