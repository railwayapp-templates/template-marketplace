# Deploy FileBrowser on Railway

Web file browser with uploads, share links, previews and WebDAV

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filebrowser)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/filebrowser?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=filebrowser)

[FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser) is a self-hosted web file manager: upload, download, move and rename files and folders from any browser, search them instantly, preview images, videos, PDFs and documents, edit text files in place, and share files or folders through links with an optional password and expiry. It adds multiple users with per-folder permissions, WebDAV for desktop and phone clients, API tokens, and optional single sign-on. It is the actively maintained successor to the original File Browser project. This template runs FileBrowser Quantum 2.1.0 on Railway with a persistent volume and an admin account set up from your variables.

Deploy, wait for the green check, and open the Railway domain. Sign in as `admin` with the generated `FILEBROWSER_ADMIN_PASSWORD`, which is on the service's Variables tab.

**The password variable wins.** FileBrowser applies `FILEBROWSER_ADMIN_PASSWORD` to the admin account on every start. To change the admin password, change the variable and redeploy; a password changed only in the app's settings is replaced at the next restart. That also makes the variable your password reset.

**Your files live on the volume at `/data`:** uploads go to `/data/files`, and the user, share and settings database is `/data/database.sqlite`. Redeploys, restarts and upgrades keep them. Grow the volume in the service's settings when it fills up, and back it up with Railway's volume backups.

**More users:** add them in Settings > User Management, and choose which folders each one can see and change. Sign-up from the login page is off.

**WebDAV:** create an API token in Settings > API Tokens, then connect your client to `https://your-app.up.railway.app/dav/files/` with any username and the token as the password.

**Custom domain:** add it in Settings > Networking, then set `FILEBROWSER_EXTERNAL_URL=https://files.example.com` so share links use it, and redeploy.

**Your own config:** to use FileBrowser's full configuration (single sign-on, LDAP, OnlyOffice, more sources), put a `config.yaml` at `/data/config.yaml`. It then replaces this template's generated settings entirely; start from FileBrowser's documentation.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| filebrowser | [two-workspaces/filebrowser](https://github.com/two-workspaces/filebrowser) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port FileBrowser listens on. Do not change. |
| `FILEBROWSER_ADMIN_PASSWORD` | (secret) | Admin password, generated for you. It is applied on every start: change it here and redeploy to reset it. |
| `FILEBROWSER_ADMIN_USERNAME` | (secret) | Admin username. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/filebrowser)
