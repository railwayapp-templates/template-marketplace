# Deploy Open Partner on Railway

Self-hosted affiliate platform: partners, links, clicks, commissions.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-partner)

## About

Open Partner is a one-click Railway packaging of [OpenPartner](https://github.com/getcoherence/openpartner) (MIT) — an open-source affiliate and partner management platform with Core API, Link Router, Partner Portal, and PostgreSQL.

This template deploys a complete self-hosted partner program: manage partners, generate affiliate links, track clicks and conversions, accrue commissions, and use the admin/partner portal. Each Deploy creates an isolated project, database volume, and generated secrets. Mail (SMTP/Postmark) is optional at install time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open Partner – Database | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Open Partner – Core API | [getcoherence/openpartner](https://github.com/getcoherence/openpartner) | Web service |
| Open Partner – Link Router | [getcoherence/openpartner](https://github.com/getcoherence/openpartner) | Web service |
| Open Partner – Partner Portal | [getcoherence/openpartner](https://github.com/getcoherence/openpartner) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Open Partner – Database | railway | - |
| `DATABASE_URL` | Open Partner – Database | - | Private Postgres URL for Open Partner services (auto-wired). |
| `POSTGRES_USER` | Open Partner – Database | (secret) | - |
| `POSTGRES_PASSWORD` | Open Partner – Database | (secret) | Generated uniquely on every Deploy. |
| `PORT` | Open Partner – Core API | 8080 | - |
| `API_PORT` | Open Partner – Core API | 8080 | - |
| `NODE_ENV` | Open Partner – Core API | production | - |
| `PORTAL_URL` | Open Partner – Core API | - | Public portal URL for CORS and magic-link emails (auto-wired). |
| `DATABASE_URL` | Open Partner – Core API | - | Auto-wired to Open Partner – Database. |
| `ADMIN_API_KEY` | Open Partner – Core API | (secret) | Bootstrap admin bearer. Generated uniquely on every Deploy. |
| `OPENPARTNER_MODE` | Open Partner – Core API | selfhost | selfhost | flat | revshare — leave as selfhost for one-click installs. |
| `RAILPACK_BUILD_CMD` | Open Partner – Core API | corepack enable && corepack prepare pnpm@9.11.0 --activate && pnpm install --frozen-lockfile && pnpm --filter @openpartner/db build && pnpm --filter @openpartner/api build | Railpack build (upstream Dockerfiles are incompatible with Railway cache mounts). |
| `OPENPARTNER_TENANCY` | Open Partner – Core API | single | - |
| `SECRETS_ENCRYPTION_KEY` | Open Partner – Core API | (secret) | 32-byte hex key for encrypting SMTP/webhook secrets at rest. Generated per install — do not rotate casually. |
| `OPENPARTNER_ENABLE_SCHEDULER` | Open Partner – Core API | 0 | Keep 0 until payouts are configured. Enable on exactly ONE Core API replica only. |
| `PORT` | Open Partner – Link Router | 8080 | - |
| `NODE_ENV` | Open Partner – Link Router | production | - |
| `ROUTER_PORT` | Open Partner – Link Router | 8080 | - |
| `VELOCITY_MAX` | Open Partner – Link Router | 20 | Click velocity limit (anti-abuse). |
| `COOKIE_DOMAIN` | Open Partner – Link Router | - | Optional. Leave empty on *.up.railway.app. For a custom domain set e.g. .example.com |
| `RAILPACK_BUILD_CMD` | Open Partner – Link Router | corepack enable && corepack prepare pnpm@9.11.0 --activate && pnpm install --frozen-lockfile && pnpm --filter @openpartner/db build && pnpm --filter @openpartner/router build | - |
| `VELOCITY_WINDOW_MS` | Open Partner – Link Router | 60000 | - |
| `PORT` | Open Partner – Partner Portal | 8080 | - |
| `API_UPSTREAM` | Open Partner – Partner Portal | - | Private Core API host:port for same-origin /api proxy (auto-wired). |
| `RAILPACK_BUILD_CMD` | Open Partner – Partner Portal | corepack enable && corepack prepare pnpm@9.11.0 --activate && pnpm install --frozen-lockfile && pnpm --filter @openpartner/db build && pnpm --filter @openpartner/portal build | Build Partner Portal SPA (served via Node static + /api proxy). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c '(cd packages/db/dist-migrate && node scripts/migrate.js latest && node scripts/ensure-app-role.js) && exec node apps/api/dist/server.js'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `node apps/router/dist/server.js`
- **Start command:** `node --input-type=module -e "import http from 'http'; import { existsSync, statSync, createReadStream } from 'fs'; import { join, extname } from 'path'; import { request as rq } from 'http'; const root = 'apps/portal/dist'; const [uh, up] = (process.env.API_UPSTREAM || 'api.railway.internal:8080').split(':'); const port = Number(process.env.PORT || 8080); const mime = { '.html': 'text/html', '.js': 'application/javascript', '.css': 'text/css', '.svg': 'image/svg+xml', '.png': 'image/png', '.ico': 'image/x-icon', '.woff2': 'font/woff2', '.json': 'application/json' }; http.createServer((req, res) => { if ((req.url || '').startsWith('/api/')) { const path = (req.url || '').replace(/^\/api/, '') || '/'; const headers = { ...req.headers, host: uh }; const p = rq({ hostname: uh, port: Number(up || 80), path, method: req.method, headers }, (pr) => { res.writeHead(pr.statusCode || 502, pr.headers); pr.pipe(res); }); p.on('error', (e) => { res.statusCode = 502; res.end(String(e)); }); req.pipe(p); return; } let u = decodeURIComponent((req.url || '/').split('?')[0]); if (u === '/') u = '/index.html'; let f = join(root, u); if (!existsSync(f) || statSync(f).isDirectory()) { f = join(root, 'index.html'); res.setHeader('Content-Security-Policy', \"frame-ancestors 'none'\"); res.setHeader('X-Frame-Options', 'DENY'); } res.setHeader('Content-Type', mime[extname(f)] || 'application/octet-stream'); createReadStream(f).on('error', () => { res.statusCode = 404; res.end('not found'); }).pipe(res); }).listen(port, '0.0.0.0', () => console.log('[portal] listening on :' + port + ' upstream=' + uh + ':' + up));"`
- **Healthcheck:** `/`

**Category:** Other · **Languages:** TypeScript, JavaScript, CSS, Dockerfile, Shell, HTML

[View on Railway →](https://railway.com/deploy/open-partner)
