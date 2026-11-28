# Deploy AList on Railway

File list program that mounts many storage providers in one web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/alist-1)

## About

[AList](https://github.com/AlistGo/alist) is a file list program that shows files from many storage providers (local disk, S3, WebDAV, cloud drives) in one web interface.

This template runs the official `xhofe/alist:latest` image with a persistent volume at `/opt/alist/data`, so the configuration and database survive redeploys. On first start AList generates a random admin password and prints it to the deploy logs (search for `initial password`). Open the public URL, sign in as `admin` with that password, change it, then add storages.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AList | `xhofe/alist:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/alist/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/alist-1)
