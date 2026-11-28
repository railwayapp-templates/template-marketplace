# Deploy Calibre Web Automated on Railway

Self-hosted ebook library with auto-import, conversion and e-reader sync

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calibre-web-automated)

## About

Calibre Web Automated (CWA) is a self-hosted ebook server that pairs the Calibre-Web interface with automation from the full Calibre toolkit. Drop books into its ingest folder or upload them in the browser, and CWA converts them to your preferred format, fixes metadata and covers, and adds them to your library for reading anywhere.

Calibre Web Automated runs as a single container that bundles Calibre-Web, the Calibre command-line tools and several background services for ingesting, converting and cleaning up books. It expects three persistent folders: one for settings and its databases, one for the Calibre library, and one ingest folder that it watches for new files. Railway allows one volume per service, so this template mounts a single volume at /config and links the library and ingest folders into it. On first boot CWA creates an empty library automatically, and the admin password is set from a generated variable instead of the default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Calibre Web Automated | [sukrutnrvd/calibre-web-automated-railway](https://github.com/sukrutnrvd/calibre-web-automated-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Europe/Istanbul | Only change these if you know what you're doing |
| `PGID` | 1000 | Only change these if you know what you're doing |
| `PUID` | 1000 | Only change these if you know what you're doing |
| `ADMIN_PASSWORD` | (secret) | Only change these if you know what you're doing |
| `HARDCOVER_TOKEN` | (secret) | Hardcover API Key required for Hardcover as a Metadata Provider, get one here: https://docs.hardcover.app/api/getting-started/ |
| `CWA_PORT_OVERRIDE` | 8083 | Sets the listening port for the application. Defaults to 8083. |
| `NETWORK_SHARE_MODE` | false | If your library is on a network share (e.g., NFS/SMB), disables WAL and chown to reduce locking/permission issues, and switches file watching to polling (more reliable on network mounts) instead of inotify. Accepts: true/false (default: false) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/calibre-web-automated)
