# Deploy IronClaw on Railway

IronClaw Pro Stack: private Iron Claw AI agent with persistent workspace.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ironclaw-1)

## About

For a private Rust-based AI agent workspace on Railway, use [IronClaw](https://railway.com/deploy/ironclaw-1). This template packages NEAR AI's native web interface with generated access credentials, a persistent runtime home and a workspace volume. Configure the model provider before running AI tasks. It fits a single-tenant workspace for conversations, tools, memory and automations; it is not a shared sandbox for unrelated customers.

The official `nearaidev/ironclaw` image is pinned by digest. The hosted single-tenant volume profile stores its runtime home under `/data/ironclaw-reborn`, including configuration and durable state. The workspace root is also inside the same persistent Railway volume. One replica is used for this single-writer volume layout.

Open the generated HTTPS domain. When prompted for access, use `IRONCLAW_REBORN_WEBUI_TOKEN` from the service variables. `IRONCLAW_REBORN_SECRET_MASTER_KEY` is generated independently; keep it unchanged and back it up separately from your data volume. Provider setup is available in the native UI: no LLM key is required merely to start the service, but AI runs need a configured provider and model.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| IronClaw | `nearaidev/ironclaw@sha256:8af44a5a534b6b0059e86cb02f32d1614794e677357b6a31666bc5b656e463a3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | HTTP port used by Railway routing. Keep 3000. |
| `IRONCLAW_REBORN_HOME` | /data/ironclaw-reborn | Persistent runtime home inside the /data volume. |
| `IRONCLAW_REBORN_PROFILE` | hosted-single-tenant-volume | Single-tenant persistent-volume profile. Keep this value for this layout. |
| `IRONCLAW_REBORN_SERVE_HOST` | 0.0.0.0 | Listen on all container interfaces for Railway HTTPS. |
| `IRONCLAW_REBORN_SERVE_PORT` | 3000 | Native HTTP listener port. Keep 3000. |
| `IRONCLAW_REBORN_WEBUI_TOKEN` | (secret) | Generated private access token. Use it in the native web UI when prompted. |
| `IRONCLAW_REBORN_WEBUI_USER_ID` | reborn-cli | Must match the default owner in the bundled profile: reborn-cli. |
| `IRONCLAW_REBORN_WORKSPACE_ROOT` | /data/ironclaw-reborn/workspace | Persistent workspace directory inside the /data volume. |
| `IRONCLAW_REBORN_SECRET_MASTER_KEY` | (secret) | Independent generated encryption secret. Keep stable and back up separately from the volume. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ironclaw-1)
