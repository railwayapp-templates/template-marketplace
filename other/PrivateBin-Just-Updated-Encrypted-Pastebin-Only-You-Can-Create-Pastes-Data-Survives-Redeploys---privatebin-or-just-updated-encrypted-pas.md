# Deploy PrivateBin | (Just Updated) Encrypted Pastebin, Only You Can Create Pastes, Data Survives Redeploys on Railway

PrivateBin encrypted pastebin, paste creation needs a key, data kept

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/privatebin-or-just-updated-encrypted-pas)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the write key is generated, pastes sit on a volume, and nobody without the key can create a paste. PrivateBin is the open-source zero-knowledge pastebin: the browser encrypts a paste with a key that stays in the share link, so the server only ever stores ciphertext and cannot read it.

This template runs one service, **privatebin** (the upstream nginx and PHP-FPM image, with a volume at `/srv/data` holding the stored pastes), so pastes survive redeploys until they expire.

**Upstream is open to everyone, this template is not.** Stock PrivateBin lets any visitor create pastes, so a public instance becomes free hosting for whoever finds the URL. The wrapper puts HTTP basic auth on every request that is not GET or HEAD, using the user `writer` and the generated `PRIVATEBIN_PASSWORD`. Reading stays public, so a share link opens for anyone who has it. The container refuses to start if the password is empty or shorter than 12 characters. The per-IP post limiter is switched off, because every request reaches the app from a rotating Railway edge address and only authenticated writers can post anyway.

**Using it.** Create a paste with `curl` as in the snippet below, or open `https://YOUR_DOMAIN` in a browser: the page loads for anyone, and creating a paste asks for the `writer` login. Upstream is PrivateBin 2.1.1.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `privatebin` service)
- Private URL: `http://privatebin.railway.internal:8080`
- Credentials: the variable `PRIVATEBIN_PASSWORD` on the `privatebin` service; the user name is fixed to `writer` (not a template variable)
- Auth: HTTP basic auth (`curl -u writer:$PRIVATEBIN_PASSWORD`) on every `POST`, `PUT`, `PATCH` and `DELETE`. `GET` and `HEAD` need no credential, so a share link opens for anyone. A wrong password or none answers `401`. PrivateBin has no user accounts, so there is no sign-up.
- Health: `GET /` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| privatebin | `ghcr.io/bon5co/privatebin-railway:2.1.1@sha256:5268b19bf4a5dd6a19c22d4b42561a01b80c9e85c00a01462d595aa3ed869817` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PRIVATEBIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/srv/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/privatebin-or-just-updated-encrypted-pas)
