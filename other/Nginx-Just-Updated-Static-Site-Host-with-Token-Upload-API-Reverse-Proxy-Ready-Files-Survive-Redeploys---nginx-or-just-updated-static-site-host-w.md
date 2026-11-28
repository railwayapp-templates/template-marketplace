# Deploy Nginx | (Just Updated) Static Site Host with Token Upload API, Reverse-Proxy Ready, Files Survive Redeploys on Railway

Nginx static site host: upload files over HTTP with a token, on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nginx-or-just-updated-static-site-host-w)

## About

**Built for an LLM agent to deploy and use.** There is no content to bake into an image and no form to fill in: the site lives on a volume, an upload token is generated at deploy time, and the contract below lists every URL, variable name and the one script that proves it works. Publish a site with `curl`, no git repository and no redeploy.

Nginx is the open-source (BSD-2) web server and reverse proxy behind a large share of the web. This template runs the official **Nginx 1.30.6** image (stable branch, pinned by digest) as a static site host: files under `/data/www` on the volume are served on the public domain, and the built-in WebDAV module accepts `PUT`, `DELETE`, `MKCOL`, `COPY` and `MOVE` from anyone who presents the upload token.

This template runs one service with a volume at `/data`. On every boot the start command writes the nginx server block and the upload credential from the service variables, so the config never drifts from them. `/data/www` is the web root (a placeholder `index.html` is written only when none exists), `/data/tmp` holds upload temp files on the same volume so a `PUT` can be renamed into place, and `/data/nginx.d` is an extension point: any `*.conf` file there is included inside the server block on every boot, which is where `location` blocks with `proxy_pass` to other services in the project go. Reads (`GET`, `HEAD`) are public; every write needs HTTP basic auth with the user `deploy` and the password `UPLOAD_TOKEN`. Rotating the variable rotates the credential on the next deploy.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `nginx` service, also published as the variable `SITE_URL`
- Private URL: `http://nginx.railway.internal:8080` (also the variable `SITE_PRIVATE_URL`), for other services in the project
- Credentials: `UPLOAD_TOKEN` (user `deploy`). It stays the same across redeploys.
- Auth: HTTP basic auth, `-u deploy:$UPLOAD_TOKEN`, on every method except `GET` and `HEAD`. A write with no or a wrong credential returns 401.
- Health: `GET /healthz` returns 200 with the body `ok`, no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nginx | `nginx:1.30.6@sha256:42c68eab6f7e22611786a9fe1d1c019e275c50185bd54b8f75dc2b9184322703` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `UPLOAD_TOKEN` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -eu
# Boot script for the Railway template. Runs as root inside the stock nginx image (a start command replaces the image ENTRYPOINT).
umask 022
D=/data
ROOT="$D/www"
PORT="${PORT:-8080}"
: "${UPLOAD_TOKEN:?UPLOAD_TOKEN is not set}"
mkdir -p "$ROOT" "$D/tmp" "$D/nginx.d"
if [ ! -e "$ROOT/index.html" ]; then
cat > "$ROOT/index.html" <<"HTML"
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Nginx on Railway</title></head>
<body><h1>Nginx is running</h1>
<p>Upload your site with <code>curl -u deploy:$UPLOAD_TOKEN -T index.html $SITE_URL/index.html</code>.</p></body></html>
HTML
fi
chown -R nginx:nginx "$D/www" "$D/tmp" "$D/nginx.d"
# The upload credential is the user deploy plus UPLOAD_TOKEN; the hash is rebuilt on every boot, so rotating the variable rotates the credential.
printf "deploy:%s\n" "$(openssl passwd -apr1 "$UPLOAD_TOKEN")" > /etc/nginx/upload.htpasswd
chgrp nginx /etc/nginx/upload.htpasswd
chmod 640 /etc/nginx/upload.htpasswd
cat > /etc/nginx/conf.d/default.conf <<"CONF"
server {
    listen __PORT__ default_server;
    listen [::]:__PORT__ default_server;
    server_name _;
    root /data/www;
    index index.html;
    server_tokens off;
    client_max_body_size 512m;
    # Uploads are written to a temp file and renamed into place, so the temp dir must sit on the same volume as the site.
    client_body_temp_path /data/tmp;
    gzip on;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;
    location = /healthz {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }
    location / {
        limit_except GET HEAD {
            auth_basic "upload";
            auth_basic_user_file /etc/nginx/upload.htpasswd;
        }
        dav_methods PUT DELETE MKCOL COPY MOVE;
        dav_access user:rw group:rw all:r;
        create_full_put_path on;
    }
    include /data/nginx.d/*.conf;
}
CONF
sed -i "s/__PORT__/$PORT/g" /etc/nginx/conf.d/default.conf
nginx -t
exec nginx -g "daemon off;"'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/nginx-or-just-updated-static-site-host-w)
