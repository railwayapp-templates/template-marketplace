# Deploy GitHub Release Monitor on Railway

Track GitHub, GitLab and Codeberg releases with email and Apprise alerts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/github-release-mon-1)

## About

[GitHub Release Monitor](https://github.com/iamspido/github-release-monitor) is a self-hosted app that watches repositories on GitHub, GitLab and Codeberg and notifies you when a new release appears.

This template runs the official `ghcr.io/iamspido/github-release-monitor:latest` image with a persistent volume at `/app/data`, so your repository list and settings survive redeploys. Login is required (Basic mode). The one-time setup token that creates the first admin account is the `AUTH_SETUP_TOKEN` variable of the service: find it in the Railway Variables tab, open the app URL and use it to create your admin account. Add a GitHub token and mail or Apprise settings later in the service variables to enable higher rate limits and notifications.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitHub Release Monitor | `ghcr.io/iamspido/github-release-monitor:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AUTH_SETUP_TOKEN` | (secret) |
| `BETTER_AUTH_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/github-release-mon-1)
