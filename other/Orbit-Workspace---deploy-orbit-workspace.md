# Deploy Orbit Workspace on Railway

Self-hosted team chat, tasks, docs and MCP in one binary

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-orbit-workspace)

## About

Orbit Workspace runs the unmodified Orbit v0.3.0 image as one Railway service with a single volume for its SQLite data.

Orbit Workspace keeps your team's chat, tasks, docs and MCP server on infrastructure you control.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| orbit | `ghcr.io/onepush-dev/orbit-workspace:0.3.0` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `ORBIT_APP_KEY` | Generated per deploy (base64 of 32 bytes). Encrypts saved secrets such as SMTP passwords, import tokens and 2FA. Keep a copy and do not change it after setup. |
| `ORBIT_PUBLIC_ORIGIN` | Exact public HTTPS origin Orbit serves from, set to your Railway domain. Update it if you add a custom domain. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/orbit`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-orbit-workspace)
