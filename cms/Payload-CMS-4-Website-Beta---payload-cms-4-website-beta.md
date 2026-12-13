# Deploy Payload CMS 4 Website (Beta) on Railway

One-click Payload 4 website: blog, comments, SEO and MCP for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/payload-cms-4-website-beta)

## About

Launch your own website, blog or content platform with **Payload CMS 4**, the open-source CMS built on Next.js, with PostgreSQL and file storage preconfigured on Railway. One click gives you a live website and an admin panel where your team can write and publish, plus a codebase and a CMS that both connect to AI. No setup, no vendor lock-in, and no development skills required to get started.
**Updated to Payload v4.0.0-beta.14 ✅ 12th December 2026** (This template will supersede the popular: [Payload 3 template](https://github.com/rpuls/payload-3-boilerplate) but is currently beta)

### Video demo and tutorial
[![Watch the Payload CMS demo](https://img.youtube.com/vi/zD3xPXQdVCc/maxresdefault.jpg)](https://www.youtube.com/watch?v=zD3xPXQdVCc)
Click ☝️ to play on YouTube

This template deploys a complete **Payload CMS 4** website on Railway in one click: the Payload admin panel and a Next.js frontend in a single service, a **PostgreSQL** database and a private **Railway Bucket** for uploaded images. Database migrations run automatically on every start, and everything is wired together for you. After the deploy, open `/admin`, create your account (the first one is always the admin), and seed demo pages, posts and comments with one click. You can be writing your first page a few minutes after deploying.

**Why use a CMS when AI can build a website from scratch?** An AI agent can generate a good-looking website in an afternoon. What it gives you is code, and every text change, new page or blog post means another prompt and another deploy. Most of the people who write for a business are not developers and don't want to be. Payload solves this with two layers, and you can change both without limits:

- **Layer 1: the code.** A clean, typed Payload 4 and Next.js project you own completely. Ask a coding agent to turn it into whatever your business needs: a company website, a magazine, a documentation hub, a member portal or a full platform. The repo includes an `AGENTS.md` guide and a Playwright end-to-end test suite, so AI agents can change it safely.
- **Layer 2: the CMS.** A visual editor where anyone writes and publishes directly on the website, the way people are used to from WordPress, with drafts, versions, scheduled publishing and live preview. There are no deploys and no prompts, which makes it ideal for employees and colleagues who are not ready for AI tooling yet.

**AI-native on both layers.** The CMS has a built-in **MCP server** (`/api/mcp`), so ChatGPT, Claude, Cursor and other AI clients can draft posts and pages or moderate comments. ChatGPT connects by signing in with your own account on the site's login and consent page; other clients can use a personal API key. Every agent works with exactly the permissions of the person it acts for, and everyone can see and revoke the apps connected to their account. This separates responsibilities cleanly:
- editors and their AI assistants write and publish content, but cannot change how the site is built;
- a few admins or engineers set the architecture in the code;
- AI agents can draft and edit, but never delete posts or pages.

**You own everything.** Payload is MIT-licensed open source. Your content lives in a standard PostgreSQL database and your files in S3-compatible storage. Nothing ties you to Railway or to any vendor, and you can move your site, your data and your code anywhere that runs Node.js and Postgres, any day. Hosting costs a few dollars a month instead of an enterprise CMS subscription. Payload is widely used and well documented, and this template is built to be read by AI, so most questions you would once have taken to a support desk an AI assistant can now answer for you.

### Payload guide and walkthrough
Read the guide on FUNKYTON: [Payload CMS: deploy your own open-source website builder on Railway](https://funkyton.com/payload-cms/)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Payload-4 | [rpuls/payload-4-boilerplate](https://github.com/rpuls/payload-4-boilerplate) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Payload-4 | 3000 | Web app listening port |
| `S3_BUCKET` | Payload-4 | - | Bucket region, from the Railway Bucket |
| `S3_REGION` | Payload-4 | - | S3 API endpoint of the Railway Bucket |
| `S3_ENDPOINT` | Payload-4 | - | Postgres connection string, from the Postgres service |
| `DATABASE_URL` | Payload-4 | - | Random secret that signs logins, generated on deploy |
| `PAYLOAD_SECRET` | Payload-4 | (secret) | Bucket access key, from the Railway Bucket |
| `S3_ACCESS_KEY_ID` | Payload-4 | - | Bucket secret key, from the Railway Bucket |
| `S3_SECRET_ACCESS_KEY` | Payload-4 | (secret) | Public URL of the site, used for links, SEO and previews |
| `NEXT_PUBLIC_SERVER_URL` | Payload-4 | - | Port the app listens on; must match the public domain's port |
| `POSTGRES_DB` | Postgres | railway | Private connection string used by the Payload service |
| `DATABASE_URL` | Postgres | - | Database superuser name |
| `POSTGRES_USER` | Postgres | (secret) | How many days the generated SSL certificate is valid |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Seconds the old deployment keeps running during a redeploy |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/payload-cms-4-website-beta)
