# Deploy AgentiSend Next.js contact form on Railway

Next.js contact form that sends email via AgentiSend

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentisend-nextjs-contact-form)

## About

A Next.js App Router contact form that sends email through AgentiSend from a Server Action. AgentiSend is a Resend alternative: an email API for apps, with per-key budgets and a kill switch for AI agents.

Deploy the starter from GitHub, set AGENTISEND_API_KEY (a key with sending_access from https://console.agentisend.com/api-keys), MAIL_FROM (an address on a domain you have verified in AgentiSend) and CONTACT_TO (where messages go). Railway builds and serves the app on a public domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nextjs-starter | [agentisend/nextjs-starter](https://github.com/agentisend/nextjs-starter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MAIL_FROM` | - | The From address, on a domain you have verified in AgentiSend |
| `CONTACT_TO` | - | Where messages from the form go |
| `AGENTISEND_API_KEY` | (secret) | A key with sending_access, from https://console.agentisend.com/api-keys |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, CSS

[View on Railway →](https://railway.com/deploy/agentisend-nextjs-contact-form)
