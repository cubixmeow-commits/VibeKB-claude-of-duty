---
id: ai-garrison-in-capture-mode
type: assumption
title: Deterministic capture may skip or reduce the AI garrison
summary: AiSystem exposes forcePopulate because capture/deterministic runs do not always spawn the full enemy set.
confidence: high
verification: inferred-from-source
updated: 2026-07-26
functionality: [spawn-drive-ai, capture-deterministic-shots]
files: [src/ai/index.js]
next_check: Run a capture shot that expects enemies; confirm whether forcePopulate is required.
---

## Basis
`forcePopulate` flag and comments in `src/ai/index.js` about deterministic capture runs.
