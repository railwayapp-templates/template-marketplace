# Deploy Cloudreve on Railway

Self-hosted file manager and cloud storage with sharing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cloudreve-4)

## About

[Cloudreve](https://github.com/cloudreve/cloudreve) is a self-hosted file management and sharing system with a clean web UI, multiple storage backends, previews, and share links.

This template runs the official `cloudreve/cloudreve:latest` image on port 5212 with its built-in SQLite database and a persistent volume at `/cloudreve/data` for the database, config and uploaded files. On first visit, register an account: the first registered account becomes the administrator, so open the URL right after the deploy finishes and create yours before anyone else does.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Cloudreve | `cloudreve/cloudreve:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/cloudreve/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/cloudreve-4)
