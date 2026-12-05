# Deploy Nogon on Railway

Your own private search engine for the pages you visit and files you keep

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nogon)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/nogon?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=nogon)

[Nogon](https://github.com/asciimoo/nogon) (formerly Hister) is your own private search engine. It keeps a full-text index of the web pages you visit and the files you choose to keep, so you can find something you have already seen without asking a public search engine. A browser extension for Firefox and Chrome sends each page you open to your server; you search from the web interface, the terminal, or an AI assistant connected over MCP. This template runs the official Nogon image (0.22.0) on Railway as one small service, locked with a generated access token and with its index kept on a volume.

This is a community template, not made or supported by the Nogon authors.

Open your Railway domain and log in with the token in the service's `NOGON__APP__ACCESS_TOKEN` variable (Railway generates it at deploy).

**Fill the index:** install the Nogon extension for [Firefox](https://addons.mozilla.org/en-US/firefox/addon/nogon/) or [Chrome](https://chromewebstore.google.com/detail/nogon/cciilamhchpmbdnniabclekddabkifhb), open its settings, and enter your Railway address as the server URL and the same token. Pages you visit from then on are indexed. To add what you already have, install the `nogon` command on your computer and run it against the server, for example `nogon --server-url https://your-domain --token YOUR_TOKEN index https://example.com`, or use its `import` command for browser history and bookmarks.

**The access token:** it is applied on every boot, so change it in the variable and redeploy. Nogon without a login is open to anyone who has the address, so if you empty or delete the variable the start script uses a generated token instead and prints it in the deploy logs.

**Your data:** the search index, the database, saved settings and rules all live on the volume at `/data`, so they survive redeploys. Everything you index is stored on this server: set the extension's allow and skip rules before you browse with it.

**MCP for AI assistants:** Nogon serves Streamable HTTP MCP at `https://your-domain/mcp`; clients send `Authorization: Bearer` with the access token. It offers read-only search, history, facets and previews.

**Custom domain:** Nogon rejects browser requests that don't come from its own address, so after adding a custom domain set `NOGON__SERVER__BASE_URL` to it (for example `https://search.example.com`) and redeploy.

**More settings:** any Nogon setting can be given as a variable named `NOGON__SECTION__KEY`, or in a `config.yml` you place on the volume at `/data/config.yml`. Many can also be changed under Settings in the web interface.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Nogon | [two-workspaces/nogon](https://github.com/two-workspaces/nogon) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4433 | Port Nogon listens on. Do not change. |
| `NOGON__SERVER__BASE_URL` | - | The address you open Nogon at. Change it only when you add a custom domain, e.g. https://search.example.com. |
| `NOGON__APP__ACCESS_TOKEN` | (secret) | Access token, generated for you. Paste it into the web login, the browser extension and the CLI. If you empty it, a generated one from the deploy logs is used instead. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/nogon)
