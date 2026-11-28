# Deploy JuggleIM on Railway

Self-hosted IM server with WebSocket, REST API and console

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-juggleim-chat-server)

## About

This template deploys JuggleIM, an Apache-2.0 self-hosted instant-messaging server, as a juggleim service behind one public HTTPS domain with a bundled MySQL database.

Running JuggleIM on Railway means the chat server, its admin console and its message store all live in your own Railway project, so you keep ownership of the users, groups, messages and app keys it holds.

This is independent community packaging of juggleim/im-server at commit c01fa24. It is not affiliated with or endorsed by JuggleIM.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| juggleim | `ghcr.io/onepush-dev/juggleim:c01fa24` | Web service |
| mysql | `mysql:8.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQL_HOST` | juggleim | - | Private hostname of the bundled MySQL service |
| `MYSQL_PASSWORD` | juggleim | (secret) | MySQL root password, referenced from the mysql service |
| `JUGGLEIM_ADMIN_SECRET` | juggleim | (secret) | Generated key that signs admin console sessions |
| `JUGGLEIM_PUBLIC_DOMAIN` | juggleim | - | Public domain handed to client SDKs as the WSS connect address |
| `JUGGLEIM_ADMIN_PASSWORD` | juggleim | (secret) | Generated password for the admin console user 'admin' |
| `MYSQL_ROOT_PASSWORD` | mysql | (secret) | Generated MySQL root password |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-juggleim-chat-server)
