# Deploy OpenSEO AI Visibility on Railway

Track how AI answers and search results mention your brand

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-openseo-ai-visibility-tracker)

## About

This template runs OpenSEO on Railway so you can check whether ChatGPT, Gemini, Claude, Perplexity and Google AI Overviews mention your brand, cite your site or name competitors instead.

This template runs two services on Railway: OpenSEO, which holds the AI Visibility workflow and its saved data in a volume at /app/.wrangler, and a Caddy gateway that is the only public service and handles the admin login.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gateway | `caddy:2.11.7-alpine@sha256:d8542f48d34a9cf4e4c11a478865229840e87e4c96ea3f439101f31a5d35f75f` | Web service |
| OpenSEO | `ghcr.io/every-app/open-seo:v0.1.13@sha256:314ac3e08ee92a6b946d203d05421396918f66786678a030fbc62a64b877b8e8` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Gateway | 8080 | Port the Caddy login gateway listens on; the public domain targets it. |
| `CADDYFILE_B64` | Gateway | ewoJYWRtaW4gb2ZmCglhdXRvX2h0dHBzIG9mZgoJcGVyc2lzdF9jb25maWcgb2ZmCglzZXJ2ZXJzIHsKCQl0cnVzdGVkX3Byb3hpZXMgc3RhdGljIDAuMC4wLjAvMCA6Oi8wCgl9Cn0KCjp7JFBPUlR9IHsKCSMgR2F0ZXdheSBsaXZlbmVzcyAobm8gYXV0aCkuIFJhaWx3YXkgaGVhbHRoY2hlY2sgZm9yIHRoaXMgc2VydmljZS4KCWhhbmRsZSAvaGVhbHRoeiB7CgkJcmVzcG9uZCAib2siIDIwMAoJfQoKCSMgT3BlblNFTydzIG93biBzZXR1cC9oZWFsdGggcmVwb3J0IChubyBhdXRoLCBubyBzZWNyZXQgdmFsdWVzKS4KCWhhbmRsZSAvYXBpL2hlYWx0aCB7CgkJcmV2ZXJzZV9wcm94eSB7JE9QRU5TRU9fVVBTVFJFQU19Cgl9CgoJIyBFdmVyeXRoaW5nIGVsc2UgKFVJLCBzZXJ2ZXIgZnVuY3Rpb25zLCAvbWNwLCAvYWdlbnRzIHdlYnNvY2tldHMpIG5lZWRzIHRoZSBsb2dpbi4KCWhhbmRsZSB7CgkJYmFzaWNfYXV0aCB7CgkJCXskT1BFTlNFT19VU0VSTkFNRX0geyRPUEVOU0VPX1BBU1NXT1JEX0hBU0h9CgkJfQoJCXJldmVyc2VfcHJveHkgeyRPUEVOU0VPX1VQU1RSRUFNfSB7CgkJCWZsdXNoX2ludGVydmFsIC0xCgkJfQoJfQoKCSMgU2hvd24gd2hpbGUgT3BlblNFTyBpcyAocmUpYnVpbGRpbmcgYWZ0ZXIgYSBkZXBsb3kgKH4xLTIgbWluKS4KCWhhbmRsZV9lcnJvcnMgNTAyIDUwMyA1MDQgewoJCXJlc3BvbmQgIk9wZW5TRU8gaXMgc3RhcnRpbmcuIFRoZSBmaXJzdCBib290IGJ1aWxkcyB0aGUgYXBwLCB3aGljaCB0YWtlcyBhYm91dCAyIG1pbnV0ZXMuIFJlZnJlc2ggc2hvcnRseS4iIDUwMwoJfQp9Cg== | Caddy config as one base64 line, decoded at boot: open health endpoints, password-protected everything else, startup page. |
| `OPENSEO_PASSWORD` | Gateway | (secret) | Generated login password for OpenSEO. Copy it from this tab to sign in. |
| `OPENSEO_UPSTREAM` | Gateway | - | Private address of the OpenSEO service that the gateway forwards to. |
| `OPENSEO_USERNAME` | Gateway | (secret) | Username for the OpenSEO login prompt. |
| `PORT` | OpenSEO | 3001 | Port OpenSEO listens on inside the private network. |
| `AUTH_MODE` | OpenSEO | local_noauth | Self-host auth mode. local_noauth is safe here because this service has no public domain; the Gateway enforces the login. |
| `ALLOWED_HOST` | OpenSEO | .railway.app | Host allow-list for the app server; .railway.app covers your Railway domain and Railway's healthcheck. |
| `BETTER_AUTH_SECRET` | OpenSEO | (secret) | Generated secret that encrypts stored Google OAuth tokens (Search Console/Analytics). |
| `DATAFORSEO_API_KEY` | OpenSEO | (secret) | Optional. Base64 of your DataForSEO login:API password; add it to enable keyword and SERP data. |
| `VITE_SHOW_DEVTOOLS` | OpenSEO | false | Keeps the developer toolbar hidden in production. |
| `CLOUDFLARE_INCLUDE_PROCESS_ENV` | OpenSEO | true | Passes Railway variables into the Cloudflare Workers runtime that OpenSEO runs on. |

## Configuration

- **Start command:** `sh -c 'export OPENSEO_PASSWORD_HASH="$(caddy hash-password --plaintext "$OPENSEO_PASSWORD")" && printf %s "$CADDYFILE_B64" | base64 -d > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`
- **Volume:** `/app/.wrangler`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/deploy-openseo-ai-visibility-tracker)
