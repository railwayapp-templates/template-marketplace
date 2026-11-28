# Deploy craft-suite on Railway

16 open-source apps in your browser, Claude-ready, with a private cloud.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/craft-suite)

## About

Deploy an entire open-source creative and office suite in one click. Sixteen apps, rebuilt from scratch in Rust and compiled to WebAssembly, run entirely in your browser. Claude can drive them over MCP, and Craft Cloud gives your copy a private library backed by Neon.

| Path | App | An open alternative to |
| --- | --- | --- |
| /photocraft/ | PhotoCraft | Photoshop: layers, masks, PSD import, GPU compositing |
| /lightcraft/ | LightCraft | Lightroom: photo library, RAW developer, batch export |
| /vectorcraft/ | VectorCraft | Illustrator: paths, typography, SVG and PDF export |
| /figcraft/ | FigCraft | Figma: frames, auto layout, components, prototypes |
| /designcraft/ | DesignCraft | InDesign: spreads, threaded text, IDML and PDF/X export |
| /filmcraft/ | FilmCraft | Premiere: timeline editing, color grading, codecs |
| /effectcraft/ | EffectCraft | After Effects: layers, keyframes, expressions, render queue |
| /soundcraft/ | SoundCraft | A DAW: multitrack mixing, plugins, MIDI, video sync |
| /wordcraft/ | WordCraft | Word: styles, tables, track changes, .docx |
| /gridcraft/ | GridCraft | Excel: 500+ functions, pivot tables, charts, .xlsx |
| /deckcraft/ | DeckCraft | PowerPoint: themes, layouts, transitions, .pptx |
| /pdfcraft/ | PdfCraft | Acrobat: combine, split, annotate, fill forms, encrypt |
| /cadcraft/ | CADCraft | AutoCAD: command line, snaps, layers, DXF |
| /materialcraft/ | MaterialCraft | Substance Designer: node-graph PBR materials |
| /texturecraft/ | TextureCraft | Substance Painter: 3D texture painting, smart materials |
| /craft-anything/ | Craft Anything | Studies an app; a coding agent builds a new one |

The root URL serves a portal page linking to every app.

The template deploys three services. **craft-suite** is nginx serving the apps as static WASM files, precompressed with immutable caching. **craft-relay** is a small Node MCP relay that lets Claude drive the apps in your browser. **craft-cloud** is Craft Cloud, a private file library with a volume at /data. nginx forwards /relay/ and /cloud/ to them over Railway's private network, so everything lives on one address. Visitors to your site keep saving locally in their browser; only the owner's account uses the cloud. Chrome or Edge is recommended (WebGPU).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| craft-suite | [derekcheungsa/craft-suite-railway](https://github.com/derekcheungsa/craft-suite-railway) | Web service |
| craft-cloud | [derekcheungsa/craft-suite-railway](https://github.com/derekcheungsa/craft-suite-railway) (root: /cloud) | Database |
| craft-relay | [derekcheungsa/craft-suite-railway](https://github.com/derekcheungsa/craft-suite-railway) (root: server) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MCP_TOKEN` | (secret) | - |
| `BRIDGE_TOKEN` | (secret) | - |
| `CLAUDE_CODE_CONNECT` | - | Paste into a terminal to connect Claude Code to this relay. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/healthz`
- **Volume:** `/data`

**Category:** Other · **Languages:** JavaScript, HTML, TypeScript, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/craft-suite)
