# Deploy ChainOS on Railway

A lightweight, self-hosted workflow automation platform.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chainos)

## About

ChainOS is a lightweight, self-hosted workflow automation platform, an alternative to n8n. You build workflows on a visual canvas that connects triggers, logic and apps, then run them by hand, by webhook or on a schedule. It runs as one process with one SQLite database.

Deploying ChainOS on Railway runs the published ChainOS Docker image as a single service. The template attaches a volume at `/data` that keeps the database and run history across restarts, and it generates the sign-in and encryption secrets for you. After the first deploy, copy the public Railway domain into `BETTER_AUTH_URL` with `https://` and no trailing slash, then redeploy. Create your account straight away, because anyone who can reach the address can sign up. Keep one instance, since the database is a single file. Upgrade by redeploying the latest image, or pin a version tag to stay on one release.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ahm0xc/chainos:latest | `ghcr.io/ahm0xc/chainos:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5690 | The port you want to run the app on |
| `ENCRYPTION_KEY` | - | > Generated automatically. Keep this value safe: changing it makes every saved secret and plugin credential unreadable. |
| `BETTER_AUTH_URL` | - | The url where the app will be hosted |
| `BETTER_AUTH_SECRET` | (secret) | > Generated automatically. Used to sign sign-in sessions. Changing it logs everyone out. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/chainos)
