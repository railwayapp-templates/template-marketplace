# Deploy Traduora on Railway

Traduora | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/traduora)

## About

Ever® Traduora is an open-source translation and localization management platform (4,000+ ★) built for software engineering and product teams to translate applications, websites, and mobile apps collaboratively.

This 1-click verified template provisions Ever® Traduora on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to safeguard user data and translations across platform deployments, and automatic SSL edge termination.

This deployment stack provisions an isolated Node.js application container with automated health probes and dedicated persistent storage:

- **Translation Management Platform (`traduora`):** Complete web UI and REST API for managing translation keys, multi-language terms, team permissions, and project locales.
- **Embedded Fast Relational Storage:** Pre-configured with high-performance `better-sqlite3` embedded storage, eliminating external database management overhead while delivering instant query speeds.
- **Persistent Volume Mount:** Attached dedicated disk mounted at `/app/api/data` to ensure all projects, user accounts, and translation revisions persist permanently.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| traduora | `everco/ever-traduora:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `TR_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/api/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/traduora)
