# Deploy Morphos | (Just Updated) Self-Hosted File Converter API, PDF, Image, DOCX and EPUB, Locked With a Generated Password on Railway

Morphos file converter API, image, PDF, DOCX, EPUB, password-locked

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/morphos-or-just-updated-self-hosted-file)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the whole converter sits behind a generated password, Railway's port is bound, and nothing needs a volume. Morphos is an open-source, self-hosted file converter with a web form and a REST API: it turns images, PDFs, Word and Excel documents and e-books into other formats on your own Railway project instead of on a third-party site, so an agent can convert a file with one request.

This template runs one service, **morphos** (the web form and the REST API on one public domain). It is stateless: each upload is converted in scratch space under `/tmp` and the result comes back in the response, so there is no volume and a redeploy loses nothing. The image bundles LibreOffice and calibre, so a conversion can take a while and the service wants a few GB of memory under load.

**Locked down from boot.** Upstream ships with no authentication at all, and every upload runs through LibreOffice or calibre on your Railway bill, so a public deploy would be an open conversion service for anyone who finds the URL. This template puts an nginx gateway in front of the app: every path except `/health` requires HTTP Basic auth with user `admin` and the password in `MORPHOS_PASSWORD`, a 32-character value generated per deploy. The wrapper refuses to start without a password of at least 16 alphanumeric characters. Uploads up to 512 MB are accepted. Upstream is Morphos v0.6.0, its last release (the repository was archived in 2024-11), pinned by digest.

**Using it.** Open `https://YOUR_DOMAIN`, sign in as `admin` with `MORPHOS_PASSWORD` (a browser prompts for it), pick a file and a target format. Hand the password only to people who should have access.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `morphos` service; the REST API is under `/api/v1`)
- Private URL: `http://morphos.railway.internal:8080`
- Credentials: the variable `MORPHOS_PASSWORD` on the `morphos` service; the user name is always `admin`
- Auth: HTTP Basic, `curl -u "admin:$MORPHOS_PASSWORD"`. Without credentials, or with a wrong password, every path except `/health` answers `401`. `GET /api/v1/formats` lists the supported formats; `POST /api/v1/upload` takes multipart fields `targetFormat` and `uploadFile` and returns the converted file in the response body.
- Health: `GET /health` returns 200 (no credentials needed)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| morphos | `ghcr.io/bon5co/morphos-railway:0.6.0@sha256:a506cd3378f3c0846e88d18481569109b9703558cc43b35b90992476fc1be0d3` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MORPHOS_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/morphos-or-just-updated-self-hosted-file)
