---
id: self-maintenance-loop
type: diagram
title: Agent maintenance loop
summary: How an agent should keep this repository's VibeKB model honest after code changes — detect drift, update records, validate, regenerate /docs.
diagram_type: code-architecture
group: runtime
svg: self-maintenance-loop.svg
functionality: [boot-game, capture-deterministic-shots, gate-visual-regressions]
files: [.vibekb/manifest.json, .vibekb/work/handoff.md, ARCHITECTURE.md]
status: implemented
verification: verified-from-source
provenance: Describes the VibeKB maintenance workflow applied to this repository; not a game runtime path.
last_verified: 2026-07-26
uncertainty: Exact vibekb CLI UX may change with VibeKB upgrades; follow installed reference docs.
updated: 2026-07-26
---

## What am I looking at?

The maintenance loop for the **understanding layer** of this repo (not the FPS frame loop).

## Why it matters

The game code can change without this model noticing. Agents must re-check provenance, update affected functionality, validate, and regenerate `/docs`.

## What is uncertain

This diagram is intentionally picture-only (no topology) — it documents process, not a runtime call graph.
