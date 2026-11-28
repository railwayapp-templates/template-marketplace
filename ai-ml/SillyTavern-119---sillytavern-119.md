# Deploy SillyTavern 1.19 on Railway

SillyTavern 1.19 for LLM chat: password on, data and extensions on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sillytavern-119)

## About

SillyTavern is a popular open-source chat and roleplay frontend for large language models. It connects to OpenAI, Claude, Gemini, OpenRouter, KoboldCpp, Ollama, text-generation-webui and many other backends, and adds character cards, group chats, lorebooks (world info), prompt presets, extensions, image generation and text-to-speech on top.

SillyTavern is a single Node.js server that keeps everything in files: its config, characters, chats, settings, API keys and installed extensions. A hosted instance needs a login on every page, because anyone who reaches it can read your chats and use your API keys. It also needs all of those files on persistent storage and a pinned version, so an update never surprises you.

This template runs the official image at the stable 1.19.1 release. A generated password protects every page and API call, and config, data, server plugins and global extensions all live on one volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SillyTavern | `ghcr.io/sillytavern/sillytavern:1.19.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port of the public domain (same as SILLYTAVERN_PORT) |
| `SILLYTAVERN_PORT` | 8000 | Port SillyTavern listens on |
| `SILLYTAVERN_START_SH` | cd /home/node/app
link() {
  mkdir -p "$2"
  if [ ! -L "$1" ]; then
    [ -d "$1" ] && cp -an "$1"/. "$2"/ 2>/dev/null
    rm -rf "$1"
    ln -s "$2" "$1"
  fi
}
link config /data/config
link data /data/data
link plugins /data/plugins
link public/scripts/extensions/third-party /data/extensions
rm -rf /data/lost+found
echo "start: config, data, plugins and extensions on /data"
exec tini -s -- ./docker-entrypoint.sh
 | Start script: links config, data, plugins and extensions to the /data volume, then runs the image entrypoint (do not change) |
| `SILLYTAVERN_BASICAUTHMODE` | true | Ask for the username and password on every page and API call (keep on) |
| `SILLYTAVERN_WHITELISTMODE` | false | IP whitelist off: Railway's proxy addresses change, the password protects the app |
| `SILLYTAVERN_HOSTWHITELIST_SCAN` | false | Don't log a warning for requests to the Railway domain |
| `SILLYTAVERN_BROWSERLAUNCH_ENABLED` | false | No browser inside the container |
| `SILLYTAVERN_BASICAUTHUSER_PASSWORD` | (secret) | Password for the login prompt (generated). Read it here after deploy |
| `SILLYTAVERN_BASICAUTHUSER_USERNAME` | (secret) | Username for the login prompt |
| `SILLYTAVERN_RATELIMITING_PREFERREALIPHEADER` | true | Rate-limit failed logins per visitor IP (from the proxy headers), not per proxy |

## Configuration

- **Start command:** `/bin/sh -c 'printenv SILLYTAVERN_START_SH > /tmp/start.sh && exec /bin/sh /tmp/start.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sillytavern-119)
