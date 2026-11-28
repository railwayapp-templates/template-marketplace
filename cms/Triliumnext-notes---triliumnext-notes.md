# Deploy Triliumnext-notes on Railway

Triliumnext-notes production deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/triliumnext-notes)

## About

TriliumNext is a powerful, open-source hierarchical note-taking and personal knowledge base application designed for building large personal and team knowledge graphs. It serves as an open-source alternative to Notion, Evernote, and Obsidian with built-in sync, rich text editing, code editing with syntax highlighting, and end-to-end encryption.

This template deploys the production-ready TriliumNext Notes container on Railway with zero manual configuration. Persistent storage is isolated on a dedicated volume to keep your notes, attachments, and revisions safe across redeployments, and SSL encryption is automatically terminated at the platform edge.

TriliumNext organizes notes into arbitrary deep hierarchical trees with multi-parenting, allowing notes to live in multiple contexts simultaneously:
- **Hierarchical Knowledge Graph:** Organize structured notes, documentation, code snippets, and mind maps.
- **Fast Search & Attributes:** Instant full-text search, metadata tagging, and customizable relations.
- **Code & Markdown Support:** Rich-text WYSIWYG editor alongside markdown math, mermaid diagrams, and executable code notes.
- **Dedicated Persistent Volume:** Mounted at `/home/node/trilium-data` to safeguard your SQLite database and document history.
- **Zero-Ops Cloud Hosting:** Pre-configured port binding on 8080 with automated health checks and platform SSL certificates.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| trilium | `triliumnext/trilium:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/trilium-data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/triliumnext-notes)
