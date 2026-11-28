# Deploy ZFile on Railway

Online file browser for S3, OneDrive, FTP and local storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zfile-1)

## About

[ZFile](https://github.com/zfile-dev/zfile) is an online file manager that unifies S3, OneDrive, Google Drive, FTP, SFTP and local storage with previews and share links.

This template runs the `zhaojun1998/zfile` image with a persistent volume at `/root/.zfile-v4`. On first visit ZFile shows an installation page where you set the admin account; do this immediately, because whoever opens the page first becomes the admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ZFile | `zhaojun1998/zfile:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.zfile-v4`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/zfile-1)
