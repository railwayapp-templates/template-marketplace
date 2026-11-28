# Deploy Jellyfin media server on Railway

Jellyfin media server with browser uploads and no open setup wizard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jellyfin-media-ser-1)

## About

Jellyfin is a free software media server for your movies, shows and music. This template runs Jellyfin 12.4 privately, completes its setup wizard with a generated administrator before anyone can reach it, and adds a password-protected browser upload manager for your media. It is a community template, not an official Jellyfin project release.

Jellyfin reads media from folders on disk and has no built-in upload, so this template adds [dufs](https://github.com/sigoden/dufs) at `/files/` to upload into the same volume Jellyfin scans. One 5 GB volume at `/data` holds Jellyfin's database and settings, its cache, and the Movies, Shows and Music libraries, so accounts, watch history and files survive restarts and redeploys. Resize the volume as your library grows.

On first boot the Jellyfin container runs the setup wizard itself while Jellyfin listens only on loopback, creates the administrator from `JELLYFIN_ADMIN_USERNAME` and the generated `JELLYFIN_ADMIN_PASSWORD`, and adds the three libraries. The Caddy gateway is the only public service and opens only after the wizard is complete. It asks for its own generated password (`GATEWAY_USERNAME` and `GATEWAY_PASSWORD` on the `Jellyfin Gateway` service) before the upload manager; everything else uses Jellyfin's login, so the web player and the phone and TV apps work normally.

After deploying: sign in with the administrator credentials from the `Jellyfin` service, upload media at `/files/` (one folder per film, for example `movies/Title (Year)/Title (Year).mp4`), then run Scan All Libraries in the dashboard.

Railway has no GPUs, so transcoding is software ffmpeg. Plan on about two vCPU per simultaneous 1080p transcode; direct play needs almost none. Streaming to viewers is billed as Railway egress.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Jellyfin | [tech-progress/railway-template-jellyfin](https://github.com/tech-progress/railway-template-jellyfin) (branch: release-v1) (root: /) | Database |
| Jellyfin Gateway | `caddy:2.11.9-alpine@sha256:0bbb055bda6793c999bde78b1b5ce3e89f829fb031af2cf50056ea1246559fee` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Jellyfin | 8096 | Jellyfin web and API listener used by Railway health checks. Must stay 8096. |
| `UPLOAD_PORT` | Jellyfin | 5001 | Private dufs upload server listener reached only through the gateway at /files/. |
| `JELLYFIN_ADMIN_PASSWORD` | Jellyfin | (secret) | Generated password of the first-boot Jellyfin administrator. Change it in Jellyfin afterwards; editing this variable later has no effect. |
| `JELLYFIN_ADMIN_USERNAME` | Jellyfin | (secret) | Jellyfin administrator created on first boot. Changing it later has no effect. |
| `PORT` | Jellyfin Gateway | 8080 | Public gateway listener. |
| `GATEWAY_CONFIG` | Jellyfin Gateway | {
  admin off
  # Jellyfin accepts session tokens as ?api_key= and in X-Emby-* headers, and
  # Caddy's error log records the request URI and headers. Caddy already
  # redacts Authorization and Cookie.
  log {
    format filter {
      request>uri regexp [?].* ?[redacted]
      request>headers>Referer delete
      request>headers>X-Emby-Token delete
      request>headers>X-Emby-Authorization delete
      request>headers>X-Mediabrowser-Token delete
      resp_headers>Location delete
    }
  }
}
:8080 {
  handle /healthz {
    rewrite * /health
    reverse_proxy http://__JELLYFIN__
  }
  handle /files* {
    basic_auth {
      __USERNAME__ __PASSWORD_HASH__
    }
    reverse_proxy http://__UPLOADS__ {
      header_up -Authorization
    }
  }
  handle {
    reverse_proxy http://__JELLYFIN__ {
      header_up X-Forwarded-For {http.request.header.X-Real-IP}
      header_up X-Forwarded-Proto {http.request.header.X-Forwarded-Proto}
      header_up -Forwarded
    }
  }
} | Pinned Caddy policy: Basic Auth on /files/, Jellyfin's own login everywhere else. |
| `UPLOAD_UPSTREAM` | Jellyfin Gateway | - | Private media upload endpoint. |
| `GATEWAY_PASSWORD` | Jellyfin Gateway | (secret) | Generated password for the /files/ upload manager (16 to 72 bytes). |
| `GATEWAY_USERNAME` | Jellyfin Gateway | (secret) | Username for the /files/ upload manager. |
| `JELLYFIN_UPSTREAM` | Jellyfin Gateway | - | Private Jellyfin web and API endpoint. |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Start command:** `/bin/sh -ec 'case "$GATEWAY_USERNAME" in ""|*[!A-Za-z0-9._-]*) echo "GATEWAY_USERNAME must use letters, digits, dot, dash or underscore." >&2; exit 64;; esac; [ "$(printf "%s" "$GATEWAY_PASSWORD" | wc -c)" -ge 16 ] && [ "$(printf "%s" "$GATEWAY_PASSWORD" | wc -c)" -le 72 ] || { echo "GATEWAY_PASSWORD must have 16 to 72 bytes." >&2; exit 64; }; password_hash="$(printf "%s" "$GATEWAY_PASSWORD" | caddy hash-password)"; unset GATEWAY_PASSWORD; printf "%s\n" "$GATEWAY_CONFIG" | sed -e "s|__USERNAME__|$GATEWAY_USERNAME|g" -e "s|__PASSWORD_HASH__|$password_hash|g" -e "s|__JELLYFIN__|$JELLYFIN_UPSTREAM|g" -e "s|__UPLOADS__|$UPLOAD_UPSTREAM|g" >/tmp/Caddyfile; unset GATEWAY_CONFIG; echo "Waiting for Jellyfin to complete its startup wizard."; until wget -Y off -q -T 5 -O - "http://$JELLYFIN_UPSTREAM/System/Info/Public" 2>/dev/null | grep -q "\"StartupWizardCompleted\":true"; do sleep 2; done; exec caddy run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/jellyfin-media-ser-1)
