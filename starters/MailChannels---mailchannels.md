# Deploy MailChannels on Railway

Send your app’s transactional emails. Scale with multi-tenant sub-accounts.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mailchannels)

## About

MailChannels is an email delivery platform for developers. Its Email API lets applications send
transactional messages over REST or SMTP, with official SDKs and signed webhooks for delivery
events. Use it for receipts, authentication emails, account alerts, and other application-generated
messages without operating your own email delivery infrastructure.

Deploying this integration on Railway gives your app a small Node.js service that can submit
transactional messages to MailChannels without running an email server. Railway builds and runs the
service; MailChannels processes accepted requests and handles delivery. MailChannels also supports
signed delivery webhooks and metrics, which you can integrate as your monitoring needs grow.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MailChannels Starter | [mailchannels/mailchannels-node-railway-starter](https://github.com/mailchannels/mailchannels-node-railway-starter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MAILCHANNELS_API_KEY` | (secret) | API key to authenticate requests to the MailChannels Email API. Create a new key at https://dash.mailchannels.com/ |

## Configuration

- **Start command:** `pnpm start`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript

[View on Railway →](https://railway.com/deploy/mailchannels)
