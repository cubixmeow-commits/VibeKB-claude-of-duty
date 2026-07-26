---
id: current
type: current-work
title: Current AI work
summary: Completed first VibeKB install and source-traced model for Claude of Duty; generating static /docs snapshot for GitHub Pages.
status: completed
verification_state: verified-from-source
updated: 2026-07-26
objective: Install VibeKB, model the FPS from source, validate, and publish a static understanding site to /docs.
affected_functionality: [boot-game, render-hdr-frame, light-viewmodel, prewarm-shaders, capture-deterministic-shots]
expected_files: [.vibekb/, docs/, .cursor/rules/vibekb.mdc]
data_impact: None on game runtime storage; adds repository knowledge files and static docs only.
risks: Model claims must stay source-honest; must not modify gameplay source; /docs must be subpath-safe.
---

## Plan
1. Install via official `vibekb install` (done).
2. Populate functionality-first model from `src/` and tools (done).
3. Validate with `vibekb check` + topology tests.
4. Generate `/docs` via `VIBEKB_DOCS_OUT`.
