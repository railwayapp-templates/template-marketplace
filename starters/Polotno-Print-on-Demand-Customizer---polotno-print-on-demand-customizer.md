# Deploy Polotno Print on Demand Customizer on Railway

T-shirt customizer with Printful-ready print files and mockups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/polotno-print-on-demand-customizer)

## About

Polotno Print on Demand Customizer is a t-shirt designer built on [Polotno SDK](https://polotno.com). Customers design the front and back of a shirt in the browser. The app exports a print file at the size Printful asks for and shows the mockups Printful renders from it. Nothing is ordered.

The template runs two services. The server is a small Node app with no dependencies. It holds your Printful and Printify tokens, reads real print areas from their catalogs and calls their mockup APIs, so no token reaches the browser. The web service is a static build of the React customizer. Printful downloads print files from the server by URL, and Railway gives the server a public domain, so you don't need a tunnel. You bring a Polotno API key and at least one provider token.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| server | [polotno-project/polotno-print-on-demand](https://github.com/polotno-project/polotno-print-on-demand) (branch: main) (root: /server) | Web service |
| web | [polotno-project/polotno-print-on-demand](https://github.com/polotno-project/polotno-print-on-demand) (root: /web) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | server | 8080 | Port the server listens on. Matches the public domain's target port. |
| `PUBLIC_URL` | server | - | This server's public URL. Printful downloads print files from it. Filled in automatically. |
| `PRINTFUL_TOKEN` | server | (secret) | Private token for a Printful "Manual order platform / API" store (developers.printful.com/tokens). Leave empty to turn Printful mode off. |
| `PRINTIFY_TOKEN` | server | (secret) | Printify personal access token (printify.com/app/account/api). Leave empty to turn Printify mode off. |
| `ALLOWED_ORIGINS` | server | - | Origins allowed to call the server, comma-separated. Defaults to the web service's domain. |
| `PRINTIFY_SHOP_ID` | server | - | Optional. Printify shop to use. Defaults to the account's first shop. |
| `PRINTFUL_STORE_ID` | server | - | Optional. Only needed for account-level Printful tokens. |
| `PORT` | web | 8080 | Port the static site is served on. Matches the public domain's target port. |
| `VITE_POD_API` | web | - | URL of the server service. Filled in automatically. Read at build time. |
| `VITE_POLOTNO_KEY` | web | - | Polotno API key from your dashboard at polotno.com/login. Trial keys work for testing. Read at build time, so redeploy after changing it. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** JavaScript, CSS, HTML

[View on Railway →](https://railway.com/deploy/polotno-print-on-demand-customizer)
