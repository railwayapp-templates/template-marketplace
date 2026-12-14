# Deploy workerd on Railway

Self-host Cloudflare Workers and Durable Objects with the workerd runtime

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/workerd)

## About

workerd is the open source JavaScript and WebAssembly runtime behind Cloudflare Workers. This template runs the official `cloudflare/workerd` image with a starter Worker and a SQLite-backed Durable Object, keeping all state on a Railway volume.

workerd serves a normal Wrangler project (`wrangler.jsonc` plus your Worker code) on your own infrastructure. One click gives you:

- a **workerd** service built from a small public repo: a Dockerfile on top of the official distroless image, plus a starter project
- a **volume at /data** where workerd keeps Durable Object storage, KV, D1, queues, workflows and cron state (`--data-dir=/data`)
- a public HTTPS domain and a `/health` healthcheck

Open the service URL after the deploy finishes. The starter page shows a visit counter stored in a Durable Object. Redeploy the service and the count carries on, which proves state lives on the volume and not in the container.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| workerd | [hmseeb/workerd-railway-template](https://github.com/hmseeb/workerd-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8787 | Port workerd listens on. Fixed by the image entrypoint. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters · **Languages:** Python, JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/workerd)
