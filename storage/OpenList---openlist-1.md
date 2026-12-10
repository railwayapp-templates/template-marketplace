# Deploy OpenList on Railway

Deploy and Host OpenList on Railway — file manager with WebDAV

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openlist-1)

## About

OpenList is a self-hosted file list and file manager: one web interface in front of local disk, S3 buckets, SFTP and SMB shares, WebDAV servers, and dozens of cloud drives. It is the community-run AGPL-3.0 fork of AList, actively developed after AList's mid-2025 sale. One-click deploy creates a single OpenList service with a persistent volume and no companion database: users, storages, and settings live in an embedded SQLite file on the volume. After deploy, sign in as `admin` with the generated password from your project's variables; the `Files` Local storage is pre-created on the volume, so the first upload works with no storage setup. The built-in `guest` account ships disabled, so anonymous visitors see nothing.

Hosting OpenList on Railway keeps your files on your own volume and your own storage accounts instead of a third-party file host. The deployment is a single always-on Go service: the wrapper maps Railway's injected `PORT` onto OpenList's HTTP port on every boot, runs as root so the root-owned Railway volume is writable (the stock image refuses to start otherwise — the reason both existing marketplace OpenList templates sit at 0% health), seeds the `admin` account exactly once per volume from the generated password, and pre-creates the `Files` storage. The only deploy-form field is the generated admin password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openlist | [INAPP-Mobile/openlist](https://github.com/INAPP-Mobile/openlist) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/openlist/data`

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/openlist-1)
