# Deploy Memos on Railway

Self-hosted note-taking tool for quick, private notes and memos

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/memos-3)

## About

[Memos](https://github.com/usememos/memos) is a self-hosted, open-source note-taking service for capturing short notes, ideas and snippets in Markdown, with a timeline view and tags.

This template runs the official `neosmemo/memos:stable` image with a persistent volume at `/var/opt/memos`, so your notes and the built-in SQLite database survive redeploys. On first visit, create the first account; it becomes the host (admin) of the instance.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Memos | `neosmemo/memos:stable` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/opt/memos`

**Category:** Other

[View on Railway →](https://railway.com/deploy/memos-3)
