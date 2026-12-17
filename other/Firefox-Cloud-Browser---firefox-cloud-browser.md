# Deploy Firefox Cloud Browser on Railway

Full Firefox browser in your browser, with login and saved profile

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firefox-cloud-browser)

## About

Firefox Cloud Browser gives you a full Firefox desktop browser that runs on Railway and streams to any web browser. Open your Railway URL, log in, and browse from a laptop, tablet or phone, with your bookmarks, logins and extensions kept between sessions.

This template runs linuxserver.io's Firefox image, which streams the browser to you over the web with Selkies. It is protected by a login prompt, and Firefox's profile (bookmarks, history, saved logins, extensions and downloads) is kept on a volume, so it survives restarts and redeploys. A public HTTPS URL is generated automatically. The first deploy takes a few minutes, because the image is large.

After deploying:

1. Open the public URL of the Firefox service.
2. Log in as `admin` (the `CUSTOM_USER` variable) with the password in the `PASSWORD` variable.
3. Use Firefox as usual. The side panel of the stream has settings for clipboard, keyboard, audio and video quality.

Anyone with the password can use the browser and everything saved in it, so keep the password private. You can change `CUSTOM_USER`, `PASSWORD` and `TZ` at any time and redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Firefox | `linuxserver/firefox:1162.0build1-1xtradeb1.2404.1-ls143` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Timezone of the browser (for example Europe/Rome). |
| `PORT` | 3000 | Port of the web interface. Leave as is. |
| `TITLE` | Firefox | Title of the browser tab. |
| `PASSWORD` | (secret) | Password for the login prompt. Anyone with it can use the browser. |
| `CUSTOM_USER` | (secret) | Username for the login prompt. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/firefox-cloud-browser)
