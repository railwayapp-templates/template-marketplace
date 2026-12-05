# Deploy Dufs File Server on Railway

Dufs: self-hosted file server with WebDAV, uploads, search and login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/file-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/file-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=file-server)

[Dufs](https://github.com/sigoden/dufs) is a small, fast file server written in Rust. Open it in a browser to upload files and whole folders by drag and drop, download any folder as a zip, search, create and edit text files, and move or delete things. It also speaks WebDAV, so you can mount it as a network drive on Windows, macOS, Linux, iOS and Android, and it works from `curl` with plain HTTP. This template runs dufs 0.47.0 on Railway with a persistent volume and a login, so your files survive redeploys and nobody else can change them.

Deploy, wait for the green check, and open the Railway domain. Log in with `USERNAME` (default `admin`) and the generated `PASSWORD`, both on the service's Variables tab.

**Everything you upload lives on the volume at `/data`.** Redeploys, restarts and dufs upgrades keep it. The volume's size depends on your Railway plan, and you can grow it in the service's settings.

**Change the password** by editing `PASSWORD` on the Variables tab; Railway restarts the service with it. Any characters work.

**Share files publicly:** set `PUBLIC_READ=true`. Anyone with the link can then browse and download, while only your account can upload, edit or delete.

**Mount it as a drive (WebDAV):** use your Railway domain as the server address, `https://your-app.up.railway.app`, with the same username and password.
- **macOS Finder:** Go → Connect to Server.
- **Windows:** Map network drive → "Connect to a Web site…", or `net use Z: https://your-app.up.railway.app /user:admin`.
- **Linux:** `davs://your-app.up.railway.app` in Files, or rclone with `type = webdav`.
- **Phones:** any WebDAV client, such as the Files app's server option on iOS or Solid Explorer on Android.

**From scripts:**

```sh
curl -u admin:PASSWORD -T report.pdf https://your-app.up.railway.app/reports/report.pdf   # upload
curl -u admin:PASSWORD -O https://your-app.up.railway.app/reports/report.pdf             # download
curl -u admin:PASSWORD "https://your-app.up.railway.app/reports?zip" -o reports.zip      # folder as zip
curl -u admin:PASSWORD "https://your-app.up.railway.app/?q=report"                       # search
curl -u admin:PASSWORD -X DELETE https://your-app.up.railway.app/reports/report.pdf      # delete
```

Large uploads and downloads can be resumed.

**More options:** dufs reads any `DUFS_*` variable. For example, `DUFS_ENABLE_CORS=true` lets web apps on other domains fetch files, `DUFS_RENDER_TRY_INDEX=true` serves `index.html` in folders that have one, so it works as a static website host, and `DUFS_HIDDEN=*.tmp,.git` hides names from listings. To write dufs's own access rules yourself, such as several accounts or per-folder permissions, set `DUFS_AUTH`, e.g. `admin:secret@/:rw|guest:guest@/public`. It replaces `USERNAME`, `PASSWORD` and `PUBLIC_READ`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dufs | [two-workspaces/dufs](https://github.com/two-workspaces/dufs) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5000 | Port dufs listens on. Do not change. |
| `PASSWORD` | (secret) | Password for USERNAME, generated for you. Change it here at any time; it applies on the next restart. |
| `USERNAME` | (secret) | Login name for the file server (read and write). |
| `PUBLIC_READ` | false | Optional. `true` lets anyone browse and download without logging in; only USERNAME can upload, edit or delete. |

## Configuration

- **Healthcheck:** `/__dufs__/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/file-server)
