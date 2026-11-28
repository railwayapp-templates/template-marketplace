# Deploy best-free-static-contact-example on Railway

Deploy and Host a React Contact Form with a Private API on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/best-free-static-contact-example)

## About

A React/Vite contact page and a separate Node.js form API. The frontend serves static assets and proxies submissions to the API through Railway private networking. The API validates fields and saves messages to a persistent volume. It does not send email.

The template creates a public `web` service, a private `api` service, and a volume mounted at `/data` for JSONL submissions. Defaults are included for both ports and the storage directory. The frontend's API host is a service reference, so every deployment uses its own API. There are no external API keys or required user inputs. Railway hosting resource usage is billed according to your plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [WillRaphaelson/railway-react-contact-form](https://github.com/WillRaphaelson/railway-react-contact-form) (root: /frontend) | Web service |
| api | [WillRaphaelson/railway-react-contact-form](https://github.com/WillRaphaelson/railway-react-contact-form) (root: /api) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | web | 3000 |
| `PORT` | api | 3001 |
| `DATA_DIR` | api | /data |

## Configuration

- **Start command:** `npm start`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters · **Languages:** JavaScript, TypeScript, HTML

[View on Railway →](https://railway.com/deploy/best-free-static-contact-example)
