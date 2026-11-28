# Deploy MySQL Workbench in your browser on Railway

MySQL Workbench in the cloud, manage databases from any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mysql-workbench-in-your-browser)

## About

MySQL Workbench running in the cloud and streamed to any browser. Design schemas, run queries and administer MySQL databases from any computer, with your saved connections kept on a volume. It also reaches databases on Railway's private network.

The template runs the open source LinuxServer.io image `mysql-workbench:latest` as one Railway service. MySQL Workbench runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your connections, scripts and settings survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL Workbench | `linuxserver/mysql-workbench:latest` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the browser, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the browser runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the browser. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the browser runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the browser. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the browser. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mysql-workbench-in-your-browser)
