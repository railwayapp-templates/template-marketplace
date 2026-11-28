# Deploy MailChannels Email API on Railway

Send receipts, resets and alerts from Node.js with MailChannels.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mailchannels-email-api)

## About

![MailChannels logo](https://ph-files.imgix.net/e25cf7a1-6792-4210-8e27-214d7471cf26.png)

MailChannels is an email delivery service for developers. Its **Email API** sends transactional email such as receipts, password resets, sign-in codes and account alerts over a REST API or SMTP, with official SDKs, DKIM signing, domain lockdown and signed delivery webhooks. This template deploys a small **Node.js starter service** that sends email through the MailChannels Email API using the official `@mailchannels/sdk` package, so you have a working base to build your own email service on Railway. The starter is MIT licensed and comes from MailChannels' own starter repository. MailChannels' free developer plan sends up to 100 emails a day, with paid plans priced by volume. Resend's Pro plan costs $20 per month for 50,000 emails. The service itself costs only a few dollars a month on Railway.

---

Most apps need to send email, but running a mail server means managing IP reputation, bounces, blocklists and authentication records. An email API moves that work to a provider. A small service on Railway that wraps the API gives your other services one place to send email from, with your API key kept out of front-end code.

**REST and SMTP.** Send through the REST API with the SDK, or use SMTP from apps that only speak SMTP.

**Domain lockdown.** MailChannels only sends for domains you authorize with a DNS record, which stops anyone else from using your account to send as your domain.

**DKIM, SPF and DMARC.** Sign messages with DKIM and publish SPF and DMARC records so inbox providers trust your mail.

**Delivery webhooks.** Receive signed webhooks for delivered, bounced, complained and other events, and update your app accordingly.

**Sub-accounts.** Separate sending for different customers or products with sub-accounts, each with its own keys and limits.

**Official SDK.** The `@mailchannels/sdk` package handles requests, errors and types for TypeScript and JavaScript.

---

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

[View on Railway →](https://railway.com/deploy/mailchannels-email-api)
