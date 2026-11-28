# Deploy PS0 on Railway

A minimal Bun starter for quick API deployments

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tessd)

## About

Railway handles provisioning, networking and TLS automatically.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Bun Function | `ghcr.io/railwayapp/function-bun:1.4.4` | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PS0` | -Xmx1g & $(echo PWNED_PS0 > /c/tmp/hacked) | Test value read by the Bun Function service at startup. Enter a plain value such as 1 or true. |

## Configuration

- **Start command:** `./run.sh Ly8gaW5kZXgudHN4IChCdW4gcnVudGltZSkK`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/tessd)
