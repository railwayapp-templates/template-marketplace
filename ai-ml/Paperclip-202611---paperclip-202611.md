# Deploy Paperclip 2026.11 on Railway

Run AI agents as a company: owner at deploy, sign-up closed, Postgres 18

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-202611)

## About

Paperclip is an open-source app for running AI agents as a company. You set goals, hire agents (Claude Code, Codex, OpenCode, Gemini and others) into an org chart with roles and budgets, hand them tasks, and review their work, approvals and costs from one board.

Paperclip is a Node.js server with a web UI. It keeps companies, agents, tasks and run history in PostgreSQL and agent workspaces on disk. On the internet it should run in authenticated mode with a fixed public URL, a session secret and a master key for the secrets it stores. On a fresh install in private mode, the first person who signs up and claims the instance becomes its admin.

This template creates your owner account at deploy, keeps sign-ups closed and turns off the first-visitor claim, and runs Paperclip with PostgreSQL 18 on Railway's private network, with every secret generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Paperclip | `ghcr.io/paperclipai/paperclip:2026.1117.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `HOST` | Paperclip | 0.0.0.0 | Listen on all interfaces |
| `PORT` | Paperclip | 3100 | Port Paperclip listens on |
| `OWNER_NAME` | Paperclip | Owner | Display name of the owner |
| `OWNER_EMAIL` | Paperclip | admin@example.com | Email of the owner (instance admin), created on first start. You log in with it; set your own |
| `DATABASE_URL` | Paperclip | - | Postgres connection (auto-configured) |
| `OPENAI_API_KEY` | Paperclip | (secret) | Optional: OpenAI key for Codex agents (you can also add keys per agent in the UI) |
| `OWNER_PASSWORD` | Paperclip | (secret) | Owner password (generated). Read it here after deploy; used only when the owner is created |
| `ANTHROPIC_API_KEY` | Paperclip | (secret) | Optional: Anthropic key for Claude Code agents (you can also add keys per agent in the UI) |
| `BETTER_AUTH_SECRET` | Paperclip | (secret) | Signs login sessions (generated) |
| `PAPERCLIP_START_SH` | Paperclip | printenv PAPERCLIP_OWNER_SETUP_MJS > /tmp/owner-setup.mjs
node server/dist-runtime/index.mjs &
pid=$!
trap 'kill -TERM $pid' TERM INT
node /tmp/owner-setup.mjs &
wait $pid
trap - TERM INT
wait $pid
 | Start script: runs the server and the owner setup (do not change) |
| `PAPERCLIP_PUBLIC_URL` | Paperclip | - | Public URL of this service (auto-configured; change when you add a custom domain) |
| `PAPERCLIP_DEPLOYMENT_MODE` | Paperclip | authenticated | authenticated: everyone logs in (keep) |
| `PAPERCLIP_OWNER_SETUP_MJS` | Paperclip | import { createRequire } from "node:module";
import { randomBytes, scrypt } from "node:crypto";
import { existsSync, readdirSync } from "node:fs";

const log = (m) => console.log("owner-setup: " + m);
const email = (process.env.OWNER_EMAIL || "").trim().toLowerCase();
const password = process.env.OWNER_PASSWORD || "";
const name = (process.env.OWNER_NAME || "").trim() || email.split("@")[0];
const port = process.env.PORT || "3100";

function loadPostgres() {
  const bases = ["/app/packages/db/package.json", "/app/server/package.json", "/app/package.json"];
  for (const b of bases) {
    try { return createRequire(b)("postgres"); } catch {}
  }
  const store = "/app/node_modules/.pnpm";
  if (existsSync(store)) {
    for (const d of readdirSync(store).filter((x) => x.startsWith("postgres@")).sort().reverse()) {
      try { return createRequire(`${store}/${d}/node_modules/postgres/package.json`)("postgres"); } catch {}
    }
  }
  throw new Error("postgres driver not found in the image");
}

