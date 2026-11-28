# Deploy PicoShare on Railway

A minimalist, easy-to-host service for sharing images and other files

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/1K5sEZ)

## About

PicoShare is a minimalist service for sharing files. Upload a file and get a direct link anyone can open, with no ads or sign-ups, no file type or size restrictions, and no resizing or re-encoding.

[![PicoShare demo](https://raw.githubusercontent.com/mtlynch/picoshare/master/docs/readme-assets/demo.gif)](https://raw.githubusercontent.com/mtlynch/picoshare/master/docs/readme-assets/demo-full.gif)

This template runs the official `mtlynch/picoshare` image. Files live on a volume at `/data`, so they survive redeploys; give the volume enough space for what you plan to share.

After deploying, log in with the passphrase in the `PS_SHARED_SECRET` variable. It is generated for you at deploy time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| picoshare | `mtlynch/picoshare` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4001 | TCP port on which to listen for HTTP connections (defaults to 4001). |
| `PS_SHARED_SECRET` | (secret) | Specifies a passphrase for the admin user to log in to PicoShare. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/1K5sEZ)
