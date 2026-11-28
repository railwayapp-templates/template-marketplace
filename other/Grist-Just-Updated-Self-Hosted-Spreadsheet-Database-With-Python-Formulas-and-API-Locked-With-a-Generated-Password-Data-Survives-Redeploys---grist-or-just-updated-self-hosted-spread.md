# Deploy Grist | (Just Updated) Self-Hosted Spreadsheet Database With Python Formulas and API, Locked With a Generated Password, Data Survives Redeploys on Railway

Grist self-hosted spreadsheet database, Python formulas, REST API, locked

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grist-or-just-updated-self-hosted-spread)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the whole app sits behind a generated password, Railway's port is bound, the Python formula sandbox is enabled and the data volume is mounted. Grist is an open-source relational spreadsheet: tables with typed columns, linked records, Python formulas and a REST API, so an agent can create a document, add a table and read computed values back with plain HTTP requests.

This template runs one service, **grist** (the web app and its REST API on one public domain) with a volume at `/persist` that holds the document files and the home database, so a redeploy loses nothing.

**Locked down from boot.** grist-core has no password login: a stock container either needs an external identity provider or, in its default mode, makes everyone who reaches the site the owner. This template puts an nginx gateway in front of Grist: every path except `/health` requires HTTP Basic auth with user `admin` and the password in `GRIST_PASSWORD`, a 32-character value generated per deploy, and the gateway tells Grist who the caller is with a header it overwrites on every request, so a caller cannot choose an identity. The wrapper refuses to start without a password of at least 16 alphanumeric characters. Grist itself listens on loopback only. Formulas run in Grist's pyodide sandbox, because the default gVisor sandbox needs privileges Railway does not grant. Upstream is Grist v1.7.22.

**Using it.** Open `https://YOUR_DOMAIN`, sign in as `admin` with `GRIST_PASSWORD` (a browser prompts for it), and create documents. Hand the password only to people who should have access.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `grist` service; the REST API is under `/api`)
- Private URL: `http://grist.railway.internal:8080`
- Credentials: the variable `GRIST_PASSWORD` on the `grist` service; the user name is always `admin`
- Auth: HTTP Basic, `curl -u "admin:$GRIST_PASSWORD"`. Without credentials, or with a wrong password, every path except `/health` answers `401`. `GET /api/orgs` lists the site (use its `id`), `POST /api/orgs/ID/workspaces` creates a workspace, `POST /api/workspaces/ID/docs` a document, `POST /api/docs/ID/tables` and `/api/docs/ID/tables/TABLE/records` fill it.
- Health: `GET /health` returns 200 (no credentials needed)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| grist | `ghcr.io/bon5co/grist-railway:1.7.22@sha256:93a11b2097aad9fdf547e51fd5d0ac2c95b1686520014795d2c28981060181df` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `GRIST_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/persist`

**Category:** Other

[View on Railway →](https://railway.com/deploy/grist-or-just-updated-self-hosted-spread)
