# Deploy OpenSign (Official Images) on Railway

Open source DocuSign alternative. Sign PDFs and collect e-signatures

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opensign-official-images)

## About

OpenSign is an open source e-signature platform and DocuSign alternative. Upload a PDF, DOCX or image, place signature, date and text fields, sign it yourself or send it to others, and get back a digitally signed PDF with an audit trail and a completion certificate.

This template runs OpenSign v3.3.0 from the project's own Docker images, pinned by digest, as four services:

- **OpenSign**: a small Caddy proxy and the only public service. It serves the web app on `/` and the API on `/api`, all on one domain, the same layout as upstream's Docker Compose file.
- **Frontend**: the OpenSign web app.
- **Server**: the OpenSign API (Parse Server). It includes LibreOffice for DOCX to PDF conversion. Uploaded and signed documents live on this service's volume.
- **MongoDB**: the database, with its own volume.

Nothing needs to be filled in to deploy. Secrets are generated for you, and a signing certificate is created on first boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Server | `opensign/opensignserver@sha256:c4c5d3a0935dd9dd2753e17e944217dbb4f40e48698281daf1cbace28b4381d5` | Database |
| MongoDB | `ghcr.io/railwayapp-templates/mongo-ha/mongo:8.0` | Database |
| OpenSign | `caddy:2.11.9-alpine` | Web service |
| Frontend | `opensign/opensign@sha256:ff2e639820d7fe12f4099103399f4c3220d6873dedba14aed9a899fcd38781f5` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Server | 8080 | API port. Keep 8080: the server calls itself on localhost:8080. |
| `APP_ID` | Server | opensign | Parse application id. Must match the web app, which uses opensign. |
| `NODE_ENV` | Server | production | Node environment. |
| `SMTP_HOST` | Server | - | Optional. Your SMTP provider's host, for example smtp.resend.com. |
| `SMTP_PASS` | Server | - | Optional. SMTP password or API key. |
| `SMTP_PORT` | Server | - | Optional. SMTP port. 465 uses TLS, any other port uses STARTTLS. |
| `USE_LOCAL` | Server | true | Store documents on this service's volume. Set to false and fill the DO_* variables to use S3 compatible storage instead. |
| `MASTER_KEY` | Server | - | Parse master key. Full access to all data, keep it secret. |
| `PFX_BASE64` | Server | - | Optional. Base64 of your own PKCS#12 (.pfx/.p12) document signing certificate. Leave empty to use a self-signed one created on first boot. |
| `SERVER_URL` | Server | - | Public API URL. If you add a custom domain, set this to https://YOUR_DOMAIN/api/app. |
| `MONGODB_URI` | Server | - | MongoDB connection string on the private network. |
| `PARSE_MOUNT` | Server | /app | Path the Parse API is mounted on. Do not change. |
| `PASS_PHRASE` | Server | - | Pass phrase of the signing certificate. If you bring your own PFX_BASE64, set this to its pass phrase. |
| `SMTP_ENABLE` | Server | - | Optional. Set to true to send email through your own SMTP provider (Resend, Postmark, SES and so on). Outbound SMTP needs a Railway Pro plan. |
| `OPENSIGN_BOOT` | Server | # OpenSign Server boot, run by the Server service's start command:
#   /bin/sh -c "printenv OPENSIGN_BOOT > /tmp/boot.sh && exec /bin/sh /tmp/boot.sh"
# Railway discards the image ENTRYPOINT and has no init containers, so this is
# where first-boot setup lives. POSIX sh, idempotent, no nested double quotes
# needed in the start command.
#
# Document signing needs a PKCS#12 certificate (PFX_BASE64 + PASS_PHRASE);
# upstream crashes the sign call without one. If the deployer brings none, make
# a self-signed one ONCE and keep it on the volume, so every document this
# deployment signs carries the same certificate across restarts and redeploys.
set -eu
cd /usr/src/app

CERT_DIR=/usr/src/app/files/files/.opensign-cert
CERT=$CERT_DIR/selfsigned.pfx
PASS_PHRASE=${PASS_PHRASE:-}
export PASS_PHRASE

