# Deploy ONLYOFFICE Docs on Railway

Edit Word, Excel and PowerPoint files together in your own web apps.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/onlyoffice-document-server)

## About

![ONLYOFFICE logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/onlyoffice.svg)

ONLYOFFICE Docs is an open source **online office suite and document server**. It gives your web apps browser-based editors for text documents, spreadsheets, presentations and PDFs, with strong compatibility with Microsoft Word, Excel and PowerPoint formats, real-time co-editing, comments, track changes and version history. You connect it to a host app such as Nextcloud, ownCloud, Seafile, Moodle or your own software, and that app stores the files while ONLYOFFICE handles editing. The Community Edition is AGPL-3.0 licensed, the DocumentServer repository has about 7,100 GitHub stars, and v10.0 shipped in October 2026. This template runs the official image on Railway with JWT signing turned on, a stable generated secret, and a persistent volume for the document cache. Microsoft 365 Business Standard costs about $14 per user per month. ONLYOFFICE Docs on Railway costs about $15–25/month for the server.

---

Teams that self-host their files with Nextcloud or similar tools still want to open a spreadsheet in the browser and edit it together, the way they would in Microsoft 365 or Google Docs. ONLYOFFICE Docs adds that editing layer, while your files stay in your own storage.

**Document editor.** Rich text editing with styles, tables, images, footnotes, tables of contents, mail merge, track changes and comparison, saved as DOCX or ODT.

**Spreadsheet editor.** Formulas, pivot tables, charts, conditional formatting, filters, data validation and macros, saved as XLSX or ODS.

**Presentation editor.** Slides with transitions, animations, themes and presenter view, saved as PPTX or ODP.

**PDF editor and forms.** Edit PDFs, annotate them, and build fillable forms that others fill in from a link.

**Co-editing.** Fast and strict co-editing modes, comments with mentions, track changes, version history and built-in chat.

**Plugins and macros.** Add plugins such as translators and AI helpers, and automate work with JavaScript macros.

**Format fidelity.** Office Open XML is the native format, so DOCX, XLSX and PPTX files keep their layout when they go back to Microsoft Office users.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| onlyoffice-docs | [gridalpha/onlyoffice-docs-railway](https://github.com/gridalpha/onlyoffice-docs-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port Railway probes and routes |
| `JWT_HEADER` | Authorization | Header carrying the token |
| `JWT_SECRET` | (secret) | Signs host application requests |
| `JWT_ENABLED` | true | Reject unsigned requests |
| `JWT_IN_BODY` | false | Token in request body instead |
| `WOPI_ENABLED` | false | WOPI discovery for WOPI hosts |
| `GENERATE_FONTS` | true | Rebuild font list at boot |
| `EXAMPLE_ENABLED` | false | Bundled test manager, unauthenticated |
| `METRICS_ENABLED` | false | StatsD metrics output |
| `PLUGINS_ENABLED` | true | Editor plugins and macros |
| `NGINX_ACCESS_LOG` | false | Keep access log off the log stream |
| `SECURE_LINK_SECRET` | (secret) | Signs cached-file download URLs |
| `ALLOW_META_IP_ADDRESS` | false | Block cloud metadata endpoints |
| `NGINX_WORKER_PROCESSES` | 2 | nginx worker processes |
| `ALLOW_PRIVATE_IP_ADDRESS` | true | Fetch documents over private network |
| `NGINX_WORKER_CONNECTIONS` | 4096 | Connections per nginx worker |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/mnt/onlyoffice`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/onlyoffice-document-server)
