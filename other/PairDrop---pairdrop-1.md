# Deploy PairDrop on Railway

Send files and text between devices in the browser, AirDrop style

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pairdrop-1)

## About

[PairDrop](https://github.com/schlagmichdoch/PairDrop) lets devices on the same network share files and messages directly in the browser, peer to peer.

This template runs the official `ghcr.io/schlagmichdoch/pairdrop` image. It is stateless: open the URL on two devices and they appear to each other. Transfers between different networks may need your own TURN server (see the PairDrop docs).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PairDrop | `ghcr.io/schlagmichdoch/pairdrop:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/pairdrop-1)
