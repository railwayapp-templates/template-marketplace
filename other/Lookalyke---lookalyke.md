# Deploy Lookalyke on Railway

Stateful API emulators for development, integration tests, and CI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lookalyke)

## About

Lookalyke gives your team a shared sandbox for Stripe, Twilio, OpenAI, and dozens of other APIs. Point your existing SDKs at its HTTPS endpoints to test stateful responses, signed webhooks, and failure handling without opening vendor accounts or sending real payments or messages.

**For development and testing only. Use synthetic data and Lookalyke sandbox keys.**

This template deploys one service from the public `ghcr.io/jviars/lookalyke:latest` image. It includes a Railway HTTPS domain and a persistent volume mounted at `/data` for SQLite. Railway checks `/_lookalyke/health` before routing traffic to a new deployment.

1. Deploy the template and wait for the service to become healthy.
2. Open the generated HTTPS domain promptly and complete owner setup before sharing the address with teammates. You can enable passkeys from the dashboard.
3. Open a service in the dashboard, select **Connect**, and copy its base URL and sandbox key into your app’s development or CI environment. Start with a sample request and check **Activity** for the result.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lookalyke | `ghcr.io/jviars/lookalyke:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4100 | HTTP port used by Lookalyke and the Railway proxy. |
| `LOOKALYKE_PUBLIC_URL` | - | HTTPS origin for the dashboard, passkeys, and secure sign-in cookies. |

## Configuration

- **Healthcheck:** `/_lookalyke/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/lookalyke)
