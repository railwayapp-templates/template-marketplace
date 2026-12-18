# Deploy Open Notebook on Railway

Deploy and Host Open Notebook, a self-hosted NotebookLM alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-notebook-4)

## About

Open Notebook is an open-source, self-hosted alternative to Google NotebookLM. You collect sources (PDFs, web pages, YouTube links, text), chat with them, write notes and generate podcasts using the AI provider you choose. This is an unofficial template that deploys the official image (v1.16.0, MIT licence); it is not affiliated with Open Notebook or SurrealDB.

This template runs two services:

- **open-notebook**: the web UI and API behind one public HTTPS domain (port 8502), with a persistent volume at `/app/data`. A login password is generated at deploy time, and every API call needs it from the first request. Find it in the open-notebook variables as `OPEN_NOTEBOOK_PASSWORD`. There is no username.
- **surrealdb**: SurrealDB 2.7.0, reachable only on Railway's private network, with its own volume at `/mydata`. Its root password is generated and shared with the app automatically.

A second generated value, `OPEN_NOTEBOOK_ENCRYPTION_KEY`, encrypts the AI provider keys you save in the app. No AI provider key is included. Add yours in the app under Settings, then Models.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| surrealdb | `surrealdb/surrealdb:v2.7.0` | Database |
| open-notebook | `lfnovo/open_notebook:1.16.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SURREAL_BIND` | surrealdb | [::]:8000 | SurrealDB listen address (dual-stack IPv4 and IPv6, port 8000). |
| `SURREAL_PASS` | surrealdb | - | SurrealDB root password. Auto-generated and shared between the two services. |
| `SURREAL_PATH` | surrealdb | rocksdb:/mydata/mydatabase.db | SurrealDB storage path on the volume. |
| `SURREAL_USER` | surrealdb | (secret) | SurrealDB root login name, shared with the open-notebook service. |
| `PORT` | open-notebook | 8502 | Port the web UI listens on (8502). Railway's domain and healthcheck use it. |
| `API_URL` | open-notebook | - | Public HTTPS address of this instance as the browser sees it (no /api suffix). |
| `SURREAL_URL` | open-notebook | - | SurrealDB WebSocket address on the private network (built from the surrealdb service). |
| `CORS_ORIGINS` | open-notebook | - | Origins allowed to call the API. Set to this instance's public URL. |
| `SURREAL_USER` | open-notebook | (secret) | SurrealDB root login name, taken from the surrealdb service. |
| `SURREAL_DATABASE` | open-notebook | open_notebook | SurrealDB database used by Open Notebook. Keep it set. |
| `SURREAL_PASSWORD` | open-notebook | (secret) | SurrealDB root password. Auto-generated on the surrealdb service and shared here. |
| `SURREAL_NAMESPACE` | open-notebook | open_notebook | SurrealDB namespace used by Open Notebook. Keep it set. |
| `FRONTEND_BIND_HOST` | open-notebook | :: | :: = listen on IPv4 and IPv6 (needed for Railway private networking). |
| `OPEN_NOTEBOOK_PASSWORD` | open-notebook | (secret) | Auto-generated password for the web UI and API. Change it by editing this variable. |
| `OPEN_NOTEBOOK_ENCRYPTION_KEY` | open-notebook | - | Auto-generated key that encrypts the AI provider keys you save. Never change it after saving keys. |

## Configuration

- **Start command:** `/surreal start`
- **Volume:** `/mydata`
- **Healthcheck:** `/api/config`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-notebook-4)
