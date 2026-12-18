# Deploy RustFS on Railway

S3-compatible object storage with persistent data and a web console.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rustfs-1)

## About

RustFS is an open-source, S3-compatible object store written in Rust. This template deploys RustFS as a single service with generated access credentials, a persistent `/data` volume, a health check, and a Railway domain for the web console.

Use RustFS when an application needs an S3-compatible API under your control. The template keeps object data on a Railway volume and generates the access key and secret key at installation time.

The default public domain targets the RustFS console on port 9001. The S3 API listens on port 9000 and is available to services over Railway's private network. Exposing the S3 API publicly requires explicitly adding or changing a Railway domain to target port 9000.

This template is a single-node deployment. It does not provide distributed storage or high availability.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rustfs | `rustfs/rustfs:1.0.7` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9000 | Explicitly defined API port for Railway health-checks |
| `RUSTFS_ADDRESS` | - | Port on which RustFS exposes the API |
| `RUSTFS_ACCESS_KEY` | - | Console username and S3 Access Key ID |
| `RUSTFS_SECRET_KEY` | (secret) | Console password and S3 Secret Access key |
| `RUSTFS_CONSOLE_ENABLE` | true | Enable or disable console |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/rustfs-1)
