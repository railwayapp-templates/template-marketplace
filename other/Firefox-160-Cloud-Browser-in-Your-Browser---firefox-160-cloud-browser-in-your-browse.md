# Deploy Firefox 160 Cloud Browser in Your Browser on Railway

Mozilla Firefox streamed to a browser tab, with a login and saved profile.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firefox-160-cloud-browser-in-your-browse)

## About

Mozilla Firefox running on Railway and streamed into a tab of your own browser. It opens behind a generated password, and the Firefox profile (bookmarks, history, add-ons, saved logins, downloads) lives on a persistent volume, so it survives redeploys. The browser is Mozilla's own release build, unmodified.

A browser in a tab needs a display session, a streaming server, a login in front of it and storage for the profile. This community template builds on the linuxserver.io Selkies base image (Debian 13, labwc Wayland session) and installs the Firefox 160.0.1 release tarball from Mozilla's archive, checked against Mozilla's SHA-256 list. Selkies streams the screen and sound over one HTTPS WebSocket. Railway runs its own init as PID 1, which the image's s6-overlay init refuses, so a small start script brings up the image's services under s6 supervision instead. nginx asks for a login on every page except `/healthz`. `/config` (the home directory with the Firefox profile) is a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Browser | [baranberkay96/firefox-browser-railway](https://github.com/baranberkay96/firefox-browser-railway) (branch: main) (root: /services/browser) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone that web pages see, e.g. Europe/Istanbul. |
| `PORT` | 3000 | Port of the web server (nginx). The public domain and the healthcheck use it. 3001 and 8082 are used internally. |
| `TITLE` | Firefox | Browser tab title of the streaming page. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). Min 8 chars, 12+ recommended. Without a valid one the login stays locked. |
| `CUSTOM_USER` | (secret) | Browser login name (letters, digits, . _ @ -). Invalid names fall back to 'firefox'. |
| `FIREFOX_CLI` | - | Optional. Start page and/or Firefox flags, space-separated, e.g. 'https://example.com'. Applied after a redeploy. |
| `APT_PACKAGES` | - | Optional. Debian packages (space-separated) reinstalled in the background after every redeploy, e.g. 'fonts-noto-cjk'. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Tags:** firefox, browser, cloud-browser, remote-browser, selkies · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/firefox-160-cloud-browser-in-your-browse)
