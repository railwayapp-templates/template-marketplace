# Deploy ConvertX on Railway

Self-hosted file converter for 1000+ formats: images, video, documents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/convertx-2)

## About

[ConvertX](https://github.com/C4illin/ConvertX) is a self-hosted online file converter. It supports more than a thousand formats across images, audio, video, documents and ebooks, using tools such as FFmpeg, ImageMagick, Pandoc and LibreOffice under the hood.

This template runs the official `ghcr.io/c4illin/convertx` image with a persistent volume at `/app/data` for the user database and converted files. A `JWT_SECRET` is generated for you. Account registration is closed by default, so open the deployed URL right after the deploy and create the first account yourself: on a fresh instance the first visitor can register it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ConvertX | `ghcr.io/c4illin/convertx:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/convertx-2)
