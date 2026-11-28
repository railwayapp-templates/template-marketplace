# Deploy Openinary | (Just Updated) Cloudinary Alternative, Image and Video API with Admin Login, Data Survives Redeploys on Railway

Openinary: self-hosted image and video transform API, admin login preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openinary-or-just-updated-cloudinary-alt)

## About

**Built for an LLM agent to deploy and use.** There is no setup form and no `/setup` page to open: the admin account is created from generated variables on first boot, and the contract below lists every address, variable name and one script that signs in, mints an API key, uploads an image and fetches a transformed copy.

Openinary is an open source, self-hosted alternative to Cloudinary. You upload an image or video once and request any size, crop, format or quality by editing the URL (`/t/w_800,f_webp/photo.jpg`); results are cached, and videos are transcoded through a background queue with ffmpeg.

This template runs one service: the official `openinary/openinary` v0.7.0 full-stack image, pinned by digest, with a volume on `/data`. The volume holds the SQLite database (users, sessions, API keys), the uploaded originals and the transformation cache, so all three survive redeploys. The image's nginx listens on a fixed port 3000; the start command moves it to Railway's injected `PORT` so the healthcheck and the public domain reach it.

The dashboard is behind a login. The admin user is `admin@openinary.example.com` and the password is `OPENINARY_ADMIN_PASSWORD`, generated per deploy. The account is created on the first boot only, while the user table is empty, so changing the variable later does not change the password; change it in the dashboard instead. A first API key is also printed once in the deploy logs, but you do not need to read logs: the script below signs in and mints a key over HTTP.

Files are stored on the volume. To use S3-compatible storage instead, add the `STORAGE_*` variables from the Openinary documentation to the service.

### Agent contract

- Public URL: `OPENINARY_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The dashboard is at `/`, the API under `/api`.
- Private URL: `http://openinary.railway.internal:8080`, exposed as `OPENINARY_PRIVATE_URL`.
- Credentials: `OPENINARY_ADMIN_PASSWORD` (password of the admin user `admin@openinary.example.com`), `BETTER_AUTH_SECRET` and `API_SECRET` (server-side signing secrets; clients never send them).
- Auth: sign in with `POST /api/auth/sign-in/email` (JSON `email`, `password`, header `Origin` equal to the public URL) to get a session cookie; with that cookie `POST /api/api-keys/create` returns an API key once. Every upload call then sends `Authorization: Bearer API_KEY`. Reads of transformed files (`/t/...`) are public.
- Health: `GET /health` returns 200 without credentials.
- API: `POST /api/upload` (multipart `files`, optional `transformations`), `GET /t/TRANSFORMS/PATH`, `GET /api/storage`, `GET /api/api-keys/list`, `POST /api/invalidate`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openinary | `openinary/openinary:v0.7.0@sha256:3dca6a1a645494ca2cb074a2be5914eee1d87d84101b403f58c3637e952cd59a` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_SECRET` | (secret) |
| `BETTER_AUTH_SECRET` | (secret) |
| `OPENINARY_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo IyEvYmluL3NoCiMgT3BlbmluYXJ5IG9uIFJhaWx3YXk6IG9uZSB2b2x1bWUsIGFkbWluICsgQVBJIGtleSBmcm9tIHZhcmlhYmxlcywgbmdpbnggb24gUmFpbHdheSdzICRQT1JULgpzZXQgLWUKClZPTD0vZGF0YQpta2RpciAtcCAiJFZPTC9kYiIgIiRWT0wvcHVibGljIiAiJFZPTC9jYWNoZSIKCiMgUmFpbHdheSBnaXZlcyBvbmUgdm9sdW1lIHBlciBzZXJ2aWNlOiBmb2xkIHRoZSB0aHJlZSBzdGF0ZWZ1bCBwYXRocyBvbnRvIGl0IHdpdGggc3ltbGlua3MuCmZvciBwYWlyIGluICIvYXBwL2RhdGE6JFZPTC9kYiIgIi9hcHAvYXBwcy9hcGkvcHVibGljOiRWT0wvcHVibGljIiAiL2FwcC9hcHBzL2FwaS9jYWNoZTokVk9ML2NhY2hlIjsgZG8KICBzcmM9JHtwYWlyJSU6Kn0KICBkc3Q9JHtwYWlyIyo6fQogIGlmIFsgISAtTCAiJHNyYyIgXTsgdGhlbiBybSAtcmYgIiRzcmMiOyBsbiAtcyAiJGRzdCIgIiRzcmMiOyBmaQpkb25lCmVjaG8gIltib290XSB2b2x1bWUgb3duZXI9JChzdGF0IC1jICV1OiVnICIkVk9MIikgd3JpdGFibGU9JCh0b3VjaCAiJFZPTC9kYi8udyIgJiYgcm0gIiRWT0wvZGIvLnciICYmIGVjaG8geWVzKSIKCiMgVGhlIGltYWdlJ3MgbmdpbnggbGlzdGVucyBvbiBhIGZpeGVkIDMwMDA7IFJhaWx3YXkncyBlZGdlIGFuZCBoZWFsdGhjaGVjayBkaWFsICRQT1JULgpMSVNURU49IiR7UE9SVDotMzAwMH0iCnNlZCAtaSAicy9saXN0ZW4gMzAwMDsvbGlzdGVuICR7TElTVEVOfTsvIiAvZXRjL25naW54L25naW54LmNvbmYKZ3JlcCAtbiAibGlzdGVuICIgL2V0Yy9uZ2lueC9uZ2lueC5jb25mIHwgaGVhZCAtMgoKIyBGaXJzdC1ib290IGFkbWluLiBUaGVzZSB2YXJpYWJsZXMgYXJlIG9ubHkgcmVhZCB3aGlsZSB0aGUgdXNlciB0YWJsZSBpcyBlbXB0eS4KZXhwb3J0IE9QRU5JTkFSWV9BRE1JTl9FTUFJTD0iJHtPUEVOSU5BUllfQURNSU5fRU1BSUw6LWFkbWluQG9wZW5pbmFyeS5leGFtcGxlLmNvbX0iCmV4cG9ydCBPUEVOSU5BUllfQURNSU5fTkFNRT0iJHtPUEVOSU5BUllfQURNSU5fTkFNRTotQWRtaW59IgpleHBvcnQgT1BFTklOQVJZX0dFTkVSQVRFX0FQSV9LRVk9dHJ1ZQpleHBvcnQgTU9ERT1mdWxsc3RhY2sKCiMgVXBzdHJlYW0gQ01ELCB1bmNoYW5nZWQuCi4gL2FwcC9zY3JpcHRzL2luaXQtZW52LXdyYXBwZXIuc2gKY2QgL2FwcApub2RlIHNjcmlwdHMvc2VjdXJlLWRiLmpzCmV4ZWMgL3Vzci9iaW4vc3VwZXJ2aXNvcmQgLWMgL2V0Yy9zdXBlcnZpc29yL2NvbmYuZC9zdXBlcnZpc29yZC5jb25mCg== | base64 -d > /tmp/boot.sh; exec /bin/sh /tmp/boot.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/openinary-or-just-updated-cloudinary-alt)
