# Deploy Actual Budget 26.11 (Personal Finance, Sync Server) on Railway

Local-first envelope budgeting app with a password-protected sync server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/actual-budget-2611-personal-finance-sync)

## About

Actual Budget is an open-source, local-first personal finance app built around envelope (zero-based) budgeting. This template runs the official Actual sync server on Railway: it serves the web app, keeps your budgets in sync across browsers and devices, and is protected by a server password that is set before the server goes online.

Actual keeps a full copy of each budget in the browser and uses the sync server to store files and exchange changes between devices. Hosting it means one small Node.js service, a persistent volume for the SQLite files, HTTPS (browsers need a secure context for the app's storage) and a server password. A fresh Actual server asks the first visitor to choose that password, so an unprotected deploy can be claimed by anyone who finds the URL. This community template pins the official 26.11.0 image, mounts a Railway volume at `/data`, and sets the server password from a generated variable on a private loopback port before the public port opens. Login is limited to the password (or OpenID, if you configure it); header-based auth is turned off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Actual | [baranberkay96/actual-budget-railway](https://github.com/baranberkay96/actual-budget-railway) (branch: main) (root: /services/actual) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5006 | Port the sync server listens on; the public domain points here. |
| `ACTUAL_PASSWORD` | (secret) | Server password (8-128 chars), applied at every start: change it here, not in the app. |
| `ACTUAL_UPLOAD_FILE_SYNC_SIZE_LIMIT_MB` | 20 | Maximum size in MB of a budget file upload (raise for large budgets). |
| `ACTUAL_UPLOAD_SYNC_ENCRYPTED_FILE_SYNC_SIZE_LIMIT_MB` | 50 | Maximum size in MB of an end-to-end encrypted budget upload. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Tags:** actual-budget, budgeting, personal-finance, envelope-budgeting, ynab-alternative · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/actual-budget-2611-personal-finance-sync)
