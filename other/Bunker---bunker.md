# Deploy Bunker on Railway

Self-hosted internal apps anyone can build and IT can trust

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bunker)

## About

Bunker is a self-hosted platform for internal apps. Drop in HTML, a folder, a zip, Markdown, a CSV or Excel sheet, a notebook or a single React file and it becomes an app your team can open, with sign-in, roles and data rules handled for you. One small Go program, one data folder.

This template builds Bunker from its Dockerfile on GitHub and runs one service with a volume mounted at /data, where Bunker keeps its SQLite database and uploads. Railway generates a public domain, and Bunker detects it automatically, so there is nothing to configure. After the first deploy, open the domain, go to /setup and enter the BUNKER_SETUP_CODE from the service variables to create your admin account. Keep the service at one replica: SQLite lives on the volume, so Bunker runs as exactly one instance.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bunker | [kucukkanat/bunker](https://github.com/kucukkanat/bunker) (branch: master) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `BUNKER_RUN_UID` | 0 | User the container runs as. Keep 0: Railway volumes are owned by root. |
| `BUNKER_SETUP_CODE` | - | One-time code for the /setup page that creates your admin account. Generated for you. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Go, JavaScript, HTML, CSS, Astro, Shell, Bicep, PowerShell, Dockerfile, Makefile, TypeScript

[View on Railway →](https://railway.com/deploy/bunker)
