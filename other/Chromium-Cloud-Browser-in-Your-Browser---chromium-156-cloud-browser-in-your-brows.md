# Deploy Chromium Cloud Browser in Your Browser on Railway

Full Chromium browser streamed to a tab, with a login and a saved profile.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chromium-156-cloud-browser-in-your-brows)

## About

A full Chromium web browser that runs on Railway and streams into a tab of your own browser. It opens behind a generated password, and its profile (bookmarks, history, extensions, saved logins, downloads) lives on a persistent volume, so it survives redeploys. Chromium is the open-source browser that Google Chrome and Microsoft Edge are built on.

A browser in a tab needs a display session, a streaming server, a login in front of it and storage for the profile. This community template uses the linuxserver.io image `chromium` (pinned release `7b8e918f-ls63`, Chromium 156 from Debian 13), which streams the browser with Selkies over a single HTTPS WebSocket. Railway runs its own init as PID 1, which the image's s6-overlay init refuses to run under, so a small start script brings up the image's own services under s6 supervision instead. nginx asks for a login on every page except `/healthz`. `/config` (the home directory with the Chromium profile) is a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Browser | [baranberkay96/chromium-browser-railway](https://github.com/baranberkay96/chromium-browser-railway) (branch: main) (root: /services/browser) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone that web pages see, e.g. Europe/Istanbul. |
| `PORT` | 3000 | Port of the web server (nginx). The public domain and the healthcheck use it. 3001 and 8082 are used internally. |
| `TITLE` | Chromium | Browser tab title of the streaming page. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). Min 8 chars, 12+ recommended. Without a valid one the login stays locked. |
| `CHROME_CLI` | - | Optional. Start page and/or Chromium flags, space-separated, e.g. 'https://example.com --lang=de'. Applied after a redeploy. |
| `CUSTOM_USER` | (secret) | Browser login name (letters, digits, . _ @ -). Invalid names fall back to 'chromium'. |
| `APT_PACKAGES` | - | Optional. Debian packages (space-separated) reinstalled in the background after every redeploy, e.g. 'fonts-noto-cjk'. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Tags:** chromium, browser, cloud-browser, remote-browser, selkies · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/chromium-156-cloud-browser-in-your-brows)
