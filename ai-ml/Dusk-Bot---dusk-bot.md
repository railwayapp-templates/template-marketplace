# Deploy Dusk Bot on Railway

Grok Bot alternative: AI helpers with memory, routines and a browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dusk-bot)

## About

Dusk Bot is a team of AI helpers you talk to from your browser, phone or the
desktop app. Each bot has its own job, chat, memory and browser, runs routines
on a schedule, and works with the Claude, ChatGPT or Grok subscription you
already pay for, or your own API key. This template runs the Dusk Bot server
on Railway so your bots keep working while your laptop is closed.

> **License: personal and noncommercial use only.** Dusk Bot is
> source-available under the PolyForm Noncommercial License 1.0.0, not an open
> source license. You may run it for personal, hobby, research or other
> noncommercial purposes. Using it at or for a business, inside a product, or
> as a commercial service needs a separate paid work license from Dusk Bot.
> Read https://dusk.bot/license before you deploy, and make sure your use is
> covered. This template is not made or endorsed by Dusk Bot.
>
> Required Notice: Copyright 2026 dusk bot. Commercial use requires a separate
> license: https://dusk.bot/license

This template runs Dusk Bot's own published server image
(`ghcr.io/duskbotai/duskbot`, pinned to v0.2.40) as one Railway service with a
persistent volume. Nothing in the image is changed. A small boot script,
stored in the `DUSK_BOOT` variable, does the Railway-specific work:

- fixes the ownership of the Railway volume, then runs everything as the
  image's unprivileged user
- clears the data lock a previous deployment left behind, so redeploys start
  cleanly
- runs the front proxy that Dusk Bot's own Docker setup gets from Caddy. Every
  request from the internet is marked as remote, so it needs a signed-in
  session. Only processes inside the container are trusted as the owner.

