# Deploy Calnode on Railway

Self-hosted Calendly alternative: booking pages, SQLite, one binary

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calnode-1)

## About

[Calnode](https://github.com/Calnode/calnode) is a lean, self-hosted scheduling tool, an alternative to Calendly and Cal.com. It is a single Go binary with an embedded admin UI, public booking pages and a SQLite database.

This template runs the official `ghcr.io/calnode/calnode:latest` image with a persistent volume at `/data` for the SQLite database. The public URL, the encryption key and the recovery secret are filled in for you. Open the URL, you are redirected to `/admin/`, and the first-run setup asks you to create the owner account, connect a calendar and add an event type. Keep the generated `CALNODE_ENCRYPTION_KEY` and `CALNODE_RECOVERY_SECRET` (service Variables) somewhere safe: losing them makes encrypted data unrecoverable. Email can be set up later in Settings, Email.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Calnode | `ghcr.io/calnode/calnode:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CALNODE_RECOVERY_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/calnode-1)
