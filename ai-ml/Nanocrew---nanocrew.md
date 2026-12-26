# Deploy Nanocrew on Railway

Self-hosted AI teammates, each with a job, a memory and its own computer.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nanocrew)

## About

Nanocrew gives you AI teammates, called nanos, on a server of your own. Each nano has a job, a memory, a conversation, and a computer it runs commands in. You choose the model it thinks with, and what it may do without asking you.

Nanocrew is one service with a volume for its database and uploads. Each nano's computer is a Railway Sandbox of its own, which sleeps after 5 idle minutes. This needs the Hobby or Pro plan, because on others Railway deletes idle sandboxes, and the nano's files with them.

After the deploy:

1. Copy `SIGN_UP_CODE` from the service's variables, open its domain and sign up with it. The first account owns the install.
2. In the project's Settings, under Tokens, create a token for the production environment. Add it to the service as `RAILWAY_SANDBOX_TOKEN`, and deploy the change. Until then nanos can chat, but have no computer.
3. In Nanocrew's Settings, under Models, connect a model provider with your own key.

Keep the service at one replica. The token can change everything in its environment, so don't put other apps in this project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Nanocrew | [timborovkov/nanocrew](https://github.com/timborovkov/nanocrew) | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `SIGN_UP_CODE` | Made for you. Enter it when you create the first account. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** AI/ML · **Languages:** Rust, TypeScript, CSS, Python, Shell, JavaScript, Dockerfile, HTML, C

[View on Railway →](https://railway.com/deploy/nanocrew)
