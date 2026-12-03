# Deploy Marqius Kern on Railway

The Gotenberg-compatible PDF server: Gotenberg 8.x and 9.x APIs in 41 MB.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/marqius-kern)

## About

Marqius Kern is a PDF server that answers Gotenberg's API, 8.x and 9.x. It turns HTML pages, web addresses, Markdown, Word, Excel and PowerPoint files and emails into PDFs, and merges, splits and stamps PDFs. If your code already calls Gotenberg, point it at Marqius Kern and change nothing else.

This template runs the official image, `marqius/kern:latest`, as one service:

- **Ready when it is deployed.** It has a public HTTPS address and a health check on `/health`. You don't need to open ports or change any settings.
- **Protected from the start.** Every route except `/health` asks for a username and password. The password is generated when you deploy.
- **Small.** It is a 41 MB image with no Chromium or LibreOffice inside. It is ready in about 0.14 seconds and uses about 9 MB of memory after its first PDF, so it costs little to keep running.

### Marqius Kern vs. Alternatives

Checked on 2 December 2026.

| Feature | Marqius Kern on Railway | Gotenberg on Railway | DocRaptor | Puppeteer in your app | Stirling-PDF |
|---|---|---|---|---|---|
| Hosting | Self-hosted | Self-hosted | Hosted service | Inside your app | Self-hosted |
| HTML to PDF | ✅ Its own engine, no browser | ✅ Chromium | ✅ Prince engine | ✅ Chromium | ✅ |
| Word, Excel, PowerPoint to PDF | ✅ No office suite needed | ✅ LibreOffice | ❌ | ❌ | ✅ LibreOffice |
| Emails to PDF | ✅ .eml, .msg and mailboxes (.mbox, .pst, .ost) | ❌ | ❌ | ❌ | ✅ .eml and .msg |
| Merge, split, PDF/A, PDF/UA | ✅ | ✅ | PDF/A and PDF/UA only | ❌ | ✅ |
| Works with Gotenberg's client libraries | ✅ Gotenberg 8.x and 9.x on one server | ✅ | ❌ | ❌ | ❌ |
| Browser or office suite to keep patched | None | Chromium and LibreOffice | Run for you | Chromium | LibreOffice |
| Image size | 41 MB | 613 MB | Not applicable | Your app plus Chromium | 1,065 MB |
| Speed and memory* | First PDF in 9 ms; 9 MB of memory | First PDF in 367 ms; 144 MB of memory | Not measured | Not measured | Not measured |
| Built for API calls | ✅ | ✅ | ✅ | DIY | ✅ REST API beside a browser app |
| Per-document fees or limits | None | None | Plans by documents a month | None | Free plan: 1,000 API and automation units a month |
| Licence | Free Community key for personal, teaching and open-source use; paid licence for business | MIT | Paid service | Apache-2.0 | Open core: free plan, paid Team and Enterprise plans |

\* Measured by Marqius on one machine, Marqius Kern against Gotenberg 9: each document 3.7 to 7.3 times faster, the first PDF 40 times sooner. Image sizes are Docker Hub's, for amd64: Marqius Kern latest, Gotenberg 9.11.1, Stirling-PDF latest.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| marqius-kern | `marqius/kern:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | The port the server listens on, as Gotenberg's. Other services in the project reach it at http://${{marqius-kern.RAILWAY_PRIVATE_DOMAIN}}:3000. |
| `MARQIUS_LICENCE` | - | Optional. Your licence key; without one the server works and logs that it has none. Free Community key: https://marqius.com/licence/marqius-kern |
| `API_PORT_FROM_ENV` | PORT | Listen on the port in PORT. Leave as is. |
| `API_ENABLE_BASIC_AUTH` | true | The server is on a public address, so every route except /health asks for the username and password below. |
| `KERN_GOTENBERG_VERSION` | 8.40.0 | The Gotenberg version the server reports at /version: 8.40.0, or 9.10.3 for code written for Gotenberg 9. Both APIs are answered either way. |
| `API_DISABLE_HEALTH_CHECK_LOGGING` | true | Keeps Railway's health checks out of the log. |
| `GOTENBERG_API_BASIC_AUTH_PASSWORD` | (secret) | Password your app sends; generated at deploy time. |
| `GOTENBERG_API_BASIC_AUTH_USERNAME` | (secret) | Username your app sends. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/marqius-kern)