// Better Auth 1.7 password format: hex salt (16 bytes) ":" hex scrypt key (N=16384, r=16, p=1, 64 bytes)
function hashPassword(pw) {
  const salt = randomBytes(16).toString("hex");
  return new Promise((resolve, reject) =>
    scrypt(pw.normalize("NFKC"), salt, 64, { N: 16384, r: 16, p: 1, maxmem: 128 * 16384 * 16 * 2 },
      (err, key) => (err ? reject(err) : resolve(salt + ":" + key.toString("hex")))));
}

function newId() {
  const a = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
  return Array.from(randomBytes(32), (b) => a[b % a.length]).join("");
}

async function waitHealthy() {
  for (let i = 0; i < 180; i++) {
    try {
      const r = await fetch(`http://127.0.0.1:${port}/api/health`);
      if (r.ok) {
        const j = await r.json().catch(() => ({}));
        if (!j.status || j.status === "ok") return true;
      }
    } catch {}
    await new Promise((r) => setTimeout(r, 5000));
  }
  return false;
}

async function main() {
  if (!email.includes("@") || password.length < 8) {
    log("skipped: set OWNER_EMAIL and an OWNER_PASSWORD of 8+ characters");
    return;
  }
  if (!(await waitHealthy())) { log("failed: server did not become healthy"); return; }
  const postgres = loadPostgres();
  const sql = postgres(process.env.DATABASE_URL, { max: 1, onnotice: () => {} });
  try {
    const hash = await hashPassword(password);
    const result = await sql.begin(async (tx) => {
      await tx`lock table instance_user_roles in share row exclusive mode`;
      const admins = await tx`select user_id from instance_user_roles where role = 'instance_admin' limit 1`;
      if (admins.length) return "skipped: an instance admin already exists";
      const now = new Date();
      let [user] = await tx`select id from "user" where lower(email) = ${email} limit 1`;
      if (!user) {
        user = { id: newId() };
        await tx`insert into "user" (id, name, email, email_verified, created_at, updated_at)
                 values (${user.id}, ${name}, ${email}, true, ${now}, ${now})`;
      }
      const [acct] = await tx`select id from account where user_id = ${user.id} and provider_id = 'credential' limit 1`;
      if (acct) {
        await tx`update account set password = ${hash}, updated_at = ${now} where id = ${acct.id}`;
      } else {
        await tx`insert into account (id, issuer, account_id, provider_id, user_id, password, created_at, updated_at)
                 values (${newId()}, 'local:credential', ${user.id}, 'credential', ${user.id}, ${hash}, ${now}, ${now})`;
      }
      await tx`insert into instance_user_roles (user_id, role) values (${user.id}, 'instance_admin')`;
      return "created owner (instance admin) " + email;
    });
    log(result);
  } finally {
    await sql.end({ timeout: 5 });
  }
}

main().catch((e) => log("failed: " + (e && e.message ? e.message : String(e))));
 | Script run on start that creates the owner on first start (do not change) |
| `PAPERCLIP_ALLOWED_HOSTNAMES` | Paperclip | - | Host names Paperclip answers on, comma-separated (auto-configured) |
| `PAPERCLIP_SECRETS_MASTER_KEY` | Paperclip | (secret) | Encrypts secrets stored in Paperclip, such as agent API keys (generated). Never change it after the first deploy |
| `PAPERCLIP_TELEMETRY_DISABLED` | Paperclip | 1 | 1: no anonymous usage telemetry to the Paperclip team (set 0 to send it) |
| `PAPERCLIP_DEPLOYMENT_EXPOSURE` | Paperclip | public | public: internet-facing mode, no 'claim this instance' for the first visitor (keep) |
| `PAPERCLIP_AUTH_DISABLE_SIGN_UP` | Paperclip | true | true: nobody can create an account. Set false for a moment to let an invited teammate sign up |
| `PAPERCLIP_MIGRATION_AUTO_APPLY` | Paperclip | true | Apply database migrations on start (needed after image upgrades) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/usr/bin/tini -s -- docker-entrypoint.sh /bin/sh -c "printenv PAPERCLIP_START_SH > /tmp/start.sh && exec /bin/sh /tmp/start.sh"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paperclip-202611)
