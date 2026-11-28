# Deploy AFFiNE (AI + Search) on Railway

Notion + Miro alternative with AI (your own key) and full-text search

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/affine-ai-search)

## About

AFFiNE is an open source workspace that puts docs, whiteboards and databases on one canvas, a self-hostable answer to Notion and Miro. This template runs the official AFFiNE server with its AI assistant switched on (bring your own OpenAI, Anthropic or Gemini key) and server-side full-text search through Manticore, with your admin account created for you on first boot.

AFFiNE stores every workspace in Postgres and every uploaded file on a volume, and syncs edits live between browsers, the desktop app and mobile. This template runs four services:

- **AFFiNE**: the official `ghcr.io/toeverything/affine` image, pinned to a release tag. It serves the web app, the API and the admin panel on one public URL.
- **Postgres**: `pgvector/pgvector` on Postgres 16, the same database upstream ships. pgvector holds the AI embeddings.
- **Redis**: job queue and cache, persisted to a volume.
- **Manticore**: the search engine behind AFFiNE's server-side indexer, private network only.

On first boot AFFiNE runs its database migrations, writes its config, and creates your admin account from the email you enter at deploy time. Nobody else can claim the instance in the meantime.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Manticore | `manticoresearch/manticore:29.0.2` | Database |
| AFFiNE | `ghcr.io/toeverything/affine:0.27.5-beta.3` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |
| Redis | `redis:8.2.11` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | AFFiNE | 3010 | AFFiNE port. |
| `AFFINE_BOOT` | AFFiNE | // AFFiNE start script for Railway. Shipped inside the AFFINE_BOOT variable and run by
// the start command `node -e 'eval(process.env.AFFINE_BOOT)'` from the image's /app,
// so the template stays on the official image with no custom build.
//
// 1. Writes ~/.affine/config/config.json with AI BYOK on and open signup off, only if
//    no config exists (neither setting has an environment variable), then copies the
//    Railway-owned variables into it on every boot (see SYNC below).
// 2. Runs upstream's self-host predeploy (private key, Prisma and data migrations).
//    Upstream runs it as a separate one-shot container; Railway has none.
// 3. Starts the server and forwards SIGTERM to it.
// 4. Once the server answers, creates the admin from AFFINE_ADMIN_EMAIL and
//    AFFINE_ADMIN_PASSWORD through AFFiNE's own setup endpoint. Without this the
//    first person to open the public URL becomes the admin.
const { execFileSync, spawn } = require('child_process');
const fs = require('fs');
const os = require('os');
const path = require('path');

const log = msg => console.log(`[railway-boot] ${msg}`);
const env = process.env;

const configDir = path.join(os.homedir(), '.affine', 'config');
const configFile = path.join(configDir, 'config.json');
fs.mkdirSync(configDir, { recursive: true });
if (!fs.existsSync(configFile)) {
  const config = {
    $schema: 'https://github.com/toeverything/affine/releases/latest/download/config.schema.json',
    copilot: { enabled: true, byok: { enabled: true } },
    // A public URL with open signup is a free file host for strangers. The admin adds
    // people in /admin/accounts or flips this in /admin/settings (DB settings win).
    auth: { allowSignup: false },
  };
  fs.writeFileSync(configFile, JSON.stringify(config, null, 2) + '\n');
  log(`wrote ${configFile} (AI BYOK on, open signup off)`);
} else {
  log(`keeping existing ${configFile}`);
}

// From 0.27.5, config.json beats environment variables, and upstream's predeploy copies
// env vars into config.json only once (scripts/upgrade-config.js, key absent only). On
// Railway that would freeze the first boot's values: a custom domain set later in
// AFFINE_SERVER_EXTERNAL_URL, or a rotated Redis password, would silently do nothing.
// So the Railway variables stay the control: every boot, each non-empty variable below
// overwrites its config.json key. Other keys (Admin panel, hand edits) are left alone.
// Table = upstream's alias list plus the indexer, which 0.27.5 reads only from the file.
const SYNC = [
  ['server.externalUrl', 'AFFINE_SERVER_EXTERNAL_URL'],
  ['server.host', 'AFFINE_SERVER_HOST'],
  ['server.https', 'AFFINE_SERVER_HTTPS', 'boolean'],
  ['server.listenAddr', 'LISTEN_ADDR'],
  ['server.path', 'AFFINE_SERVER_SUB_PATH'],
  ['server.port', 'AFFINE_SERVER_PORT', 'integer'],
  ['redis.host', 'REDIS_SERVER_HOST'],
  ['redis.port', 'REDIS_SERVER_PORT', 'integer'],
  ['redis.db', 'REDIS_SERVER_DATABASE', 'integer'],
  ['redis.username', 'REDIS_SERVER_USERNAME'],
  ['redis.password', 'REDIS_SERVER_PASSWORD'],
  ['mailer.SMTP.host', 'MAILER_HOST'],
  ['mailer.SMTP.port', 'MAILER_PORT', 'integer'],
  ['mailer.SMTP.username', 'MAILER_USER'],
  ['mailer.SMTP.password', 'MAILER_PASSWORD'],
  ['mailer.SMTP.sender', 'MAILER_SENDER'],
  ['mailer.SMTP.name', 'MAILER_SERVERNAME'],
  ['mailer.SMTP.ignoreTLS', 'MAILER_IGNORE_TLS', 'boolean'],
  ['indexer.enabled', 'AFFINE_INDEXER_ENABLED', 'boolean'],
  ['indexer.provider.type', 'AFFINE_INDEXER_SEARCH_PROVIDER'],
  ['indexer.provider.endpoint', 'AFFINE_INDEXER_SEARCH_ENDPOINT'],
];
const parse = (value, type) =>
  type === 'boolean' ? value === '1' || value.toLowerCase() === 'true'
    : type === 'integer' ? Number.parseInt(value, 10)
    : value;
{
  const config = JSON.parse(fs.readFileSync(configFile, 'utf8'));
  const synced = [];
  for (const [key, name, type] of SYNC) {
    const raw = env[name];
    if (!raw) continue;
    const value = parse(raw, type);
    if (Number.isNaN(value)) continue;
    const parts = key.split('.');
    let node = config;
    for (const part of parts.slice(0, -1)) node = node[part] = node[part] && typeof node[part] === 'object' ? node[part] : {};
    node[parts.at(-1)] = value;
    synced.push(name);
  }
  fs.writeFileSync(configFile, JSON.stringify(config, null, 2) + '\n', { mode: 0o600 });
  log(`config.json synced from ${synced.length ? synced.join(', ') : 'no variables'}`);
}

