---
id: three-only-dependency
type: constraint
title: Runtime dependency is three only
summary: No new npm runtime deps; no CDN art/audio/models — the game must run offline from code.
status: active
verification: verified-from-source
updated: 2026-07-26
functionality: [boot-game, forge-procedural-materials, synthesize-audio]
files: [ARCHITECTURE.md, package.json]
---

## Source
ARCHITECTURE.md hard rule #3. DevDependencies (vite, playwright, pngjs) are tooling-only.
