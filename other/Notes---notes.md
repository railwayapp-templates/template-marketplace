# Deploy Notes on Railway

Open-source Smartisan-style notes app with PNG export

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/notes)

## About

[Notes](https://github.com/zhaoolee/notes) is an open-source web notes app in the style of Smartisan Notes, with multiple notes, images, multi-device sync and PNG export.

This template runs the official `zhaoolee/notes:latest` image with a persistent volume at `/app/storage` (images and accounts). Login is required: the superadmin username and password are the generated `SUPERADMIN` and `SUPERADMINPASSWORD` variables on the service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Notes | `zhaoolee/notes:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `REQUIRE_LOGIN` | (secret) |
| `SESSION_SECRET` | (secret) |
| `SUPERADMINPASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/notes)
