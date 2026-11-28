# Deploy Jantt on Railway

Interactive JSON Gantt planning with drag-and-drop and critical paths

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jantt)

## About

Jantt is an interactive JSON Gantt chart engine and project planning workspace for turning declarative schedule data into editable timelines. It combines drag-and-drop task management, dependency visualization, critical path analysis, multiple zoom scales, Kanban and checklist views, project health analytics, and client-side export tools in a browser-ready interface.

Railway hosts Jantt as a single Docker image containing the compiled Vite playground and an nginx web server. The image is built ahead of deployment, and Railway supplies a public HTTPS domain with simple service configuration and health visibility.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| jantt | `xiaosong233/jantt-railway:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/jantt)
