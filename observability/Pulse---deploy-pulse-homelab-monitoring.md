# Deploy Pulse on Railway

Password-protected real-time monitoring for Proxmox and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-pulse-homelab-monitoring)

## About

This template deploys the unmodified community Pulse image as one password-protected Railway service.

This template runs the unmodified upstream rcourtman/pulse:6.8.0 Community image, packaged as ghcr.io/onepush-dev/pulse:6.8.0 with a small start wrapper and a volume at /data.

Keep one replica, since configuration, encrypted node credentials and metrics history live on that volume. This is independent community packaging of rcourtman/Pulse v6.8.0. It is not affiliated with or endorsed by the Pulse project or Proxmox Server Solutions, and Proxmox is used here only to name platforms the software can monitor.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pulse | `ghcr.io/onepush-dev/pulse:6.8.0` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `PULSE_AUTH_PASS` | Password for the pre-created Pulse admin user (username admin). Generated per deploy and hashed by Pulse at startup; copy it from this tab to sign in. Clearing it sends Pulse back to first-run setup (the bootstrap token is then printed in the deploy logs). |
| `PULSE_PUBLIC_URL` | Public URL of this Pulse instance, used in links, notifications and Pulse agent install commands. Defaults to the Railway domain; change it if you add a custom domain. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/deploy-pulse-homelab-monitoring)
