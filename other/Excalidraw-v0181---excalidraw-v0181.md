# Deploy Excalidraw v0.18.1 on Railway

Excalidraw with self-hosted live collaboration, share links and a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/excalidraw-v0181)

## About

Excalidraw is an open-source virtual whiteboard for hand-drawn style diagrams, sketches and wireframes. It works in the browser, has live collaboration and shareable links, and encrypts drawings end to end, so the server never sees their content.

The Excalidraw app alone is a static site: drawing works, but live collaboration needs a Socket.IO collaboration server, and share links, collaboration rooms and images need a storage backend. The official build sends those to excalidraw.com and Firebase, and its settings are fixed at build time, so most self-hosted setups either lose these features or keep sending drawings to excalidraw.com. A public instance without a login can also be used by anyone to store files.

This template runs the whole stack on Railway: the Excalidraw app, the official collaboration server, a storage service for share links, rooms and images, and PostgreSQL, behind one gateway with a login. Everything uses one domain, the services behind the gateway are private, and every version is pinned and tested.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Frontend | `alswl/excalidraw:v0.18.1-fork-b2` | Worker |
| Excalidraw | `caddy:2.10.2-alpine` | Web service |
| Room | `excalidraw/excalidraw-room:sha-03ff435` | Worker |
| Storage | `alswl/excalidraw-storage-backend:v2023.11.11` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | excalidraw | Database name (encrypted scenes, rooms and images) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `FRONTEND_RUN_SH` | Frontend | #!/bin/sh
# Excalidraw frontend (alswl fork with runtime settings): Railway's private network is IPv6,
# so make nginx listen on [::]:80 too, then run the fork's launcher (writes window._env_ and starts nginx).
set -e
C=/etc/nginx/conf.d/default.conf
if [ -f "$C" ] && ! grep -q 'listen \[::\]:80' "$C"; then
  sed -i 's/listen  *80;/listen 80; listen [::]:80;/' "$C"
fi
grep -n listen "$C" || true
exec python3 /launcher.py /usr/share/nginx/html
 | Start script: nginx also listens on IPv6 (Railway private network), then the fork's launcher |
| `VITE_APP_WS_SERVER_URL` | Frontend | / | Collaboration server URL; / means the same domain (the gateway routes /socket.io to Room) |
| `VITE_APP_ENABLE_TRACKING` | Frontend | false | No analytics |
| `VITE_APP_FIREBASE_CONFIG` | Frontend | {} | Firebase is not used (empty config) |
| `VITE_APP_STORAGE_BACKEND` | Frontend | http | Where collaboration rooms and images are stored: http = the Storage service (not Firebase) |
| `VITE_APP_DISABLE_TRACKING` | Frontend | true | No analytics |
| `VITE_APP_BACKEND_V2_GET_URL` | Frontend | /api/v2/scenes/ | Share-link scenes: read URL, same domain |
| `VITE_APP_BACKEND_V2_POST_URL` | Frontend | /api/v2/scenes/ | Share-link scenes: upload URL, same domain |
| `VITE_APP_HTTP_STORAGE_BACKEND_URL` | Frontend | /api/v2 | Storage API base, same domain |
| `PORT` | Excalidraw | 8080 | Port Railway routes the public domain to |
| `AUTH_PASSWORD` | Excalidraw | (secret) | Login password (generated). Read it here after deploy and share it with your team |
| `AUTH_USERNAME` | Excalidraw | (secret) | Login user name for the whole site (browser login prompt) |
| `ROOM_UPSTREAM` | Excalidraw | - | Collaboration server (private network) |
| `GATEWAY_RUN_SH` | Excalidraw | #!/bin/sh
# Excalidraw gateway: one public domain with a login (HTTP basic auth).
# /api/v2/*    -> Storage (scenes for share links, collaboration rooms, images)
# /socket.io/* -> Room (live collaboration)
# everything else -> Frontend
set -e
if [ -z "$AUTH_PASSWORD" ]; then echo "gateway: AUTH_PASSWORD is empty, refusing to start without a login"; exit 1; fi
AUTH_HASH="$(caddy hash-password --plaintext "$AUTH_PASSWORD")"
export AUTH_HASH
cat > /etc/caddy/Caddyfile <<'CADDY'
{
	admin off
	servers {
		trusted_proxies static private_ranges
	}
}
:{$PORT} {
	@protected not path /healthz
	basic_auth @protected {
		{$AUTH_USERNAME} {$AUTH_HASH}
	}
	handle /healthz {
		respond "ok" 200
	}
	handle /api/v2/* {
		reverse_proxy {$STORAGE_UPSTREAM}
	}
	handle /socket.io/* {
		reverse_proxy {$ROOM_UPSTREAM}
	}
	handle {
		reverse_proxy {$FRONTEND_UPSTREAM}
	}
}
CADDY
echo "gateway: login user $AUTH_USERNAME, starting Caddy on port $PORT"
exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
 | Start script: hashes the password and starts Caddy with the routes |
| `STORAGE_UPSTREAM` | Excalidraw | - | Storage API for share links, rooms and images (private network) |
| `FRONTEND_UPSTREAM` | Excalidraw | - | Excalidraw app (private network) |
| `PORT` | Room | 80 | Port the collaboration server listens on (private network only) |
| `CORS_ORIGIN` | Room | * | Allowed browser origins for the socket (the gateway login already protects it) |
| `PORT` | Storage | 8080 | Port the storage API listens on (private network only) |
| `LOG_LEVEL` | Storage | warn | Log level: log, warn, error, debug |
| `BODY_LIMIT` | Storage | 50mb | Largest scene or image upload |
| `STORAGE_URI` | Storage | - | Where scenes, rooms and images are kept (Keyv on Postgres). Content is end-to-end encrypted in the browser |
| `STORAGE_RUN_SH` | Storage | #!/bin/sh
# Excalidraw storage backend: wait for Postgres and create the Keyv table once, then start.
# Without this, the three storage namespaces race to create the table on first start and
# two of them stay broken until a restart (and none recover if Postgres wasn't up yet).
set -e
cd /app
node -e '
const { Client } = require("pg");
(async () => {
  for (let i = 1; ; i++) {
    const c = new Client({ connectionString: process.env.STORAGE_URI });
    try {
      await c.connect();
      await c.query("CREATE TABLE IF NOT EXISTS public.keyv(key VARCHAR(255) PRIMARY KEY, value TEXT )");
      await c.end();
      console.log("storage-setup: Postgres ready, keyv table exists");
      return;
    } catch (e) {
      console.log("storage-setup: waiting for Postgres (" + e.message + ")");
      try { await c.end(); } catch (_) {}
      if (i >= 90) process.exit(1);
      await new Promise((r) => setTimeout(r, 2000));
    }
  }
})();
'
exec npm run start:prod
 | Start script: waits for Postgres and creates the storage table, then starts the API |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv FRONTEND_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Start command:** `/bin/sh -c "printenv GATEWAY_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/`
- **Start command:** `/bin/sh -c "printenv STORAGE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`

**Category:** Other

[View on Railway →](https://railway.com/deploy/excalidraw-v0181)
