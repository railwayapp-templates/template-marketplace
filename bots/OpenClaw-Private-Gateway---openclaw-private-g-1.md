# Deploy OpenClaw Private Gateway on Railway

Private OpenClaw Gateway on Railway, reachable only through your Tailscale.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-private-g-1)

## About

OpenClaw is an open-source personal AI assistant Gateway. This template deploys it as a single private Railway service that you reach only through your Tailscale network. There is no public domain.

This template runs the official OpenClaw image (pinned by digest) as the main process. A short entrypoint prepares the volume, logs Tailscale in on first boot, and drops root before OpenClaw starts. A small sidecar runs `tailscaled` and relays Railway's health checks.

The Gateway listens only on loopback. OpenClaw manages Tailscale Serve itself and publishes it at `https://..ts.net`. Browsers and apps on your tailnet sign in with their Tailscale identity.

Setup asks for two things: a name for your Gateway and a Tailscale auth key. The Gateway token is generated automatically. All state (OpenClaw data, Tailscale identity, home directory, Homebrew) is stored on a persistent volume at `/data`. Tools for skills (`gh`, `gog`, Claude Code, Codex, `jq`, `tmux`, ImageMagick) are included.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openclaw-railway-template | [Zain-ul-din/openclaw-railway-template](https://github.com/Zain-ul-din/openclaw-railway-template) | Database |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `TS_AUTHKEY` | Tailscale auth key (tskey-auth-...) used to join this Gateway to your tailnet on first boot. Create one at login.tailscale.com/admin/settings/keys. |
| `OPENCLAW_MACHINE_DISPLAY_NAME` | Name for your Gateway. It becomes the tailnet address, e.g. "My Gateway" gives https://my-gateway.<tailnet>.ts.net. |

## Configuration

- **Volume:** `/data`

**Category:** Bots · **Languages:** TypeScript, Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/openclaw-private-g-1)
