# Deploy SFTPGo on Railway

Ship files anywhere: your own SFTP, WebDAV, and web file server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sftp-go)

## About

SFTPGo is a full-featured, actively maintained file transfer server: SFTP, HTTP/S, FTP/S, and WebDAV behind one WebAdmin, with a web client users can drag files into. It manages users, roles, quotas, and 2FA out of the box and stores everything in SQLite — no external database required.

Hosting SFTPGo takes one service and one volume. The WebAdmin, WebClient, and REST API all listen on port `8080`, with health at `/healthz`. On first visit the WebAdmin opens a setup wizard that creates the initial administrator; after that, every admin, user, and role lives in the SQLite database on the volume. The volume holds the database, SSH host keys, and user files, so a redeploy loses nothing. The web binding also rejects any Host header other than the public domain and the health-check host. SFTP on port `2022` is reachable from inside the project and can be exposed externally through an optional TCP proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| sftpgo | `drakkan/sftpgo:v2.7.6` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Required. The port Railway routes to and healthchecks; the web binding listens on 8080. |
| `SFTPGO_DATA_PROVIDER__USERS_BASE_DIR` | /var/lib/sftpgo/data | Required. Keeps user files inside the single volume, next to the database. |
| `SFTPGO_HTTPD__BINDINGS__0__SECURITY__ENABLED` | true | Required. Turns on Host-header validation for the web binding. |
| `SFTPGO_HTTPD__BINDINGS__0__SECURITY__ALLOWED_HOSTS` | - | Required. Only these hosts are accepted; add a custom domain here when you attach one. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/sftpgo`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/sftp-go)
