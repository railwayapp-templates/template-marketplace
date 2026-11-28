# Deploy Gotenberg on Railway

Convert HTML, URLs, Office files and Markdown to PDF with one REST API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gotenberg-pdf-api)

## About

![Gotenberg logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/gotenberg.png)

Gotenberg is an open source **PDF generation API**. Send it HTML, a URL, Markdown, or a Word, Excel or PowerPoint file over a plain multipart HTTP request, and it sends back a PDF. Inside one container it runs headless Chromium for web content and LibreOffice for office documents, plus PDF tools to merge, split, flatten, watermark and convert to PDF/A. It is MIT licensed with about 13,500 GitHub stars, and v9.5.1 shipped in November 2026. This template runs it on Railway with basic auth turned on, a generated password, longer timeouts for big documents, and SSRF protection that stops the converters from fetching private network addresses. Hosted PDF APIs such as DocRaptor start at $15/month for 125 documents. Gotenberg on Railway costs about $10–20/month with no per-document fees.

---

Generating PDFs inside your own app usually means bundling a headless browser, fighting fonts, and keeping LibreOffice alive in a worker. Gotenberg moves all of that into one service that any language can call with `curl` or a form upload.

**HTML and URL to PDF.** The Chromium routes render a full web page, an HTML file with its CSS, images and fonts, or a remote URL. You control paper size, margins, landscape mode, headers and footers, page ranges, scale and print backgrounds, and you can wait for a JavaScript expression or a delay before printing.

**Markdown to PDF.** Upload an HTML wrapper plus Markdown files and Gotenberg renders them through Chromium, which suits invoices, reports and docs pages.

**Office to PDF.** The LibreOffice route converts more than 100 formats, including DOCX, XLSX, PPTX, ODT, RTF and plain text. Several files in one request can be merged into a single PDF.

**PDF tools.** Merge and split PDFs, rotate pages, add bookmarks, optimize file size, flatten forms, read or write metadata, encrypt with a password, attach files, and convert to PDF/A or PDF/UA for archiving and accessibility.

**Screenshots.** Chromium can also return a PNG, JPEG or WebP image of a page instead of a PDF, which is handy for previews and social cards.

**Webhooks and async jobs.** Add webhook headers to a request and Gotenberg returns at once, then posts the finished PDF to your URL. That keeps slow conversions out of your web request cycle.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gotenberg | `gotenberg/gotenberg:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Timezone for rendered document timestamps |
| `PORT` | 3000 | HTTP port the API listens on |
| `TINI_KILL_PROCESS_GROUP` | 1 | Signal Chromium and LibreOffice children |
| `GOTENBERG_API_BASIC_AUTH_PASSWORD` | (secret) | Basic auth password |
| `GOTENBERG_API_BASIC_AUTH_USERNAME` | (secret) | Basic auth username, all routes but /health |

## Configuration

- **Start command:** `/usr/bin/tini -s -- gotenberg --api-port-from-env=PORT --api-start-timeout=60s --api-timeout=120s --api-enable-basic-auth=true --chromium-auto-start=true --libreoffice-auto-start=true --chromium-deny-private-ips=true --libreoffice-deny-private-ips=true --webhook-deny-private-ips=true --api-download-from-deny-private-ips=true`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/gotenberg-pdf-api)
