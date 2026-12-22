# Deploy Zomello on Railway

Self-hosted kanban boards for a family or team, with live updates and chat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zomello)

## About

Zomello is a free, open source kanban planner. Zomello Server lets a family or small team share boards on a server of their own, with an account for each person, live updates, board chat, and board, list, calendar, timeline and chart views. It works in the browser and with the Zomello apps.

Zomello Server is one small container. It includes the web app and keeps everything in a SQLite database, so there's no separate database to run. This template adds a volume for your boards, attached files and daily database backups, and gives the server an https address, which the phone apps need.

When it has deployed, open the service's Deploy Logs and find the line that starts "First run". Open the link on that line to create the admin account. The link has a one-time setup code, so nobody else can claim your server first. Then add people from the Admin page.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Zomello | `ghcr.io/zombeatz/zomello-server:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7311 | The port Zomello Server listens on. Railway uses it for the health check. Leave as is. |
| `ZOMELLO_PUBLIC_URL` | - | Your server's address. Change it if you add your own domain. |
| `ZOMELLO_MAX_UPLOAD_MB` | 25 | The largest file someone can attach, in MB. Raise it if your volume has room. |

## Configuration

- **Healthcheck:** `/api/session`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/zomello)
