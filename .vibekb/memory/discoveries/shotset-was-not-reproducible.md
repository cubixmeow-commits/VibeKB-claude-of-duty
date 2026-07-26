---
id: shotset-was-not-reproducible
type: discovery
title: Shared-page shotset leaks make imagediff unusable
summary: Reusing one page across 11 shots leaked particles/decals/exposure — baseline.mjs isolates pages for bit-identical captures.
verification: reported-by-developer
updated: 2026-07-26
functionality: [capture-deterministic-shots, gate-visual-regressions]
files: [README.md, tools/baseline.mjs, tools/shotset.mjs]
changed_model: true
---

## Evidence
README tooling section. Use baseline for gates; shotset only for fast critic review.
