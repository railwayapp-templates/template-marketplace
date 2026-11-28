# Deploy Vite + React + TypeScript Starter on Railway

Deploy a Vite + React + TypeScript app with HTTPS in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vite-react-typescript)

## About

![Vite logo](https://vitejs.dev/logo.svg)

Vite is the fast frontend build tool with **83,000+ GitHub stars**, and React is the UI library with **251,000+**. This template deploys a React 19 + TypeScript app built with Vite to Railway with HTTPS. Vercel Pro and Netlify Pro both start at $20/month — a frontend on Railway usually costs a few dollars a month, with room to add an API and database in the same project.

---

A Vite app compiles to static files, so hosting is mostly about running the build on each push and serving `dist/` fast over HTTPS. Frontend platforms do that well, but the frontend then lives apart from your backend and database, and free tiers carry usage or commercial limits.

On Railway, Railpack detects Vite, runs the production build and serves the output, and your API, Postgres or Redis can sit in the same project on the private network.

**It's a frontend starter.** There's no backend or routing library included. Environment variables used in the browser must start with `VITE_` and are baked in at build time, so redeploy after changing them.

Typical cost: **under $5/month** on Railway for most frontends, within the $5 Hobby plan. Vercel's Hobby plan is non-commercial, and Pro is $20 per developer seat; Netlify Pro is $20/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| React Frontend | [brody192/vite-react-template](https://github.com/brody192/vite-react-template) | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** CSS, TypeScript, JavaScript, HTML

[View on Railway →](https://railway.com/deploy/vite-react-typescript)
