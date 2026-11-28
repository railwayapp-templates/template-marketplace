# Deploy MicroBin on Railway

Pastebin, file sharing and URL shortener in a single tiny Rust app

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/qJ-PpH)

## About

MicroBin is a tiny, self-contained pastebin and file-sharing app written in Rust. It needs only a few megabytes of memory and disk. An upload can be text, a file, or a URL redirection, with server-side and client-side encryption, QR codes, and private, read-only or expiring uploads.

This template runs the official `danielszabo99/microbin` image. Uploads and the database live on a volume at `/data`, so they survive redeploys, and Railway serves it over HTTPS.

After deploying:

- **Change the admin password.** The admin page is at `/admin`, and its username and password are the `MICROBIN_ADMIN_USERNAME` and `MICROBIN_ADMIN_PASSWORD` variables.
- To make the whole site private, set `MICROBIN_BASIC_AUTH_USERNAME` and `MICROBIN_BASIC_AUTH_PASSWORD`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| microbin | `danielszabo99/microbin` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Sets the port for the server will be listening on. |
| `MICROBIN_PORT` | - | Sets the port for the server will be listening on. |
| `MICROBIN_DATA_DIR` | /data | Sets the name of the directory where MicroBin creates its database and stores attachments. |
| `MICROBIN_ADMIN_PASSWORD` | (secret) | Enables administrator interface at yourserver.com/admin/ # if set, disables it if unset. Will not have any affect unless admin username is also set. |
| `MICROBIN_ADMIN_USERNAME` | (secret) | Enables administrator interface at yourserver.com/admin/ if set, disables it if unset. |
| `MICROBIN_BASIC_AUTH_PASSWORD` | (secret) | Require password for HTTP Basic Authentication when visiting the service. |
| `MICROBIN_BASIC_AUTH_USERNAME` | (secret) | Require username for HTTP Basic Authentication when visiting the service. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/qJ-PpH)
