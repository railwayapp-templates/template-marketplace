# Deploy Garage MCP on Railway

Ask Claude about your car's battery, charging and location

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/garagemcp)

## About

Garage MCP lets Claude answer questions about your car: battery, range, charging, odometer, tire pressure and location. It is a self-hosted, read-only MCP server that works with Tesla vehicles through the official Fleet API. It never wakes the car or sends commands. Independent project, not affiliated with or endorsed by Tesla.

The template runs one small Python service with a public domain and a volume for your keys and tokens.

**Before you start:** you need a developer account at [developer.tesla.com](https://developer.tesla.com) with a verified email, multi-factor authentication and a payment method. Tesla bills API requests to you, after a monthly discount, separately from Railway.

**Setup**

1. Deploy the template. You don't need to enter anything.
2. Open your new domain (Settings -> Networking). A setup page shows the exact values for the next steps.
3. Create an app at developer.tesla.com using those values. Its name can't include "Tesla" or a car model name.
4. In the service's Variables, add the app's `TESLA_CLIENT_ID` and `TESLA_CLIENT_SECRET`, then deploy the change. The server registers your domain with Tesla by itself.
5. In Claude, add a custom connector with the URL `https://YOUR-DOMAIN/mcp`.
6. Click Connect, enter your `SETUP_SECRET` (generated for you, found in Variables) and sign in to Tesla.

Outside North America, also set `TESLA_API_BASE` to your region's Fleet API URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| garage-mcp | [dbranham20/garage-mcp](https://github.com/dbranham20/garage-mcp) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the server will accept connections on |
| `SETUP_SECRET` | (secret) | Generated for you. Enter it when you add or reconnect the connector in Claude. |
| `TESLA_API_BASE` | - | Only outside North America: your region's Fleet API URL. |
| `TESLA_CLIENT_ID` | - | Leave blank for now. Open your domain after deploying for steps. |
| `TESLA_CLIENT_SECRET` | (secret) | Leave blank for now. Add it with the client ID. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python

[View on Railway →](https://railway.com/deploy/garagemcp)
