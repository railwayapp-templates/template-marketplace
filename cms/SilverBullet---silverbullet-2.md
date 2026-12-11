# Deploy SilverBullet on Railway

Deploy and host SilverBullet on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/silverbullet-2)

## About

[SilverBullet](https://silverbullet.md) is an open-source, Markdown-based personal knowledge base that runs in the browser. Every page is a plain .md file in a folder you own, with live-preview editing, wiki links and backlinks, tasks, templates, and an object index you can query like a database.

**This is the official SilverBullet template, maintained by the SilverBullet authors.**

This is the stable template: it runs the latest stable release of SilverBullet. If you want the newest code straight from main, use the SilverBullet (Edge) template instead.

**Important: finish the setup wizard right away**

Until you complete it, anyone who opens your URL could create the admin account. Open your domain as soon as the deploy is healthy.

Railway hosts SilverBullet as a single service, and your content lives on its persistent volume, so they survive restarts, redeploys, and upgrades.

The template tracks the latest stable release. Patch updates apply automatically during the maintenance window: all day Saturday and Sunday, and 02:00–06:00 UTC Tuesday to Friday. No updates on Mondays. Minor and major releases are staged for you to apply with one click in the service settings. Your notes live on the persistent volume, so upgrades never touch them — and redeploying the previous deployment rolls back.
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

**Category:** CMS

[View on Railway →](https://railway.com/deploy/silverbullet-2)
