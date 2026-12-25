# Deploy Mirabase on Railway

Deploy Mirabase on Railway. Shared context for AI agents. One click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mirabase)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mirabase?referralCode=9uHSFr&utm_medium=integration&utm_source=template&utm_campaign=generic)

Mirabase is an open-source context system for AI agents. Store versioned files, search them by meaning, and give Claude Code, Codex, and Cursor access to the same project through MCP or the REST API. Each context pack cites the files and versions it used.

Deploy four services and a private Railway bucket with one click. No provider key is required for files, version history, semantic search, or MCP. The first deployment downloads a 610 MiB Qwen model. Wait for all four services to start, then visit `/ready` on the Mirabase domain. This URL serves the API. The optional web console runs on your computer.

### Connect your first agent

Mirabase creates **two different keys** on first start. Railway generates both and shows them in the **Mirabase** service's **Variables** tab. They stay the same across redeploys. The deployment logs do not print either key.

1. Open the **Mirabase** service, go to **Variables**, and copy `MIRABASE_AGENT_KEY`. Store it in your client's secret storage. This key can read and edit the default Space and work with memories.
2. Use `https://YOUR-DOMAIN/mcp` as the MCP server URL and `Authorization: Bearer YOUR_AGENT_KEY` as the header. Replace both placeholders. For REST, try `GET /v2/spaces/default` with the same header.
3. For administration only, copy `MIRABASE_ROOT_KEY` separately. Never give this key to an agent.

If you revoke or rotate one of these keys in Mirabase, a redeploy does not bring it back, and the value in Variables stops working. Use the replacement key instead. Changing `MIRABASE_ROOT_KEY` or `MIRABASE_AGENT_KEY` in Variables and redeploying replaces the current live key with that name.

