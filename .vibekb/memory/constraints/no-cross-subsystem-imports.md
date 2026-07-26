---
id: no-cross-subsystem-imports
type: constraint
title: No cross-subsystem module imports
summary: Subsystems must not import each other's modules; runtime lookup only.
status: active
verification: verified-from-source
updated: 2026-07-26
functionality: [register-subsystems]
files: [ARCHITECTURE.md]
---

## Source
ARCHITECTURE.md hard rule #2.

## Consequences
Keeps ownership enforceable and init order honest via `static deps`.
