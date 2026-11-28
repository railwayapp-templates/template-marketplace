# Deploy Offset Abide on Railway

Free HIPAA Security Rule tool: requirements, risks, evidence, reports

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/offset-abide)

## About

Offset Abide is a free compliance tool for the HIPAA Security Rule and Breach Notification Rule, by Offset Security. It lists every requirement with plain-English guidance, and keeps your risks, assets, evidence, tasks, incidents and audits in one place, with PDF reports ready for an auditor or a client.

This template runs the official Offset Abide Docker image from GitHub. Railway gives it a web address with HTTPS, and a storage volume at /app/data keeps the database and uploaded evidence safe across restarts and redeploys. The two secret keys are made for you. After the first deploy, open the web address and create the first administrator account. Nothing else needs setting up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| offset-abide | `ghcr.io/offsetsecurity/offset-abide:latest` | Web service |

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

[View on Railway →](https://railway.com/deploy/offset-abide)
