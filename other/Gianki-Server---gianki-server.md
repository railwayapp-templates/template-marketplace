# Deploy Gianki Server on Railway

Run Gianki Team Chat on railway.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gianki-server)

## About

Gianki is private team chat on a server of your own: channels, direct messages, threads, reactions, file sharing and search, with native apps for Mac, iPhone, iPad and Android and a web app. One deployment serves one team, and its messages stay in that deployment's volume and nowhere else.

Gianki Server is a single container with a single volume. The server holds accounts and settings in SQLite and messages in files beside it, all in the volume
  at `/data`, so there is no separate database or cache to run. Railway provides the HTTPS address the apps connect to. The first start creates your team and
  its first administrator; after that you invite people from the browser-based admin console. Hosting it means keeping the volume large enough for your team's
  uploads, using the volume's backups, and deploying a newer image when one is published. A redeployment is a short interruption, and the apps reconnect on
  their own.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gianki-server | `ghcr.io/agentbillo/gianki-server:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | port server will listen on |
| `GIANKI_TEAM_NAME` | - | Team name displayed to your users |
| `GIANKI_ADMIN_PASSWORD` | (secret) | The password for your admin user. Username is 'admin' |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/gianki-server)
