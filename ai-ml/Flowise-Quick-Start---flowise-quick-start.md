# Deploy Flowise · Quick Start on Railway

Visual AI agent builder with Postgres, a volume and a seeded admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flowise-quick-start)

## About

Flowise is an open-source visual builder for AI agents, chatbots and LLM workflows. You connect nodes on a canvas (models, prompts, tools, memory, document loaders, vector stores), test the result in the built-in chat, and call every flow over a REST API or an embeddable chat widget. It works with OpenAI, Anthropic, Google, Mistral, Ollama, OpenRouter and many other providers.

This template deploys the latest official Flowise image with Railway Postgres and a volume. Flowise 3 no longer uses `FLOWISE_USERNAME`/`FLOWISE_PASSWORD`: on a fresh install, whoever opens the URL first can create the owner account. This template closes that gap:

- **No open first-run setup.** The owner account is created from `FLOWISE_ADMIN_EMAIL` and a generated `FLOWISE_ADMIN_PASSWORD` before Flowise opens its public port. Sign-up attempts after that are refused. If the account can't be created, the service stops instead of starting unprotected.
- **No default password.** The owner password is generated per deploy and shown in the flowise service's Variables tab.
- **Postgres, not SQLite.** Flows, users, API keys, chat history and document store metadata live in Railway Postgres over the private network.
- **Credentials survive redeploys.** `FLOWISE_SECRETKEY_OVERWRITE` (the key that encrypts the API keys you save in Flowise) and the login token secrets are generated variables, so redeploys don't log users out or make saved credentials unreadable.
- **Files on a volume.** Uploads, document store files and logs go to a Railway volume at `/home/node/.flowise`.
- **Healthcheck.** Railway waits for `/api/v1/ping` before sending traffic to a new deployment.

### Getting started

