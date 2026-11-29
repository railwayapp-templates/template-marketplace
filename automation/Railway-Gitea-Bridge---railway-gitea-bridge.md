# Deploy Railway Gitea Bridge on Railway

Auto-deploy from Gitea, Forgejo or Codeberg to Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/railway-gitea-bridge)

## About

Self-hosted bridge that deploys your Gitea, Forgejo or Codeberg repos to Railway on push. Attach a public domain before registering a passkey, since the bridge uses RAILWAY_PUBLIC_DOMAIN as its WebAuthn rp_id.

Railway Gitea Bridge is a small Rust service that listens for push webhooks from your Git forge and triggers deployments of your other Railway projects. It stores its state in a SQLite database on a persistent volume mounted at /data. Set RAILWAY_TOKEN to a Railway workspace or account token, optionally set GITEA_URL and GITEA_TOKEN to enable repo listing and auto-created webhooks, then open the public domain to sign in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-gitea-bridge | [gui-wf/railway-gitea-bridge](https://github.com/gui-wf/railway-gitea-bridge) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `RUST_LOG` | info | Log level (default info) |
| `GITEA_URL` | https://codeberg.org | Forge base URL, Gitea, Forgejo or Codeberg |
| `GITEA_TOKEN` | (secret) | Forge API token with read:repository and write:repository, enables repo listing and auto-created webhooks |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Languages:** Rust, HTML, Shell, Nix, Dockerfile

[View on Railway →](https://railway.com/deploy/railway-gitea-bridge)
