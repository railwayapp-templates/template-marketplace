# Deploy Dossier - self-hosted Teal and Huntr alternative on Railway

AI job tracker that tailors your resume per job

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dossier-self-hosted-teal-and-huntr-alter)

## About

Dossier is a private job search app for one person. You fill in your profile once. For each job, you paste the job post, see how well you match, and get a tailored resume and cover letter as PDFs. A board tracks every application from draft to offer. It is an open-source, self-hosted alternative to Teal and Huntr, so your career history stays in your own database.

Dossier (https://dossier.aien.me) is an open-source (AGPL-3.0) app. The web app, the AI job queue, the PDF printer and the nightly backups all run in one container, and Postgres stores your data. This template runs the official Dossier image, unchanged, next to a Postgres 18 database that is only reachable on the private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Dossier | `ghcr.io/aientech/dossier:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | dossier | Database name. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for each deploy. |
| `TZ` | Dossier | UTC | Your time zone, for example Europe/Berlin. Dates and the nightly backup at 03:00 follow it. |
| `PORT` | Dossier | 3000 | Port of the app. The public URL points here. |
| `DATABASE_URL` | Dossier | - | Postgres connection on the private network. Set by the template. |
| `DOSSIER_SECRET` | Dossier | (secret) | Encrypts sessions and the API keys you save in the app. Generated. Do not change it later, or you must enter saved keys again. |
| `DOSSIER_LOGIN_PASSWORD` | Dossier | (secret) | Your sign-in password. Generated for you. Copy it from here after the deploy. To change it, edit it and redeploy. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'set -e; if [ -z "$DOSSIER_LOGIN_PASSWORD$DOSSIER_PASSWORD" ]; then echo "DOSSIER_LOGIN_PASSWORD is empty. Set it in Variables, then redeploy."; exit 1; fi; chown node:node /data; DOSSIER_PASSWORD="$(node -e "const c=require(\"crypto\"),n=require(\"net\"),e=process.env,u=new URL(e.DATABASE_URL),t=()=>new Promise(r=>{const s=n.connect(+u.port||5432,u.hostname,()=>{s.destroy();r(1)});s.on(\"error\",()=>r(0))});(async()=>{while(!(await t())){console.error(\"Waiting for Postgres\");await new Promise(r=>setTimeout(r,2000))}if(e.DOSSIER_PASSWORD)return console.log(e.DOSSIER_PASSWORD);const s=c.createHmac(\"sha256\",e.DOSSIER_SECRET).update(\"login-salt\").digest().subarray(0,16),h=c.argon2Sync(\"argon2id\",{message:e.DOSSIER_LOGIN_PASSWORD,nonce:s,memory:19456,passes:2,parallelism:1,tagLength:32});console.log(\"argon2id:m=19456,t=2,p=1:\"+s.toString(\"base64url\")+\":\"+h.toString(\"base64url\"))})()")"; export DOSSIER_PASSWORD HOME=/home/node; unset DOSSIER_LOGIN_PASSWORD; exec setpriv --reuid=node --regid=node --init-groups ./start.sh'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dossier-self-hosted-teal-and-huntr-alter)
