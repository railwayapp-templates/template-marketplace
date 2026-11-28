# Deploy Gas Town on Railway

Multi-agent coding workspace: a Mayor coordinating Claude Code agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gas-town)

## About

[Gas Town](https://github.com/gastownhall/gastown) is a multi-agent workspace for coding agents. A Mayor agent breaks work into beads (issues) and convoys, and dispatches worker agents (polecats, crew, witnesses, a refinery) that run Claude Code in tmux sessions against your git repositories, with state tracked in a Dolt database.

This template builds the official Gas Town image (`Dockerfile`, based on Docker's Claude Code sandbox image with Go, Dolt, beads and tmux) and runs it as an always-on workspace:

- The Gas Town HQ at /gt and the agent home folder (Claude Code login, git and gh credentials) on a persistent volume
- The `gt dashboard` web UI on your public domain, behind HTTP Basic auth with a generated password
- `gt install` runs on every start, like the upstream Docker setup, and the beads database is migrated to the installed `bd` version
- Agents run as the unprivileged `agent` user

The first build takes several minutes.

**After deploy:**

1. Open https://YOUR-RAILWAY-DOMAIN and sign in as GASTOWN_DASHBOARD_USER with GASTOWN_DASHBOARD_PASSWORD from the service Variables tab.
2. Open a shell in the container with the Railway CLI: `railway ssh`, then `cd /gt`.
3. Sign in to Claude Code once: run `claude` and follow the login. The session is stored on the volume.
4. Optional: `gh auth login` for private GitHub repositories.
5. Add a project and start the town: `gt rig add myproject https://github.com/you/repo.git`, `gt enable`, `gt up --restore`, then `gt mayor attach` to talk to the Mayor.
6. Watch agents, convoys and merge queues in the dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gas Town | [gastownhall/gastown](https://github.com/gastownhall/gastown) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Public port of the password-protected proxy in front of the dashboard. |
| `GIT_USER` | (secret) | Name used for git and Dolt commits made by Gas Town. Set your own. |
| `GIT_EMAIL` | gastown@users.noreply.github.com | Email used for git and Dolt commits. Set your own. |
| `IS_SANDBOX` | 1 | Tells Gas Town it runs in a container (same as the upstream docker-compose.yml). |
| `GASTOWN_BOOT` | set -e
cd /
sudo mkdir -p /data/gt /data/home
sudo chown agent:agent /data /data/gt /data/home
if [ ! -f /data/home/.gastown-seeded ]; then cp -a /home/agent/. /data/home/ && touch /data/home/.gastown-seeded; fi
if [ ! -L /gt ]; then sudo rm -rf /gt && sudo ln -s /data/gt /gt; fi
if [ ! -L /home/agent ]; then sudo rm -rf /home/agent && sudo ln -s /data/home /home/agent; fi
export HOME=/home/agent
/app/docker-entrypoint.sh true
cd /gt
chmod 700 /gt/.beads 2>/dev/null || true
BD_ALLOW_REMOTE_MIGRATE=1 bd migrate schema || true
bd config set routing.mode explicit || true
echo "[railway] bd $(bd version 2>&1 | head -1); routing.mode=$(bd config get routing.mode 2>&1 | tail -1)"
(while true; do gt dashboard --bind 127.0.0.1 --port "${GASTOWN_DASHBOARD_INTERNAL_PORT:-8081}" || true; sleep 3; done) &
exec node -e "$GASTOWN_AUTH_PROXY" | Readable start script: keeps /gt and /home/agent on the volume, runs the upstream entrypoint (gt install), migrates the beads database, then starts the dashboard and the auth proxy. |
| `GASTOWN_AUTH_PROXY` | const http = require("http"), crypto = require("crypto");
const PORT = Number(process.env.PORT || 8080), UPSTREAM = Number(process.env.GASTOWN_DASHBOARD_INTERNAL_PORT || 8081);
const USER = process.env.GASTOWN_DASHBOARD_USER || "admin", PASS = process.env.GASTOWN_DASHBOARD_PASSWORD || "";
if (PASS.length < 12) { console.error("GASTOWN_DASHBOARD_PASSWORD must be at least 12 characters"); process.exit(1); }
const expected = crypto.createHash("sha256").update("Basic " + Buffer.from(USER + ":" + PASS).toString("base64")).digest();
const authorized = (h) => crypto.timingSafeEqual(crypto.createHash("sha256").update(h || "").digest(), expected);
http.createServer((req, res) => {
 if (req.url === "/healthz") { res.writeHead(200); return res.end("ok"); }
 if (!authorized(req.headers.authorization)) {
 res.writeHead(401, { "WWW-Authenticate": 'Basic realm="Gas Town", charset="UTF-8"' });
 return res.end("Authentication required");
 }
 const headers = { ...req.headers }; delete headers.authorization;
 const up = http.request({ host: "127.0.0.1", port: UPSTREAM, method: req.method, path: req.url, headers }, (r) => {
 res.writeHead(r.statusCode, r.headers); r.pipe(res);
 });
 up.on("error", () => { if (!res.headersSent) res.writeHead(502); res.end("Gas Town dashboard is starting, retry in a few seconds"); });
 req.pipe(up);
}).listen(PORT, "0.0.0.0", () => console.log("Gas Town auth proxy on :" + PORT + " -> 127.0.0.1:" + UPSTREAM)); | Readable Node.js script for the HTTP Basic auth proxy in front of the dashboard. |
| `GASTOWN_DASHBOARD_USER` | (secret) | Username for the dashboard login (HTTP Basic auth). |
| `GASTOWN_DASHBOARD_PASSWORD` | (secret) | Generated dashboard password. The dashboard can run gt commands, so it is never exposed without it. |
| `GASTOWN_DASHBOARD_INTERNAL_PORT` | 8081 | Loopback port of the gt dashboard behind the proxy. |

## Configuration

- **Start command:** `/bin/bash -c "exec /bin/bash -c \"$GASTOWN_BOOT\""`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Go, Shell, JavaScript, Go Template, CSS, HTML, Python, Makefile, TypeScript, Dockerfile, Nix

[View on Railway →](https://railway.com/deploy/gas-town)
