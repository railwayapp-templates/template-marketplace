# Deploy Open Ship on Railway

Self-hosted Review, Steward and Approvals for GitHub pull requests.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-ship)

## About

Open Ship is a self-hosted service for GitHub pull requests. Its Review posts findings as a check and as comments. Its Steward fixes failing checks, merge conflicts and review comments, and pushes the fixes. Its Approvals check holds a pull request until your policy allows the merge. You run it with your own model API key.

Open Ship is one Node.js process with a SQLite database on a volume at `/data`. This template starts it from the image `ghcr.io/kstulgys/open-ship`. The first deploy starts in setup state. Open the setup URL from the deploy log on the public domain, and the setup page creates your GitHub App. Then redeploy the service: Open Ship reads the new app from the volume, so you do not change `OPEN_SHIP_CONFIG_YAML`. Run one replica only. The full guide is the Railway page of the docs: https://github.com/kstulgys/open-ship/blob/main/docs/hosting/railway.md

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-ship | `ghcr.io/kstulgys/open-ship:0.3.14` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Keep 3000. Railway sends the health check to this port. |
| `E2B_API_KEY` | (secret) | The E2B API key. The Steward runs its Sandboxes on E2B, because Railway has no Docker daemon. |
| `ANTHROPIC_API_KEY` | (secret) | The Anthropic API key. The Model role lens in OPEN_SHIP_CONFIG_YAML uses it. |
| `OPEN_SHIP_CONFIG_YAML` | {data_dir: /data, server: {host: 0.0.0.0, port: 3000}, credentials: {anthropic: {type: api_key, env: ANTHROPIC_API_KEY}}, model_roles: {lens: {provider: anthropic, model: claude-haiku-4-5, credential: anthropic}}, repos: [acme/app], repo_defaults: {review: {trigger: once}}, sandbox: {backend: e2b}} | The Instance config, on one line in YAML flow style, because this form field is one line. Set your Repos in repos, such as repos: [acme/app, acme/api]. After setup, redeploy: the Instance reads the GitHub App from /data. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/open-ship)
