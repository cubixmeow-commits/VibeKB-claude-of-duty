---
id: storage
type: system
title: Storage
summary: No application database or account storage — persistence is limited to git-tracked source, ignored capture PNG output, and browser memory for the live session.
updated: 2026-07-26
---

## Persistence mechanisms

| Store | What | Notes |
|---|---|---|
| Git repository | Source of truth for code/model | Application behavior |
| `shots/` (gitignored) | Capture PNGs | Regenerated via tools; can be huge |
| `dist/` (gitignored) | Vite production build | `npm run build` |
| Browser RAM / GPU | Live game state | Lost on refresh |
| Web Audio graph | Runtime audio nodes | Requires user gesture |

## Explicitly absent

localStorage / sessionStorage / indexedDB / cookies for game state — not used in `src/` gameplay paths (source search).
