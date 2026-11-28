# Deploy Firefox | (Just Updated) Remote Browser, Real Login & Profile Survives Redeploys on Railway

Remote Firefox desktop with real login; profile survives every redeploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firefox-or-just-updated-remote-browser-r)

## About

A full **Firefox** desktop in your browser, one click, no local install. It is the
[jlesage/firefox](https://github.com/jlesage/docker-firefox) web desktop wrapped so
it fits Railway: real login gates the whole session, the browser profile lives on a
Railway volume — so your bookmarks, saved logins, cookies, history and extensions
survive a redeploy instead of vanishing with the container — and the service honours
the port Railway assigns, so its healthcheck actually passes.

The service runs a single container: a pinned Firefox web desktop served over noVNC.
Every request is gated by real HTTP-layer authentication, not just a raw VNC
password, and both the web login and the VNC channel get a random password per
deploy — the container refuses to start without one, so the desktop is never exposed
with empty or shared credentials. The profile directory is mounted on a volume at the
path Firefox actually uses, and CJK fonts are enabled so Japanese, Chinese and Korean
pages render instead of showing empty boxes. TLS is terminated at Railway's edge, so
the container speaks plain HTTP behind it.

### Signing in

Open the service's public URL and log in with:

- **Username:** `admin`
- **Password:** the value of `WEB_AUTHENTICATION_PASSWORD` in the Firefox service's
  **Variables** tab (generated fresh for every deploy).

To change either, set `WEB_AUTHENTICATION_USERNAME` or `WEB_AUTHENTICATION_PASSWORD`
on the service and redeploy.

### Agent contract

- Public URL: `https://`
- Private URL: `http://firefox.railway.internal:8080`
- Credentials: username `admin` (`WEB_AUTHENTICATION_USERNAME`), password
  `WEB_AUTHENTICATION_PASSWORD`; raw VNC channel password `VNC_PASSWORD`
- Auth: form login, `POST /login/login` with `username` and `password` fields after a
  first `GET /` sets the session cookies; the returned cookie gates every request
- Health: `GET /` returns 302 to `/login/` when signed out, 200 once signed in

```bash
U="https://$RAILWAY_PUBLIC_DOMAIN"; J=$(mktemp)
curl -s -c "$J" -b "$J" -o /dev/null "$U/"
curl -s -c "$J" -b "$J" -o /dev/null -X POST \
  --data-urlencode "username=admin" \
  --data-urlencode "password=$WEB_AUTHENTICATION_PASSWORD" "$U/login/login"
curl -s -b "$J" -o /dev/null -w '%{http_code}\n' "$U/"   # 200
```

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Firefox | `ghcr.io/bon5co/firefox-railway:151.0.3` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `VNC_PASSWORD` | (secret) |
| `WEB_AUTHENTICATION_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/firefox-or-just-updated-remote-browser-r)
