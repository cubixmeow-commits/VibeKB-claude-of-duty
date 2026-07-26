---
id: deployment
type: system
title: Deployment & local run
summary: Local Vite dev server on 127.0.0.1:5173; production static build via vite build; no cloud backend. VibeKB static understanding site publishes separately from /docs.
updated: 2026-07-26
---

## Run the game

```bash
npm install
npm run dev          # http://127.0.0.1:5173
npm run build        # dist/
npm run preview      # port 4173
```

## Capture

```bash
node tools/capture.mjs --shot=hero --out=shots/hero.png
node tools/baseline.mjs --out=shots/base
node tools/imagediff.mjs ...
```

Requires Playwright browsers. Vite must bind IPv4 (`vite.config.js`).

## VibeKB static guide

Generated to repository-root `/docs` for GitHub Pages (`Deploy from branch → /docs`). Independent of the game build.
