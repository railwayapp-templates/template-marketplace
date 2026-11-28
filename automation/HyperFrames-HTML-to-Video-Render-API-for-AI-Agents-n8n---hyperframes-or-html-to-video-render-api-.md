# Deploy HyperFrames | HTML-to-Video Render API for AI Agents & n8n on Railway

Render HTML to MP4 over REST and MCP for AI agents, n8n and apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hyperframes-or-html-to-video-render-api-)

## About

HyperFrames is HeyGen's open-source framework for turning HTML into video: you describe a video as an HTML page animated with GSAP or CSS, and the renderer captures it frame by frame in headless Chrome and encodes it with FFmpeg. This template runs it as your own render API: send HTML, get back a link to the MP4. It works from curl, n8n, Make, your backend, and any AI agent through MCP.

The template deploys one service and a volume, with nothing to configure: the API key is generated for you. The image ships the same pinned chrome-headless-shell and FFmpeg builds HyperFrames uses in production, plus a full font set (Latin, CJK, emoji), so renders are deterministic: the same HTML always gives the same video.

Every request carries the API key. Renders go through a queue (one at a time by default), can be synchronous (`"wait": true`) or asynchronous with polling and signed webhooks, and finished videos are stored on the volume behind signed, expiring download links, or in any S3-compatible bucket such as a Railway Bucket. Old renders are cleaned up automatically. Open the service URL for a playground where you can paste HTML and watch the result.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HyperFrames | [jean82290/hyperframes-railway](https://github.com/jean82290/hyperframes-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `API_KEY` | (secret) | Secret every client sends in the Authorization: Bearer header (REST, MCP, n8n). Generated for you. |
| `RETENTION_HOURS` | 72 | Finished renders and their files are deleted after this many hours. 0 keeps them forever. |
| `MAX_RENDER_SECONDS` | 900 | A render running longer than this is stopped and marked failed. |
| `MAX_CONCURRENT_RENDERS` | 1 | Renders running at the same time (each uses about 1-2 GB RAM). Others wait in a queue. |
| `DOWNLOAD_LINK_TTL_HOURS` | 24 | How long signed download links stay valid (max 168). Fetch the render again for a fresh link. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Languages:** JavaScript, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/hyperframes-or-html-to-video-render-api-)
