# Deploy Hermes Agent (Private via Tailscale) on Railway

Private Hermes Agent over Tailscale. No public URL, zero config.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-private-via-tailscale)

## About

[Hermes Agent](https://github.com/NousResearch/hermes-agent) is the open-source, self-improving AI agent from Nous Research, with persistent memory, skills, a terminal, web search and scheduled (cron) jobs. This template runs your own Hermes on Railway, reachable **only from your Tailscale tailnet**, from **Hermes Desktop** or a browser. No public URL, nothing to configure.

Hermes runs as a long-lived **gateway**: it owns your chats, memory, cron jobs and the **Webapp** API that Hermes Desktop connects to. The template deploys two services:

- **hermes**: the official `nousresearch/hermes-agent` image, pinned by digest, with its data on a volume.
- **tailscale**: a Tailscale machine that joins your account with one click on a login link, serves `https://hermes..ts.net` with a valid certificate, and forwards to Hermes over Railway's private network.

Neither service has a public domain. Sign-in stays on, and the only way in is your tailnet.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes | [lludol/hermes-agent-tailscale-railway](https://github.com/lludol/hermes-agent-tailscale-railway) (root: /hermes) | Database |
| tailscale | [lludol/hermes-agent-tailscale-railway](https://github.com/lludol/hermes-agent-tailscale-railway) (root: /tailscale) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | hermes | 9120 | Port the Hermes Webapp listens on. Also used by the Railway healthcheck. |
| `HERMES_DASHBOARD_SESSION_TOKEN` | hermes | (secret) | Token for Hermes Desktop's "Session token" connection option. |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | hermes | (secret) | Key that signs login sessions, keeping you signed in across restarts. |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | hermes | (secret) | Password to sign in from the browser or Hermes Desktop ("Sign in"). |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | hermes | (secret) | Username to sign in from the browser or Hermes Desktop ("Sign in"). |
| `PORT` | tailscale | 9002 | Port of the Tailscale health endpoint (/healthz) used by the Railway healthcheck. |
| `HERMES_PORT` | tailscale | - | Port of the Hermes Webapp that Tailscale forwards traffic to. |
| `TS_HOSTNAME` | tailscale | hermes | Tailscale machine name. Your URL is https://<TS_HOSTNAME>.<tailnet>.ts.net. |
| `HERMES_PRIVATE_HOST` | tailscale | - | Private address of the hermes service. Set automatically, don't change. |

## Configuration

- **Healthcheck:** `/api/status`
- **Volume:** `/opt/data`
- **Healthcheck:** `/healthz`
- **Volume:** `/var/lib/tailscale`

**Category:** AI/ML · **Languages:** Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/hermes-agent-private-via-tailscale)