if [ -z "${PFX_BASE64:-}" ]; then
  mkdir -p "$CERT_DIR"
  # Reuse the stored cert only if the current PASS_PHRASE still opens it.
  if [ -s "$CERT" ] && openssl pkcs12 -in "$CERT" -noout -passin "pass:$PASS_PHRASE" >/dev/null 2>&1; then
    echo "[boot] using stored self-signed signing certificate"
  else
    [ -s "$CERT" ] && echo "[boot] stored certificate does not open with PASS_PHRASE, replacing it"
    echo "[boot] generating self-signed signing certificate (no PFX_BASE64 set)"
    TMP=$(mktemp -d)
    openssl req -x509 -newkey rsa:2048 -nodes -sha256 -days 3650 \
      -subj "/CN=${OPENSIGN_CERT_NAME:-OpenSign self-hosted}" \
      -keyout "$TMP/key.pem" -out "$TMP/cert.pem" >/dev/null 2>&1
    # 3DES/SHA1 PKCS#12: the encoding node-forge (used by @signpdf/signer-p12) reads reliably.
    openssl pkcs12 -export -inkey "$TMP/key.pem" -in "$TMP/cert.pem" \
      -keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES -macalg sha1 \
      -passout "pass:$PASS_PHRASE" -out "$CERT.tmp"
    mv "$CERT.tmp" "$CERT"
    rm -rf "$TMP"
  fi
  PFX_BASE64=$(base64 -w0 "$CERT")
  export PFX_BASE64
fi

# First-admin bootstrap fix for upstream v3.3.0. The /addadmin page creates the
# user (POST /users) and then calls the addadmin function, but v3.3.0's addadmin
# throws "An account already exists for this email." for any existing user, so
# no fresh install can create its admin (upstream 27ecf3f removed the master-key
# loginAs there). Adopt the existing account instead, WITHOUT returning a
# session for it: the page already holds its own session from step 1, and
# addadmin itself still refuses once an admin exists. Exact-string replace; a
# no-op if upstream changes the line.
node -e '
const fs = require("fs"), f = "cloud/parsefunction/AddAdmin.js";
const bad = "throw new Parse.Error(Parse.Error.DUPLICATE_VALUE, \x27An account already exists for this email.\x27);";
const s = fs.readFileSync(f, "utf8");
if (s.includes(bad)) { fs.writeFileSync(f, s.replace(bad, "return { id: userRes.id };")); console.log("[boot] patched first-admin bootstrap (upstream v3.3.0 bug)"); }
'

exec node index.js
 | Boot script run by the start command. Creates a self-signed signing certificate on first boot if PFX_BASE64 is empty, then starts the server. |
| `SMTP_USERNAME` | Server | (secret) | Optional. SMTP login. Defaults to SMTP_USER_EMAIL if empty. |
| `MAILGUN_DOMAIN` | Server | - | Optional. Your verified Mailgun sending domain. |
| `MAILGUN_SENDER` | Server | - | Optional. Sender address on your Mailgun domain. |
| `MAILGUN_API_KEY` | Server | (secret) | Optional. Your Mailgun API key. Used when SMTP_ENABLE is not true. |
| `SMTP_USER_EMAIL` | Server | - | Optional. Sender address for SMTP mail, on a domain your provider has verified. |
| `MONGOHOST` | MongoDB | - | Railway Private Domain Name. |
| `MONGOPORT` | MongoDB | 27017 | MongoDB Port. |
| `MONGOUSER` | MongoDB | - | Mongodb user. |
| `MONGO_URL` | MongoDB | - | Private URL to connect to MongoDB. |
| `MONGOPASSWORD` | MongoDB | (secret) | Root password. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Root user password, set during initialization. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | User created during initialization, given the root role. |
| `PORT` | OpenSign | 8080 | Port Caddy listens on. The public domain targets it. |
| `CADDYFILE` | OpenSign | {
	admin off
	auto_https off
	servers {
		trusted_proxies static 0.0.0.0/0 ::/0
		client_ip_headers X-Forwarded-For X-Real-IP
	}
}

:{$PORT} {
	handle /caddyhealth {
		respond "ok" 200
	}
	handle_path /api/* {
		reverse_proxy {$SERVER_UPSTREAM}
	}
	handle {
		reverse_proxy {$FRONTEND_UPSTREAM}
	}
}
 | Caddy config, written to /etc/caddy/Caddyfile at boot. Routes /api/* to Server and the rest to Frontend. |
| `SERVER_UPSTREAM` | OpenSign | - | OpenSign API on the private network. |
| `FRONTEND_UPSTREAM` | OpenSign | - | OpenSign web app on the private network. |
| `HOST` | Frontend | :: | Bind address. :: answers on IPv6 and IPv4. |
| `PORT` | Frontend | 3000 | Port the static web server listens on. |
| `NODE_ENV` | Frontend | production | Node environment. |

## Configuration

- **Start command:** `/bin/sh -c "printenv OPENSIGN_BOOT > /tmp/boot.sh && exec /bin/sh /tmp/boot.sh"`
- **Healthcheck:** `/app/health`
- **Volume:** `/usr/src/app/files/files`
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`
- **Start command:** `/bin/sh -c "printenv CADDYFILE > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile"`
- **Healthcheck:** `/caddyhealth`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "cd /usr/src/app && exec ./entrypoint.sh node server.cjs"`
- **Healthcheck:** `/`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/opensign-official-images)