1. Deploy. Optionally change `FLOWISE_ADMIN_EMAIL` first; it is your login name.
2. Wait for the flowise service to turn green. The first boot takes a few minutes because Flowise starts twice: once on a private port to create the owner account, then normally.
3. Open the flowise service's public URL and log in with `FLOWISE_ADMIN_EMAIL` and the `FLOWISE_ADMIN_PASSWORD` value from the Variables tab.
4. Open **Credentials** and add your model provider key (for example an OpenAI API key).
5. Create a Chatflow or Agentflow, or start from one in **Marketplaces**, and test it in the chat panel.
6. To call a flow from your app, create a key under **API Keys**, assign it to the flow, and send `POST /api/v1/prediction/FLOW_ID` with `Authorization: Bearer YOUR_API_KEY`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| flowise | `flowiseai/flowise:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | flowise | 3000 | Port Flowise listens on (the public domain targets it) |
| `LOG_PATH` | flowise | /home/node/.flowise/logs | - |
| `DATABASE_TYPE` | flowise | postgres | - |
| `DATABASE_USER` | flowise | (secret) | - |
| `SECRETKEY_PATH` | flowise | (secret) | - |
| `BLOB_STORAGE_PATH` | flowise | /home/node/.flowise/storage | - |
| `DATABASE_PASSWORD` | flowise | (secret) | - |
| `TOKEN_HASH_SECRET` | flowise | (secret) | Hashes reset and invite tokens |
| `FLOWISE_ADMIN_EMAIL` | flowise | admin@example.com | Login email of the owner account created on first boot. Change it before deploying if you want your own address. Only used while the database has no account yet |
| `JWT_AUTH_TOKEN_SECRET` | flowise | (secret) | Signs login tokens. Keeps users logged in across redeploys |
| `EXPRESS_SESSION_SECRET` | flowise | (secret) | Signs session cookies |
| `FLOWISE_ADMIN_PASSWORD` | flowise | (secret) | Generated owner password. Copy it from here after deploying. Only used on first boot; later changes happen in Flowise's account settings |
| `JWT_REFRESH_TOKEN_SECRET` | flowise | (secret) | Signs refresh tokens |
| `DISABLE_FLOWISE_TELEMETRY` | flowise | true | - |
| `FLOWISE_SECRETKEY_OVERWRITE` | flowise | (secret) | Encrypts the credentials (API keys) you save in Flowise. Never change it after the first deploy, or saved credentials can no longer be decrypted |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Start command:** `node -e "const cp = require('child_process'), fs = require('fs'), path = require('path'); const env = process.env; const D = env.FLOWISE_DATA_DIR || '/home/node/.flowise'; const root = process.getuid() === 0; const log = (m) => console.log('[railway-bootstrap] ' + m); const own = (p) => { try { const s = fs.lstatSync(p); if (s.uid !== 1000) fs.lchownSync(p, 1000, 1000); if (s.isDirectory()) for (const f of fs.readdirSync(p)) own(path.join(p, f)); } catch (e) { log('chown ' + p + ': ' + e.message); } }; const run = (extra) => cp.spawn('flowise', ['start'], Object.assign({ stdio: 'inherit', env: Object.assign({}, env, { HOME: '/home/node' }, extra) }, root ? { uid: 1000, gid: 1000 } : {})); const sleep = (ms) => new Promise((r) => setTimeout(r, ms)); const stop = (ch) => new Promise((res) => { if (ch.exitCode !== null || ch.signalCode !== null) return res(); const t = setTimeout(() => ch.kill('SIGKILL'), 30000); ch.on('exit', () => { clearTimeout(t); res(); }); ch.kill('SIGTERM'); }); const orgCount = async () => { if ((env.DATABASE_TYPE || '') !== 'postgres') return -1; let pg = null; for (const p of ['/usr/local/lib/node_modules/flowise/node_modules/pg', '/usr/src/flowise/node_modules/pg', 'pg']) { try { pg = require(p); break; } catch (e) {} } if (!pg) return -1; const c = new pg.Client({ host: env.DATABASE_HOST, port: Number(env.DATABASE_PORT || 5432), user: env.DATABASE_USER, password: env.DATABASE_PASSWORD, database: env.DATABASE_NAME, ssl: env.DATABASE_SSL === 'true' ? { rejectUnauthorized: false } : false, connectionTimeoutMillis: 15000 }); try { await c.connect(); const r = await c.query('select count(*)::int as n from organization'); return r.rows[0].n; } catch (e) { return e.code === '42P01' ? 0 : -1; } finally { c.end().catch(() => {}); } }; const seed = async () => { const port = env.FLOWISE_BOOTSTRAP_PORT || '3999'; const base = 'http://127.0.0.1:' + port; log('no owner account yet: starting Flowise on 127.0.0.1:' + port + ' to create it before the public port opens'); const ch = run({ PORT: port, HOST: '127.0.0.1' }); try { for (let i = 0; ; i++) { if (ch.exitCode !== null || ch.signalCode !== null) throw new Error('Flowise exited during bootstrap'); if (i > 900) throw new Error('Flowise did not answer /api/v1/ping within 15 minutes'); try { const r = await fetch(base + '/api/v1/ping'); if (r.ok) break; } catch (e) {} await sleep(1000); } const body = JSON.stringify({ user: { name: env.FLOWISE_ADMIN_NAME || 'Admin', email: env.FLOWISE_ADMIN_EMAIL, credential: env.FLOWISE_ADMIN_PASSWORD } }); const r = await fetch(base + '/api/v1/account/register', { method: 'POST', headers: { 'content-type': 'application/json' }, body: body }); const t = await r.text(); if (r.status === 201) log('owner account created for ' + env.FLOWISE_ADMIN_EMAIL); else if (t.indexOf('one organization') >= 0) log('an owner account already exists; leaving it unchanged'); else throw new Error('owner registration failed: HTTP ' + r.status + ' ' + t); } finally { await stop(ch); } }; (async () => { for (const d of [D, path.join(D, 'storage'), path.join(D, 'logs')]) fs.mkdirSync(d, { recursive: true }); if (root) own(D); if (env.FLOWISE_ADMIN_EMAIL && env.FLOWISE_ADMIN_PASSWORD) { const n = await orgCount(); if (n > 0) log('owner account exists; starting Flowise'); else await seed(); } else { log('WARNING: FLOWISE_ADMIN_EMAIL or FLOWISE_ADMIN_PASSWORD is empty, so the first visitor can create the owner account'); } const ch = run({}); for (const s of ['SIGTERM', 'SIGINT']) process.on(s, () => ch.kill(s)); ch.on('exit', (code) => process.exit(code === null ? 1 : code)); })().catch((e) => { log('ERROR: ' + e.message + (e.code === 'EACCES' ? ' (the volume is owned by root: set RAILWAY_RUN_UID=0 on this service)' : '')); process.exit(1); });"`
- **Healthcheck:** `/api/v1/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.flowise`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/flowise-quick-start)
