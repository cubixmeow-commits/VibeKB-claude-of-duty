---
id: subsystem-ownership-contract
type: decision
title: Subsystem directory ownership and no cross-imports
summary: Each subsystem owns one directory and must be reached only via ctx.get — never by import — so parallel agents cannot clobber each other.
status: active
verification: verified-from-source
updated: 2026-07-26
functionality: [register-subsystems, boot-game]
files: [ARCHITECTURE.md, src/core/registry.js, src/main.js]
alternatives: [Allow cross-imports with code review, Monolithic engine module]
---

## Context
The repository was built by many agents in parallel. Without isolation, edits collide.

## Decision
Own your directory; fetch peers at runtime with `ctx.get(id)`; declare `static deps`.

## Consequences
Dependency graph is explicit. Accidental tight coupling shows up as missing deps or event protocol changes instead of silent import graphs.
