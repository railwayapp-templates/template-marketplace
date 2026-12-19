# Deploy SilverBullet — Markdown Knowledge Base & Team Wiki on Railway

Markdown knowledge base & team wiki. Official template, stable releases.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/silverbullet-stable)

## About

[SilverBullet](https://silverbullet.md) is an open-source, Markdown-based personal knowledge base that runs in the browser. Every page is a plain .md file in a folder you own, with live-preview editing, wiki links and backlinks, tasks, templates, and an object index you can query like a database.

**This is the official SilverBullet template, maintained by the SilverBullet authors.**

This is the stable template: it runs the latest stable release of SilverBullet. If you want the newest features as they land, use the SilverBullet Edge template instead.

**Important: finish the setup wizard right away**

Until you complete it, anyone who opens your URL could create the admin account. Open your domain as soon as the deploy is healthy.

Railway hosts SilverBullet as a single service, and your content lives on its persistent volume, so they survive restarts, redeploys, and upgrades.

New stable releases arrive as image updates. The template redeploys automatically when the image changes, during the nightly maintenance window. Your notes live on the persistent volume, so upgrades never touch them.

Run exactly one replica. SilverBullet does not support replication.

To save on quiet hours, enable serverless in the service settings — the service then sleeps when no client is connected and wakes on the next request (first load after sleep may need one retry).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| silverbullet | `ghcr.io/silverbulletmd/silverbullet:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the SilverBullet web server listens on. |
| `SB_FOLDER` | /data/silverbullet | Folder inside the volume where SilverBullet stores its space (notes). |

## Configuration

- **Healthcheck:** `/.instance`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/silverbullet-stable)
