# Deploy Telegram MTProxy (mtg, Fake TLS) on Railway

Telegram proxy with fake TLS, auto-generated secret and share link

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/telegram-mtproxy-mtg-fake-tls)

## About

MTProxy is Telegram's own proxy protocol: it lets Telegram apps connect when Telegram is slow or blocked on your network. This template runs mtg, a modern open-source MTProxy server, in fake-TLS mode, so your proxy's traffic looks like an ordinary HTTPS connection to a well-known website. You get a ready-to-share proxy link in the deploy logs.

This template runs mtg 2.3 on Alpine Linux behind a Railway TCP proxy. On the first boot it downloads the official mtg release, checks its checksum and keeps it on a small volume. It then builds the proxy secret from the generated `SECRET` and the `FAKE_TLS_DOMAIN` (default `www.google.com`), and starts the proxy. Anyone who connects without the secret is forwarded to that real website, which makes the proxy hard to detect.

After deploying:

1. Open the MTProxy service's **Deploy Logs**. Look for the line `Proxy ready` and the two links below it.
2. Open the `https://t.me/proxy?...` link on a phone or computer with Telegram installed, and tap **Connect Proxy**.
3. Share the link with the people you want to use the proxy. Anyone with the link can use it.

To revoke access, change `SECRET` to 32 new hex characters (0–9, a–f) and redeploy: old links stop working and the logs show the new ones. To disguise the traffic as another site, set `FAKE_TLS_DOMAIN` to any large HTTPS website.

The log warning `SNI-DNS check: address mismatch` is normal on cloud hosts and doesn't affect the proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MTProxy | `alpine:3.22` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 443 | Port mtg listens on inside the container. Keep it equal to the TCP proxy port. |
| `SECRET` | (secret) | Random proxy key (32 hex characters). Changing it disconnects everyone using the old link. |
| `MTPROXY_SETUP` | # Telegram MTProxy (mtg) for Railway: boot-time setup.
# Runs on Alpine's official image. Downloads the pinned mtg release once (checksum-verified),
# builds a fake-TLS secret from SECRET and FAKE_TLS_DOMAIN, prints the connection links, then starts mtg.
set -eu
MTG_VERSION=2.3.0
case "$(uname -m)" in
  x86_64)  ARCH=amd64; SHA=11c038ea5eeebd5d49148048975c24f7b0c4fa4c1cf4f15a2410203e2da01812 ;;
  aarch64) ARCH=arm64; SHA=86e0fc6f50bfb453b7a6e8b91497c6661a7d64a3f607828e0e42f534d795ac5a ;;
  *) echo "[mtproxy] ERROR: unsupported CPU $(uname -m)"; exit 1 ;;
esac
D="${MTG_DATA:-/data}"
BIN="$D/mtg-$MTG_VERSION"
log() { echo "[mtproxy] $*"; }

# --- mtg binary (downloaded once, kept on the volume) --------------------------
if [ ! -x "$BIN" ]; then
  log "Downloading mtg $MTG_VERSION"
  mkdir -p "$D"
  T=/tmp/mtg.tgz
  wget -q -O "$T" "https://github.com/9seconds/mtg/releases/download/v$MTG_VERSION/mtg-$MTG_VERSION-linux-$ARCH.tar.gz"
  echo "$SHA  $T" | sha256sum -c - >/dev/null || { log "ERROR: download checksum mismatch"; exit 1; }
  tar -xzf "$T" -C /tmp
  mv "/tmp/mtg-$MTG_VERSION-linux-$ARCH/mtg" "$BIN.tmp" && chmod +x "$BIN.tmp" && mv "$BIN.tmp" "$BIN"
  rm -rf "$T" "/tmp/mtg-$MTG_VERSION-linux-$ARCH"
fi

# --- Secret: "ee" (fake TLS) + 16 random bytes + the fronting domain in hex -----
KEY=$(printf %s "${SECRET:-}" | tr 'A-F' 'a-f')
printf %s "$KEY" | grep -Eq '^[0-9a-f]{32}$' || { log "ERROR: SECRET must be 32 hex characters (0-9, a-f)."; exit 1; }
DOMAIN="${FAKE_TLS_DOMAIN:-www.google.com}"
HEX=$(printf %s "$DOMAIN" | od -An -tx1 | tr -d ' \n')
FULL="ee$KEY$HEX"

HOST="${RAILWAY_TCP_PROXY_DOMAIN:-}"; PPORT="${RAILWAY_TCP_PROXY_PORT:-}"
if [ -n "$HOST" ] && [ -n "$PPORT" ]; then
  log "Proxy ready. Open one of these links on a device with Telegram:"
  log "  https://t.me/proxy?server=$HOST&port=$PPORT&secret=$FULL"
  log "  tg://proxy?server=$HOST&port=$PPORT&secret=$FULL"
else
  log "No TCP proxy found: add one in the service's Settings > Networking (port ${PORT:-443})."
  log "Secret: $FULL"
fi

exec "$BIN" simple-run "0.0.0.0:${PORT:-443}" "$FULL" --prefer-ip=prefer-ipv4
 | Boot script: downloads mtg, builds the secret and prints your proxy link. Leave as is. |
| `FAKE_TLS_DOMAIN` | www.google.com | Website the proxy disguises its traffic as (fake TLS). Any big HTTPS site works. |

## Configuration

- **Start command:** `/bin/sh -c 'eval "$MTPROXY_SETUP"'`
- **TCP Proxies:** 443
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/telegram-mtproxy-mtg-fake-tls)
