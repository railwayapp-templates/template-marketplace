# Deploy FileBrowser Quantum on Railway

Web file manager with sharing, search and previews, behind a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filebrowser-quantu-1)

## About

[FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser) is a web file manager: browse, upload, preview, search and share files from any browser, with users, permissions and share links.

This template runs the official `gtstef/filebrowser:latest` image on port 80 with a persistent volume at `/home/filebrowser/data`. It holds the database, the config file and a `files` folder, which is the root of the file manager. The template generates a random admin password, so the default `admin`/`admin` login does not exist: sign in as `admin` with the value of `FILEBROWSER_ADMIN_PASSWORD` from the service Variables tab, then change it or add users in the settings. Public sign-up is turned off.

The starter config is written to the volume once; edit `/home/filebrowser/data/config.yaml` afterwards to change sources or authentication.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FileBrowser | `gtstef/filebrowser:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `FILEBROWSER_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'mkdir -p /home/filebrowser/data/files && [ -f /home/filebrowser/data/config.yaml ] || printf "http:\n  port: 80\nserver:\n  sources:\n    - path: /home/filebrowser/data/files\nauth:\n  methods:\n    password:\n      enabled: true\n      signup: false\n" > /home/filebrowser/data/config.yaml; exec ./filebrowser'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/filebrowser/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/filebrowser-quantu-1)
