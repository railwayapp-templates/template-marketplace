# Deploy Dufs on Railway

Password-protected file server with upload, search and WebDAV

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dufs-1)

## About

[Dufs](https://github.com/sigoden/dufs) is a small, fast file server written in Rust. It serves a directory over HTTP with a web UI for browsing, uploading, deleting and searching files, supports folder download as zip, and speaks WebDAV.

This template runs the official `sigoden/dufs:latest` image on port 5000, serving `/data` from a persistent volume. It is not open to the public: the template generates a random password and creates an account named `admin` with full read/write access, and anonymous visitors get nothing. Find the password in the service Variables tab (`DUFS_PASSWORD`), then open the URL and sign in as `admin`. The server also answers `/__dufs__/health` without a login for health checks.

To add more accounts or make folders public, edit the `DUFS_AUTH` variable (rule syntax: `user:pass@/path:rw|@/public`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dufs | `sigoden/dufs:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DUFS_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/dufs-1)
