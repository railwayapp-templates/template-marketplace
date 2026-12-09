# Deploy WeKan on Railway

WeKan — open-source kanban board, a self-hosted Trello alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wekan-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/wekan-2?utm_campaign=wekan)

![WeKan board views](https://raw.githubusercontent.com/INAPP-Mobile/wekan/main/assets/wekan-board-views.png)

WeKan is the open-source kanban board — a self-hosted Trello alternative. This template ships WeKan v13.36 (MIT) pinned by digest as a single service with its database built in, so the deploy form has zero fields: register the first account and it becomes the admin.

One click deploys a single WeKan service with a persistent volume at `/data`. The bundled FerretDB v1 (SQLite) database runs inside the same container — no separate database service to wire up, and boards, cards, attachments, and the database all survive redeploys on the one volume. Railway's injected `PORT` is honored on every boot, and the public URL is derived from the live domain.

What gets deployed:

- **wekan** — WeKan v13.36 (Meteor) with bundled FerretDB v1 (SQLite), volume `/data`
- **Admin account** — the first account registered in the UI becomes the admin; signup needs no SMTP

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wekan | [INAPP-Mobile/wekan](https://github.com/INAPP-Mobile/wekan) | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/wekan-2)
