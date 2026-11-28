# Deploy Harness Open Source on Railway

Code hosting, CI pipelines and artifact registries in one platform

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/harness-open-source)

## About

[Harness Open Source](https://github.com/harness/harness) (formerly Gitness) is a developer platform that combines Git code hosting, CI pipelines, development environments and artifact registries.

This template runs the official `harness/harness:latest` image on port 3000 with a persistent volume at `/data`, which holds the SQLite database and your Git repositories. The public URL is passed to Harness as its base URL so clone links are correct. On first visit, register a user in the web UI. Pipelines that need the Docker socket are not available on Railway, so use it mainly for code hosting and registries.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Harness | `harness/harness:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/harness-open-source)