try {
  execFileSync(process.execPath, ['./scripts/self-host-predeploy.js'], { stdio: 'inherit' });
} catch (e) {
  log(`predeploy failed (exit ${e.status}); not starting the server`);
  process.exit(e.status || 1);
}

const server = spawn(process.execPath, ['./dist/main.js'], { stdio: 'inherit' });
for (const sig of ['SIGTERM', 'SIGINT']) process.on(sig, () => server.kill(sig));
server.on('exit', (code, signal) => process.exit(code ?? (signal ? 1 : 0)));

const port = env.AFFINE_SERVER_PORT || '3010';
const base = `http://127.0.0.1:${port}`;
const pollMs = Number(env.AFFINE_BOOT_POLL_MS || 3000);
const sleep = ms => new Promise(r => setTimeout(r, ms));

async function seedAdmin() {
  const email = (env.AFFINE_ADMIN_EMAIL || '').trim();
  const password = env.AFFINE_ADMIN_PASSWORD || '';
  if (!email || !password) {
    log('admin seeding skipped (AFFINE_ADMIN_EMAIL or AFFINE_ADMIN_PASSWORD empty); the first visitor to /admin/setup becomes admin');
    return;
  }
  for (let i = 0; i < 200; i++) {
    try {
      await fetch(`${base}/info`, { redirect: 'manual' });
      break;
    } catch {
      await sleep(pollMs);
    }
  }
  try {
    const res = await fetch(`${base}/api/setup/create-admin-user`, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ email, password, name: 'Admin' }),
    });
    const text = await res.text();
    if (res.ok) log(`admin account created for ${email}`);
    else if (/already created/i.test(text)) log('admin already exists; nothing to do');
    else log(`admin seeding failed: HTTP ${res.status} ${text.slice(0, 300)}`);
  } catch (e) {
    log(`admin seeding failed: ${e.message}`);
  }
}

seedAdmin();
 | Start script (config sync, migrations, admin seed). Do not edit. |
| `LISTEN_ADDR` | AFFiNE | :: | Listen on IPv6 and IPv4. |
| `DATABASE_URL` | AFFiNE | - | Database connection. |
| `DEPLOYMENT_TYPE` | AFFiNE | selfhosted | Self-hosted mode. |
| `REDIS_SERVER_HOST` | AFFiNE | - | Redis host. |
| `REDIS_SERVER_PORT` | AFFiNE | 6379 | Redis port. |
| `AFFINE_ADMIN_EMAIL` | AFFiNE | - | Your email. It becomes the AFFiNE admin account, created on first boot. |
| `AFFINE_SERVER_HOST` | AFFiNE | - | Public host name. |
| `AFFINE_SERVER_PORT` | AFFiNE | 3010 | AFFiNE port. |
| `AFFINE_SERVER_HTTPS` | AFFiNE | true | Railway serves HTTPS at the edge. |
| `AFFINE_ADMIN_PASSWORD` | AFFiNE | (secret) | First boot only. Admin password. Change it in AFFiNE after you sign in. |
| `REDIS_SERVER_PASSWORD` | AFFiNE | (secret) | Redis password. |
| `AFFINE_INDEXER_ENABLED` | AFFiNE | true | Server-side full-text search through Manticore. |
| `AFFINE_SERVER_EXTERNAL_URL` | AFFiNE | - | Public URL used in links and invites. Change it when you add a custom domain. |
| `AFFINE_INDEXER_SEARCH_ENDPOINT` | AFFiNE | - | Manticore HTTP endpoint on the private network. |
| `AFFINE_INDEXER_SEARCH_PROVIDER` | AFFiNE | manticoresearch | Search engine type. |
| `POSTGRES_DB` | Postgres | affine | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `POSTGRES_INITDB_ARGS` | Postgres | --data-checksums | As upstream: page checksums on a fresh cluster. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |

## Configuration

- **Volume:** `/var/lib/manticore`
- **Start command:** `/bin/sh -c "cd /app && exec node -e 'eval(process.env.AFFINE_BOOT)'"`
- **Healthcheck:** `/info`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.affine`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/affine-ai-search)
