# Deploy Node.js + Express Starter on Railway

Deploy a minimal Node.js + Express web app with HTTPS in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodejs-express-starter)

## About

![Node.js logo](https://raw.githubusercontent.com/nodejs/nodejs.org/main/apps/site/public/static/logos/nodejsDark.svg)

Node.js is the JavaScript runtime behind millions of web apps, with **122,000+ GitHub stars**, and Express is its most popular web framework. This template deploys a minimal Node.js + Express app to Railway with HTTPS in about a minute. Heroku's always-on Basic dyno costs $7/month — a small Node app on Railway typically runs for a few dollars a month, and you get the full code to build on.

---

A production Node app needs a process that stays up, a port the platform can route to, HTTPS, logs and a way to redeploy on every push. On a VPS that's PM2, Nginx and Certbot; on serverless platforms it's a rewrite into functions with time limits.

On Railway, the app runs as a normal long-lived Node process: WebSockets, background timers and streaming responses all work. Railway injects `PORT`, the app already reads `process.env.PORT`, and every push to your fork redeploys automatically.

**It's a starter, not an app.** You get a clean Express skeleton to extend. There's no database or authentication included, and the container filesystem resets on each deploy, so store data in a database or a Railway volume.

Typical cost: **~$1–5/month** in Railway usage for a small app, within the $5 Hobby plan. Heroku charges $5 for an Eco dyno that sleeps when idle and $7 for one that stays up; Render's free tier spins down after 15 minutes without traffic.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nodejs | [alphasecio/nodejs](https://github.com/alphasecio/nodejs) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the Express server listens on. Railway routes the public domain here. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** HTML, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/nodejs-express-starter)
