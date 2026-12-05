# Deploy School Hiring Starter on Railway

Teacher-hiring starter app for the Build with Claude Code workshop

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/school-hiring-starter)

## About

School Hiring Starter is a mini teacher-recruitment app for school founders and principals, built to be extended by talking to Claude Code. Candidates apply with a CV and a 60-second recorded intro; staff review them in a simple hiring desk with Claude built in.

The app is a single Node.js service with no npm dependencies. Applications, CVs and recordings are saved to a Railway volume mounted at `/data`, so they survive redeploys. Your Anthropic API key stays on the server: browsers call `/api/ai` and the server adds the key. Staff screens are protected by an admin password you choose.

To deploy:
1. Paste your `ANTHROPIC_API_KEY` (from platform.claude.com; buy a small amount of credit and keep auto-reload off).
2. Choose an `ADMIN_PASSWORD` you'll remember.
3. Click **Deploy**, then open your app's link → **Settings** → enter your admin password.
4. Open `/apply` on your phone and apply as a test candidate.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| school-hiring-starter | [vardan-kabra/school-starter](https://github.com/vardan-kabra/school-starter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DATA_DIR` | /data | where the data will get stored |
| `ADMIN_PASSWORD` | (secret) | Choose a password for the staff screens |
| `ANTHROPIC_API_KEY` | (secret) | Your super secret Anthropic API key from platform.claude.com |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters · **Languages:** JavaScript, Python, CSS, HTML

[View on Railway →](https://railway.com/deploy/school-hiring-starter)