First boot takes about a minute. Chats, memory, routines, engine sign-ins and
sessions live on the volume and survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dusk Bot | `ghcr.io/duskbotai/duskbot:v0.2.40` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port the public domain targets (the boot's edge proxy). Leave as is. |
| `DUSK_BOOT` | // Dusk Bot on Railway: boot + edge, run from the DUSK_BOOT variable by
//   /bin/bash -c "cd /app && node -e 'eval(process.env.DUSK_BOOT)'; exit 1"
// against the UNMODIFIED upstream image (no wrapper image is built or shipped).
//
// Mode "boot" (no argument, as root via RAILWAY_RUN_UID=0):
//   chown the root-owned Railway volume to maus, then start the edge and the
//   server as maus and exit when either dies, so Railway restarts the unit.
// Mode "edge" (argument "edge", as maus):
//   the reverse proxy upstream's Caddy is in its Compose stack. The server only
//   binds 127.0.0.1 and trusts session-less loopback callers as its OWNER, so
//   every request from outside MUST arrive with forwarded headers, which make
//   the server treat it as remote and demand a session (docs/self-hosting.md,
//   "Putting a proxy in front"). Client-sent forwarded headers are replaced.
//
// bash (not node) is PID 1 and stays the parent: it reaps the bots' browser
// processes that get orphaned, the job upstream gives `init: true`.

const { spawn, execFileSync } = require("child_process");
const http = require("http");
const net = require("net");

const APP_PORT = Number(process.env.DUSK_PORT || 8799);
const HOOK_PORT = Number(process.env.DUSK_WEBHOOK_PORT || 8800);
const PORT = Number(process.env.PORT || 8080);
const mode = process.argv[1];

function forwarded(req) {
  const h = { ...req.headers };
  for (const k of Object.keys(h)) {
    if (k.startsWith("x-forwarded-") || k === "forwarded" || k === "x-real-ip") delete h[k];
  }
  // Railway's edge names the client in X-Real-IP; take it from the original
  // request only after deleting everything else a client could have sent.
  const realIp = req.headers["x-real-ip"];
  const client = (typeof realIp === "string" && realIp.trim()) || req.socket.remoteAddress || "unknown";
  const proto = req.headers["x-forwarded-proto"] === "https" ? "https" : "http";
  h["x-forwarded-for"] = client;
  h["x-forwarded-proto"] = proto;
  h["x-real-ip"] = client;
  return h;
}

function target(url) {
  return url && url.startsWith("/hooks/") ? HOOK_PORT : APP_PORT;
}

function edge() {
  const server = http.createServer((req, res) => {
    const up = http.request(
      { host: "127.0.0.1", port: target(req.url), method: req.method, path: req.url, headers: forwarded(req) },
      (r) => {
        res.writeHead(r.statusCode || 502, r.headers);
        res.flushHeaders();
        r.pipe(res);
      },
    );
    up.on("error", () => {
      if (!res.headersSent) res.writeHead(502, { "content-type": "text/plain" });
      res.end("dusk bot is starting\n");
    });
    req.pipe(up);
  });
  server.on("upgrade", (req, socket, head) => {
    const up = net.connect(target(req.url), "127.0.0.1", () => {
      const h = forwarded(req);
      let raw = `${req.method} ${req.url} HTTP/1.1\r\n`;
      for (const [k, v] of Object.entries(h)) {
        for (const one of Array.isArray(v) ? v : [v]) raw += `${k}: ${one}\r\n`;
      }
      up.write(raw + "\r\n");
      if (head && head.length) up.write(head);
      up.pipe(socket);
      socket.pipe(up);
    });
    up.on("error", () => socket.destroy());
    socket.on("error", () => up.destroy());
  });
  // SSE and long polls: no idle cut-offs on the edge.
  server.requestTimeout = 0;
  server.timeout = 0;
  server.keepAliveTimeout = 65_000;
  // "::" is dual-stack in Node: Railway dials over IPv6, its healthcheck over IPv4.
  server.listen(PORT, "::", () => console.log(`[railway-edge] :${PORT} -> 127.0.0.1:${APP_PORT} (/hooks/* -> ${HOOK_PORT})`));
}

// Upstream's lease refuses a record from "another machine", and every Railway
// deploy or restart is a new container (new pid namespace) on the same volume,
// so the previous container's lease bricked every boot after the first. A
// Railway volume attaches to one service and its deploys never overlap, so at
// this point (before the server starts) any record is stale: the same call
// upstream's own cloud makes on its locked volume (prepareCloudHomeData ->
// clearRecordsFromOtherMachines, server/cloud-home-start.ts). Names from
// electron/legacy-names.mjs.
function clearStaleLeases() {
  const fs = require("fs");
  const path = require("path");
  const dir = process.env.DUSK_DATA_DIR || "/data/.duskbot";
  const lease = "openmausbot-server.lease";
  let names = [];
  try { names = fs.readdirSync(dir); } catch { return; }
  const stale = [
    path.join(dir, lease),
    path.join(dir, ".openmausbot-server-child", lease),
    ...names.filter((n) => n.startsWith(`${lease}.reap-`)).map((n) => path.join(dir, n)),
  ];
  for (const p of stale) {
    try { fs.unlinkSync(p); console.log(`[railway-boot] cleared stale lease ${p}`); } catch {}
  }
}

function boot() {
  if (process.getuid() === 0) {
    execFileSync("chown", ["-R", "maus:maus", "/data"]);
  }
  clearStaleLeases();
  const env = { ...process.env, HOME: "/data", USER: "maus", LOGNAME: "maus" };
  delete env.DUSK_BOOT; // the server and every engine inherit env; keep it short
  const asMaus = (cmd, args) =>
    process.getuid() === 0
      ? spawn("setpriv", ["--reuid=maus", "--regid=maus", "--init-groups", cmd, ...args], { env, stdio: "inherit" })
      : spawn(cmd, args, { env, stdio: "inherit" });
  const children = [
    asMaus("node", ["-e", process.env.DUSK_BOOT, "edge"]),
    asMaus("node", ["dist-server/server-launcher.js"]),
  ];
  const stop = (why) => {
    console.log(`[railway-boot] ${why}; stopping so Railway restarts the service`);
    for (const c of children) c.kill("SIGTERM");
    setTimeout(() => process.exit(1), 5000).unref();
  };
  children.forEach((c, i) => c.on("exit", (code, sig) => stop(`${i ? "server" : "edge"} exited (${sig || code})`)));
  for (const s of ["SIGTERM", "SIGINT"]) process.on(s, () => stop(s));
}

if (mode === "edge") edge();
else boot();
 | Railway glue for the unmodified upstream image: volume ownership, stale lease cleanup, and the edge proxy that marks every outside request as remote. Do not edit. |
| `DUSK_PUBLIC_URL` | - | Public address used in pairing links. Set to your custom domain if you add one. |
| `DUSK_SIGNIN_EMAILS` | - | Your email. Open the app URL, choose Sign in with your email, and enter the code dusk.bot emails you. Add more addresses (comma-separated) or @yourdomain.com later. |
| `DUSK_ANTHROPIC_API_KEY` | (secret) | Optional. An Anthropic API key every Claude bot runs on, billed per token. Skip it to sign in with your Claude or ChatGPT subscription, or add keys later in Settings. |
| `DUSK_ENVIRONMENT_LABEL` | - | This server's name in the app and on phones. |
| `DUSK_WEBHOOK_PUBLIC_URL` | - | Public address printed on webhook URLs (/hooks/... is reachable without a session; each hook has its own secret). |

## Configuration

- **Start command:** `/bin/bash -c "cd /app && node -e 'eval(process.env.DUSK_BOOT)'; exit 1"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dusk-bot)
