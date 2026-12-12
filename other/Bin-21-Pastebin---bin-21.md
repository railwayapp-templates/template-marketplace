# Deploy Bin 21 Pastebin on Railway

Privacy-first pastebin: 150+ languages, encryption, burn after reading

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bin-21)

## About

Bin 21 is a modern, privacy-first pastebin: share code and text with no account. It highlights 150+ languages with
Shiki, renders Markdown, encrypts private pastes in the browser (AES-256-GCM, the password never reaches the server)
and can burn a paste after it is read. This template deploys it with storage included: there is nothing to fill in.

Bin 21 is one TanStack Start service. Paste metadata lives in SQLite on a volume at `/data`; paste content lives in a
Railway Bucket (S3-compatible). The template wires both with references, generates the admin token, turns on the
janitor that deletes expired pastes, and uses the service's own domain for links and preview images. It is
single-instance by design (SQLite and in-memory rate limiting), and stays small: about 100 MB of memory when idle.

![Creating a paste](https://raw.githubusercontent.com/t21dev/bin-21/main/docs/screenshots/editor-dark.png)

![Viewing a paste](https://raw.githubusercontent.com/t21dev/bin-21/main/docs/screenshots/view-light.png)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [t21dev/bin-21](https://github.com/t21dev/bin-21) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `S3_BUCKET` | - | Name of the Railway Bucket for paste content. Leave as is. |
| `ADMIN_TOKEN` | (secret) | Token for the /admin analytics page, generated for you. Copy it from here to sign in. |
| `S3_ENDPOINT` | - | Endpoint of the Railway Bucket that stores paste content. Leave as is. |
| `S3_ACCESS_KEY_ID` | - | Access key of the Railway Bucket. Leave as is. |
| `S3_SECRET_ACCESS_KEY` | (secret) | Secret key of the Railway Bucket. Leave as is. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** TypeScript, CSS, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/bin-21)
