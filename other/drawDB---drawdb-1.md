# Deploy drawDB on Railway

Browser-based database diagram editor and SQL generator

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drawdb-1)

## About

[drawDB](https://github.com/drawdb-io/drawdb) is a free, in-browser database entity relationship (DBER) editor: draw tables and relations, then export SQL for MySQL, PostgreSQL, SQLite, MariaDB and SQL Server.

This template runs the official `ghcr.io/drawdb-io/drawdb:latest` image, a static build served by nginx. There is nothing to configure: open the public URL and start a diagram. Diagrams are stored in each visitor's browser (local storage), so nothing is kept on the server; export or save diagrams as files to keep them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| drawDB | `ghcr.io/drawdb-io/drawdb:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/drawdb-1)
