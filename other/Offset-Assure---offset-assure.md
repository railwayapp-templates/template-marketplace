# Deploy Offset Assure on Railway

Free ISO 27001 compliance tool: controls, risks, evidence, audits

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/offset-assure)

## About

Offset Align is a free compliance tool for the NIST Cybersecurity Framework 2.0, by Offset Security. It covers all six functions and 106 subcategories, with current and target profiles, tiers, and your risks, assets, evidence, tasks and audits in one place, plus PDF reports for your board or auditor.

This template runs the official Offset Align Docker image from GitHub. Railway gives it a web address with HTTPS, and a storage volume at /app/data keeps the database and uploaded evidence safe across restarts and redeploys. The two secret keys are made for you. After the first deploy, open the web address and create the first administrator account. Nothing else needs setting up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| offset-assure | `ghcr.io/offsetsecurity/offset-assure:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the app listens on inside the container. Leave as 8080. |
| `BACKUP_DIR` | /app/data/backups | Folder for backups, on the volume. Leave as is. |
| `PUBLIC_URL` | - | Your site's web address, filled in by Railway. Leave as is. |
| `LOG_TO_FILE` | false | Logs go to Railway's log view, not files. Leave as false. |
| `TRUST_PROXY` | uniquelocal | Trusts Railway's web proxy for visitor addresses. Leave as is. |
| `EVIDENCE_DIR` | /app/data/evidence | Folder for uploaded evidence, on the volume. Leave as is. |
| `INSTALL_KIND` | none | Turns off the built-in updater; Railway handles updates. Leave as none. |
| `FIELD_ENC_KEY` | - | Random key that encrypts saved passwords. Made for you; keep it secret. |
| `SESSION_SECRET` | (secret) | Random key that signs sign-in sessions. Made for you; keep it secret. |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/offset-assure)
