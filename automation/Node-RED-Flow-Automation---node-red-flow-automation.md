# Deploy Node-RED Flow Automation on Railway

Node-RED with a generated login; flows and palette nodes kept on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/node-red-flow-automation)

## About

Node-RED is a low-code, flow-based tool for wiring together APIs, devices and online services. This template runs the official Node-RED 5.0.10 image with a generated editor login, an encrypted credential store and a volume that keeps your flows and installed nodes.

The template deploys one Node-RED service with a 5,000 MB volume at `/data`. Sign in as `admin` with the generated `NODE_RED_PASSWORD` from the service's Variables tab. Node-RED's own login protects the editor and the whole admin API; endpoints you build with HTTP In nodes stay reachable for webhooks. Flows, encrypted flow credentials and nodes you install from the palette are written to the volume, so they survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Node-RED | `nodered/node-red:5.0.10@sha256:3622786c15b6f57f61bf1d0ece59d06a18b742c5c8955f588d189b6bee8dc97d` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for schedules such as Inject node repeats. |
| `PORT` | 1880 | Node-RED listener and public domain target port. |
| `NODE_RED_PASSWORD` | (secret) | Generated editor and admin API password. Moved out of the environment before Node-RED starts and kept only as a bcrypt hash. |
| `NODE_RED_USERNAME` | (secret) | Editor and admin API username. |
| `NODE_RED_SETTINGS_JS` | // Node-RED settings for the Railway template. The start command writes this
// file from NODE_RED_SETTINGS_JS on every boot. It loads /data/settings.js
// when the volume has one, otherwise the upstream default settings, then
// enforces the generated editor login and credential encryption key.
const fs = require("fs");
const bcrypt = require("/usr/src/node-red/node_modules/bcryptjs");
const env = process.env;
const custom = "/data/settings.js";
const base = require(fs.existsSync(custom) ? custom : "/usr/src/node-red/node_modules/node-red/settings.js");
// The start command moves the secrets out of the environment into these files
// (0600, owned by node-red) before Node-RED starts; read them once and delete them.
const secretDir = "/tmp/node-red-secrets";
function takeSecret(file, name) {
  const path = secretDir + "/" + file;
  if (!fs.existsSync(path)) return env[name] || "";
  const value = fs.readFileSync(path, "utf8");
  fs.unlinkSync(path);
  return value;
}
const username = env.NODE_RED_USERNAME || "";
const password = takeSecret("password", "NODE_RED_PASSWORD");
const credentialSecret = takeSecret("credential-secret", "NODE_RED_CREDENTIAL_SECRET");
try { fs.rmdirSync(secretDir); } catch (err) { /* already gone */ }
delete env.NODE_RED_PASSWORD;
delete env.NODE_RED_CREDENTIAL_SECRET;
delete env.NODE_RED_SETTINGS_JS;
if (!/^[A-Za-z0-9._-]{1,64}$/.test(username) || password.length < 16 || credentialSecret.length < 16) {
  console.error("Node-RED refused to start: set NODE_RED_USERNAME, a NODE_RED_PASSWORD of 16+ characters and a NODE_RED_CREDENTIAL_SECRET of 16+ characters.");
  process.exit(64);
}
module.exports = Object.assign({}, base, {
  uiPort: Number(env.PORT || 1880),
  flowFile: "flows.json",
  credentialSecret: credentialSecret,
  adminAuth: {
    type: "credentials",
    users: [{ username: username, password: bcrypt.hashSync(password, 10), permissions: "*" }]
  }
}); | Settings module written at boot. Loads /data/settings.js if present, then enforces the login and credential key. |
| `NODE_RED_CREDENTIAL_SECRET` | (secret) | Generated key that encrypts flow credentials in /data/flows_cred.json. Moved out of the environment before Node-RED starts; changing it makes stored credentials unreadable. |

## Configuration

- **Start command:** `/bin/sh -ec 'test -n "$NODE_RED_SETTINGS_JS" || { echo "NODE_RED_SETTINGS_JS is empty" >&2; exit 64; }; printf "%s\n" "$NODE_RED_SETTINGS_JS" >/tmp/railway-settings.js; grep -q adminAuth /tmp/railway-settings.js || { echo "NODE_RED_SETTINGS_JS must configure adminAuth" >&2; exit 64; }; rm -rf /tmp/node-red-secrets; mkdir -m 700 /tmp/node-red-secrets; printf "%s" "${NODE_RED_PASSWORD:-}" >/tmp/node-red-secrets/password; printf "%s" "${NODE_RED_CREDENTIAL_SECRET:-}" >/tmp/node-red-secrets/credential-secret; chmod 600 /tmp/node-red-secrets/password /tmp/node-red-secrets/credential-secret; unset NODE_RED_PASSWORD NODE_RED_CREDENTIAL_SECRET; cd /usr/src/node-red; run="export HOME=/usr/src/node-red; exec node node_modules/node-red/red.js --userDir /data --settings /tmp/railway-settings.js"; if [ "$(id -u)" = 0 ]; then chown node-red:node-red /data; chown -R node-red:node-red /tmp/node-red-secrets; exec su -p -s /bin/sh node-red -c "$run"; fi; eval "$run"'`
- **Healthcheck:** `/auth/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/node-red-flow-automation)
