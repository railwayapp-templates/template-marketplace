# Deploy Game-Anything Studio on Railway

Self-hosted Game-Anything hub: play learning games, build new ones with AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/game-anything-studio)

## About

This template deploys a single web service built from the pinned Playwright container image, with
one persistent volume at `/data`. The image bakes the Game-Anything source (pinned commit), its
16 launch games, the `ga` toolchain and the Claude Code and `dsh` harness CLIs. The app binds the
platform-injected port on all interfaces and serves the upstream hub and games from the request's
own public origin. On first boot the upstream workspace installer runs on the volume
(`/data/workspace`) as the non-root app user; the container starts as root only to prepare the
volume and then execs the app as uid 10001. Nothing the image needs is mounted over.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [lNamelessl/game-anything-railway-template](https://github.com/lNamelessl/game-anything-railway-template) | Web service |

## Configuration

- **Healthcheck:** `healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/game-anything-studio)
