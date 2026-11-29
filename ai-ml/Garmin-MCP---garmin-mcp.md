# Deploy Garmin MCP on Railway

MCP Tools to allow an LLM read-only connection to your Garmin fitness data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/garmin-mcp)

## About

Garmin MCP lets Claude answer questions about your sleep, recovery, heart rate, training load and activities.
It is a self-hosted, read-only MCP server that works with your Garmin Connect data through Garmin's official
Personal API. Independent project, not affiliated with or endorsed by Garmin.

The template runs one small Python service with a public domain and a volume for sign-in data.

**Before you start:** create a Personal API key at connect.garmin.com > Settings > Personal API token
(Create Key). Garmin shows the key once, and it expires after at most a year. Railway hosting is billed
separately.

**Setup**

1. Deploy the template and paste your key into `GARMIN_PERSONAL_API_KEY`. `SETUP_SECRET` is generated for you.
2. In Claude, add a custom connector with the URL `https://YOUR-DOMAIN/mcp`. Your domain is under
   Settings -> Networking.
3. Click Connect and enter your `SETUP_SECRET` (found in Variables).

When the key expires, create a new one and replace `GARMIN_PERSONAL_API_KEY`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| garmin-mcp | [dbranham20/garmin-mcp](https://github.com/dbranham20/garmin-mcp) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | port |
| `USER_TZ` | America/New_York | Your time zone (an IANA name such as America/Chicago). Sets what "today" means. |
| `SETUP_SECRET` | (secret) | Generated for you. Enter it when you add or reconnect the connector in Claude. |
| `GARMIN_PERSONAL_API_KEY` | (secret) | Your Garmin Connect Personal API key, from connect.garmin.com > Settings > Personal API token. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python

[View on Railway →](https://railway.com/deploy/garmin-mcp)