To run the [web console](https://github.com/mirabase/mirabase/blob/v0.11.8/docs/sdks.md#the-console), set `MIRABASE_API_URL` to your Railway HTTPS origin and `MIRABASE_API_KEY` to your admin key (`MIRABASE_ROOT_KEY`) in a private local shell. Run `mirabase web --open`. Issue a separate scoped key for each additional client.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mirabase | `ghcr.io/mirabase/mirabase-engine:latest` | Web service |
| Embeddings | `ghcr.io/ggml-org/llama.cpp:server@sha256:9547102e04ebb17443c8251ee0dd7fddfe4ecfe5a770d8a8dfba6ad12abc84b0` | Database |
| Worker | `ghcr.io/mirabase/mirabase-engine:latest` | Worker |
| Postgres | `postgres:17-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Mirabase | 4010 | Public REST and MCP port. |
| `LLM_MODEL` | Mirabase | gpt-4.1-mini | Model served by the configured provider. |
| `LLM_API_KEY` | Mirabase | (secret) | Optional provider key. Leave disabled for local search only. |
| `LLM_BASE_URL` | Mirabase | https://api.openai.com/v1 | Optional OpenAI-compatible endpoint for answers and memory extraction. |
| `MIRABASE_PORT` | Mirabase | 4010 | API listener matching the Railway domain. |
| `MIRABASE_API_KEY` | Mirabase | (secret) | Internal operations token. Use the generated agent key for MCP. |
| `MIRABASE_ROOT_KEY` | Mirabase | - | Admin key for this deployment. Copy it from here. Never give it to an agent. |
| `MIRABASE_AGENT_KEY` | Mirabase | - | Agent key for MCP and REST on the default Space. Copy it from here. |
| `MIRABASE_EMBED_URL` | Mirabase | - | Internal Qwen endpoint. |
| `MIRABASE_DATABASE_URL` | Mirabase | - | Restricted Postgres role for queries and background jobs. |
| `MIRABASE_EMBED_API_KEY` | Mirabase | (secret) | Private model server token. |
| `MIRABASE_PUBLIC_BASE_URL` | Mirabase | - | External HTTPS origin used for file links. |
| `MIRABASE_API_KEY_SEAL_KEYS` | Mirabase | (secret) | Key that protects issued credentials. Back it up securely. |
| `MIRABASE_OBJECT_STORE_BUCKET` | Mirabase | - | Private bucket for original files. |
| `MIRABASE_OBJECT_STORE_ENDPOINT` | Mirabase | - | Railway S3 endpoint. |
| `MIRABASE_MIGRATION_DATABASE_URL` | Mirabase | - | Schema owner used only during startup. |
| `MIRABASE_OBJECT_STORE_KEY_SECRET` | Mirabase | (secret) | Keep stable for access to previously stored objects. |
| `MIRABASE_ACCOUNT_MEMORY_KEY_SECRET` | Mirabase | (secret) | Keep stable to preserve account memory identifiers. |
| `MIRABASE_OBJECT_STORE_ACCESS_KEY_ID` | Mirabase | - | Access identifier provided by Files. |
| `MIRABASE_OBJECT_STORE_SECRET_ACCESS_KEY` | Mirabase | (secret) | S3 secret provided by Files. |
| `PORT` | Embeddings | 8080 | Internal endpoint for embeddings and health checks. |
| `LLAMA_API_KEY` | Embeddings | (secret) | Private bearer token shared with Mirabase and Worker. |
| `LLAMA_ARG_THREADS` | Embeddings | 2 | CPU threads for the local Qwen embedding model. |
| `PORT` | Worker | 4010 | Private worker health endpoint. |
| `LLM_MODEL` | Worker | - | Use the same LLM_MODEL setting as the API. |
| `LLM_API_KEY` | Worker | (secret) | Use the same LLM_API_KEY setting as the API. |
| `LLM_BASE_URL` | Worker | - | Use the same LLM_BASE_URL setting as the API. |
| `API_READY_URL` | Worker | - | Wait for the API to finish database migrations. |
| `MIRABASE_API_KEY` | Worker | (secret) | Use the same MIRABASE_API_KEY setting as the API. |
| `MIRABASE_EMBED_URL` | Worker | - | Use the same MIRABASE_EMBED_URL setting as the API. |
| `MIRABASE_DATABASE_URL` | Worker | - | Use the same MIRABASE_DATABASE_URL setting as the API. |
| `MIRABASE_EMBED_API_KEY` | Worker | (secret) | Use the same MIRABASE_EMBED_API_KEY setting as the API. |
| `MIRABASE_PUBLIC_BASE_URL` | Worker | - | Use the same MIRABASE_PUBLIC_BASE_URL setting as the API. |
| `MIRABASE_API_KEY_SEAL_KEYS` | Worker | (secret) | Use the same MIRABASE_API_KEY_SEAL_KEYS setting as the API. |
| `MIRABASE_OBJECT_STORE_BUCKET` | Worker | - | Use the same MIRABASE_OBJECT_STORE_BUCKET setting as the API. |
| `MIRABASE_OBJECT_STORE_ENDPOINT` | Worker | - | Use the same MIRABASE_OBJECT_STORE_ENDPOINT setting as the API. |
| `MIRABASE_OBJECT_STORE_KEY_SECRET` | Worker | (secret) | Use the same MIRABASE_OBJECT_STORE_KEY_SECRET setting as the API. |
| `MIRABASE_ACCOUNT_MEMORY_KEY_SECRET` | Worker | (secret) | Use the same MIRABASE_ACCOUNT_MEMORY_KEY_SECRET setting as the API. |
| `MIRABASE_OBJECT_STORE_ACCESS_KEY_ID` | Worker | - | Use the same MIRABASE_OBJECT_STORE_ACCESS_KEY_ID setting as the API. |
| `MIRABASE_OBJECT_STORE_SECRET_ACCESS_KEY` | Worker | (secret) | Use the same MIRABASE_OBJECT_STORE_SECRET_ACCESS_KEY setting as the API. |
| `POSTGRES_DB` | Postgres | mirabase | Database for files, vectors and jobs. |
| `OWNER_PASSWORD` | Postgres | (secret) | Generated password for schema migrations. |
| `RUNTIME_PASSWORD` | Postgres | (secret) | Generated password for the restricted application role. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated administrator password for PostgreSQL. |

## Configuration

- **Start command:** `node -e 'const crypto = require("node:crypto"); const fs = require("node:fs"); const cp = require("node:child_process"); const pg = require("pg");  const TENANT = "main"; const ROOT_NAME = "railway-admin"; const AGENT_NAME = "default-agent"; const AGENT_CAPS = ["knowledge:read", "knowledge:write", "knowledge:answer", "memory:candidate", "memory:confirm"]; const TOKEN = /^mb_live_[A-Za-z0-9_-]{43}$/; const sleep = (ms) => new Promise((r) => setTimeout(r, ms)); const sha = (s) => crypto.createHash("sha256").update(s, "utf8").digest(); const log = (m) => console.log("[railway-keys] " + m);  (async () => {   const e = process.env;   Object.assign(e, { MIRABASE_HOST: "::", MIRABASE_PORT: "4010", MIRABASE_JOB_NOTIFY_DATABASE_URL: e.MIRABASE_DATABASE_URL, MIRABASE_DEVELOPER_API: "on", MIRABASE_OBJECT_STORE_REGION: "us-east-1", MIRABASE_OBJECT_STORE_DRIVER: "s3", MIRABASE_CAPTURE_ORIGIN_STORE: "object", MIRABASE_SEARCH_PROJECTION_STORE: "pg", MIRABASE_PG_DENSE_SEARCH: "on", MIRABASE_EMBEDDING: "local", MIRABASE_EMBED_MODEL: "qwen3-embedding-0.6b", MIRABASE_QUERY_EMBED_WAIT_MS: "6000", MIRABASE_EMBED_MAX_INFLIGHT: "2", MIRABASE_EMBED_BATCH_LIMIT: "8", MIRABASE_MEMORY_EVIDENCE: "on", MIRABASE_MEMORY_LINKING: "on", MIRABASE_MEMORY_PROFILE: "on", MIRABASE_KNOWLEDGE_MAP: "on", MIRABASE_EXPERIENCE: "on", MIRABASE_MEMORY_DREAMING: "on", MIRABASE_AUTO_DISTILL_DELAY_SECONDS: "30", MIRABASE_AUTO_SUMMARIZE_DELAY_SECONDS: "10" });   if (!e.LLM_API_KEY || e.LLM_API_KEY === "disabled") { delete e.LLM_API_KEY; delete e.LLM_MODEL; delete e.LLM_BASE_URL; }   e.MIRABASE_ROLE = "ingest,retriever";   const root = (e.MIRABASE_ROOT_KEY || "").trim();   const agent = (e.MIRABASE_AGENT_KEY || "").trim();   for (const [n, v] of [["MIRABASE_ROOT_KEY", root], ["MIRABASE_AGENT_KEY", agent]]) {     if (!TOKEN.test(v)) throw Error(n + " must look like mb_live_ followed by 43 letters, digits, - or _");   }   if (root === agent) throw Error("MIRABASE_ROOT_KEY and MIRABASE_AGENT_KEY must differ");   const ownerUrl = e.MIRABASE_MIGRATION_DATABASE_URL;   if (!ownerUrl) throw Error("MIRABASE_MIGRATION_DATABASE_URL missing");   const unpriv = process.getuid && process.getuid() === 0 ? { uid: 1000, gid: 1000 } : {};   try { fs.chownSync("/var/lib/mirabase", 1000, 1000); } catch {}    const wait = async (url) => { for (let n = 0; n < 150; n++) { try { if ((await fetch(url, { signal: AbortSignal.timeout(3000) })).ok) return; } catch {} await sleep(2000); } throw Error("startup timeout " + url); };    let migrated = false;   for (let i = 0; i < 35; i++) { const r = cp.spawnSync("node", ["dist/migrate.js"], { ...unpriv, stdio: "inherit" }); if (r.status === 0) { migrated = true; break; } await sleep(3000); }   if (!migrated) throw Error("migration");    const db = new pg.Client({ connectionString: ownerUrl, application_name: "railway-key-seed" });   await db.connect();   await db.query("SELECT set_config($1, $2, false)", ["mirabase.tenant", "*"]);   const q = async (sql, p = []) => (await db.query(sql, p)).rows;   const keyByToken = async (tok) => (await q("SELECT id, name, revoked_at FROM api_keys WHERE secret_hash = $1", [sha(tok)]))[0];   const adopt = async (id, tok) => { await db.query("UPDATE api_keys SET secret_hash = $2, prefix = $3, token_sealed = NULL, token_seal_kid = NULL WHERE id = $1", [id, sha(tok), tok.slice(0, 16)]); };    const principals = Number((await q("SELECT count(*) AS n FROM principals WHERE tenant = $1", [TENANT]))[0].n);   if (principals === 0) {     cp.execFileSync("node", ["dist/ops/developer-bootstrap-cli.js", "--tenant", TENANT, "--key-name", ROOT_NAME], { ...unpriv, env: { ...e, MIRABASE_DEVELOPER_BOOTSTRAP_DATABASE_URL: ownerUrl }, encoding: "utf8", stdio: "pipe" });     log("tenant bootstrapped");   }   if (await keyByToken(root)) {     log("root key already registered");   } else {     const cand = (await q("SELECT id FROM api_keys WHERE tenant = $1 AND name = $2 AND revoked_at IS NULL AND (expires_at IS NULL OR expires_at > now()) ORDER BY created_at LIMIT 1", [TENANT, ROOT_NAME]))[0];     if (cand) { await adopt(cand.id, root); log("root key set from MIRABASE_ROOT_KEY"); }     else log("WARNING: MIRABASE_ROOT_KEY is not registered and no live " + ROOT_NAME + " key exists; leaving keys unchanged");   }    const space = (await q("SELECT id FROM collections WHERE tenant = $1 AND is_default AND state = $2 ORDER BY created_at LIMIT 1", [TENANT, "active"]))[0];   if (!space) throw Error("default space missing");   let agentPrincipal = (await q("SELECT p.id FROM principals p JOIN api_keys k ON k.principal_id = p.id AND k.tenant = p.tenant WHERE p.tenant = $1 AND k.name = $2 ORDER BY k.created_at LIMIT 1", [TENANT, AGENT_NAME]))[0];   if (!agentPrincipal) {     const legacy = "/var/lib/mirabase/keys/actor.id";     let id = fs.existsSync(legacy) ? fs.readFileSync(legacy, "utf8").trim() : "";     if (id && !(await q("SELECT 1 FROM principals WHERE tenant = $1 AND id = $2", [TENANT, id])).length) id = "";     if (!id) {       const admin = (await q("SELECT id FROM principals WHERE tenant = $1 AND $2 = ANY(roles) ORDER BY created_at, id LIMIT 1", [TENANT, "tenant_admin"]))[0];       id = "prn_" + crypto.randomBytes(8).toString("hex");       await db.query("INSERT INTO principals (id, tenant, roles, capabilities, created_by) VALUES ($1, $2, $3::text[], $4::text[], $5)", [id, TENANT, ["agent"], AGENT_CAPS, admin ? admin.id : null]);       log("agent principal created");     }     agentPrincipal = { id };   }   await db.query("INSERT INTO space_acl (tenant, space_id, principal_id, role, write_mode) VALUES ($1, $2, $3, $4, $5) ON CONFLICT DO NOTHING", [TENANT, space.id, agentPrincipal.id, "editor", "direct"]);    if (await keyByToken(agent)) {     log("agent key already registered");   } else {     const cand = (await q("SELECT id FROM api_keys WHERE tenant = $1 AND name = $2 AND revoked_at IS NULL AND (expires_at IS NULL OR expires_at > now()) ORDER BY created_at LIMIT 1", [TENANT, AGENT_NAME]))[0];     if (cand) { await adopt(cand.id, agent); log("agent key set from MIRABASE_AGENT_KEY"); }     else if ((await q("SELECT 1 FROM api_keys WHERE tenant = $1 AND name = $2 LIMIT 1", [TENANT, AGENT_NAME])).length) log("agent key was revoked or rotated; not recreating it");     else {       const id = "key_" + crypto.randomBytes(8).toString("hex");       await db.query("INSERT INTO api_keys (tenant, id, principal_id, name, prefix, secret_hash, capabilities, allowed_space_ids, created_by) VALUES ($1, $2, $3, $4, $5, $6, $7::text[], $8::text[], $3)", [TENANT, id, agentPrincipal.id, AGENT_NAME, agent.slice(0, 16), sha(agent), AGENT_CAPS, [space.id]]);       await db.query("INSERT INTO principal_identities (issuer, subject, principal_id) VALUES ($2, $1, $3)", [id, "https://api-keys.mirabase.invalid", agentPrincipal.id]);       log("agent key created from MIRABASE_AGENT_KEY");     }   }   await db.end();    delete e.MIRABASE_MIGRATION_DATABASE_URL;   delete e.MIRABASE_ROOT_KEY;   delete e.MIRABASE_AGENT_KEY;   await wait(new URL("/health", e.MIRABASE_EMBED_URL));   const child = cp.spawn("node", ["dist/developer-server.js"], { stdio: "inherit", ...unpriv });   process.on("SIGTERM", () => child.kill("SIGTERM"));   process.on("SIGINT", () => child.kill("SIGINT"));   child.on("exit", (code) => process.exit(code ?? 1));   log("Keys are in the Railway Variables tab: MIRABASE_ROOT_KEY (admin) and MIRABASE_AGENT_KEY (agent)."); })().catch((err) => { console.error("Mirabase startup failed", err && err.message ? err.message : err); process.exit(1); }); '`
- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/mirabase`
- **Start command:** `/bin/sh -ec 'file=/models/qwen3-q8.gguf; valid(){ echo "06507c7b42688469c4e7298b0a1e16deff06caf291cf0a5b278c308249c3e439  $1" | sha256sum -c - >/dev/null 2>&1; }; if ! valid "$file"; then for mirror in https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/370f27d7550e0def9b39c1f16d3fbaa13aa67728 https://modelscope.cn/models/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/a6804f0dece24ece939f52ffa3316fd650ca1839; do if curl -fsSL --retry 2 --connect-timeout 12 -o "$file.tmp" "$mirror/Qwen3-Embedding-0.6B-Q8_0.gguf" && valid "$file.tmp"; then mv "$file.tmp" "$file"; break; fi; done; fi; valid "$file" || exit 1; exec /app/llama-server --model "$file" --host :: --port 8080 --alias qwen3-embedding-0.6b --embeddings --pooling last --parallel 1 --ctx-size 2048 --batch-size 2048 --ubatch-size 2048 --threads-batch "$LLAMA_ARG_THREADS"'`
- **Healthcheck:** `/health`
- **Volume:** `/models`
- **Start command:** `node -e '(async()=>{const e=process.env,cp=require("node:child_process"),sleep=ms=>new Promise(r=>setTimeout(r,ms)); Object.assign(e,{MIRABASE_HOST:"::",MIRABASE_PORT:"4010",MIRABASE_JOB_NOTIFY_DATABASE_URL:e.MIRABASE_DATABASE_URL,MIRABASE_DEVELOPER_API:"on",MIRABASE_OBJECT_STORE_REGION:"us-east-1",MIRABASE_OBJECT_STORE_DRIVER:"s3",MIRABASE_CAPTURE_ORIGIN_STORE:"object",MIRABASE_SEARCH_PROJECTION_STORE:"pg",MIRABASE_PG_DENSE_SEARCH:"on",MIRABASE_EMBEDDING:"local",MIRABASE_EMBED_MODEL:"qwen3-embedding-0.6b",MIRABASE_QUERY_EMBED_WAIT_MS:"6000",MIRABASE_EMBED_MAX_INFLIGHT:"2",MIRABASE_EMBED_BATCH_LIMIT:"8",MIRABASE_MEMORY_EVIDENCE:"on",MIRABASE_MEMORY_LINKING:"on",MIRABASE_MEMORY_PROFILE:"on",MIRABASE_KNOWLEDGE_MAP:"on",MIRABASE_EXPERIENCE:"on",MIRABASE_MEMORY_DREAMING:"on",MIRABASE_AUTO_DISTILL_DELAY_SECONDS:"30",MIRABASE_AUTO_SUMMARIZE_DELAY_SECONDS:"10"}); if(!e.LLM_API_KEY||e.LLM_API_KEY==="disabled"){delete e.LLM_API_KEY;delete e.LLM_MODEL;delete e.LLM_BASE_URL} const wait=async url=>{for(let n=0;n<150;n++){try{if((await fetch(url,{signal:AbortSignal.timeout(3000)})).ok)return}catch{}await sleep(2000)}throw Error("startup timeout")};const serve=options=>{let child=cp.spawn("node",["dist/developer-server.js"],{stdio:"inherit",...options});process.on("SIGTERM",()=>child.kill("SIGTERM"));child.on("exit",code=>process.exit(code??1))};e.MIRABASE_ROLE="worker";e.MIRABASE_WORKERS="2";e.MIRABASE_IDEMPOTENCY_SWEEP_BATCH_SIZE="100";e.MIRABASE_ORPHAN_UPLOAD_CLEANUP_INTERVAL_SECONDS="3600";e.MIRABASE_ORPHAN_UPLOAD_CLEANUP_BATCH_SIZE="100";await wait(e.API_READY_URL);serve({});})().catch(err=>{console.error("Mirabase startup failed",err.name,err.code||err.status||"");process.exit(1)})'`
- **Start command:** `/bin/sh -ec 'Q=$(printf "\047"); printf "%s\n" "\getenv owner OWNER_PASSWORD" "\getenv runtime RUNTIME_PASSWORD" "CREATE ROLE mirabase_owner LOGIN NOSUPERUSER NOBYPASSRLS PASSWORD :${Q}owner${Q}; CREATE ROLE mirabase_runtime LOGIN NOSUPERUSER NOBYPASSRLS PASSWORD :${Q}runtime${Q}; CREATE SCHEMA extensions; CREATE EXTENSION pg_trgm SCHEMA extensions; GRANT USAGE ON SCHEMA extensions TO mirabase_owner, mirabase_runtime; ALTER ROLE mirabase_owner SET search_path TO public, extensions; ALTER ROLE mirabase_runtime SET search_path TO public, extensions; ALTER SCHEMA public OWNER TO mirabase_owner;" > /docker-entrypoint-initdb.d/01-mirabase.sql; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mirabase)
