---
type: master-requirements
name: ix-ui
org: agent-ix
component_type: node-lib
tags:
  - design-system
  - semantic
implementation_language: typescript
depends_on: []
relationships:
  - target: "ix://agent-ix/ix-themes"
    type: "requires"
    cardinality: "1:1"
standards_alignment:
  - iso-iec-ieee-29148
  - ieee-828
title: "Master Requirements Specification"
---
# Master Requirements Specification
## IX UI — Shared semantic vocabulary

## 1. Purpose

The `@agent-ix/ix-ui-semantic` package lets renderers communicate phase states
and display consistent glyphs while retaining control over their own rendering.

## 2. Scope

The package provides TypeScript state and glyph types, canonical glyph mappings,
status dots and spinner frames. It has zero runtime dependencies. Application
code owns rendering, styling, redraw timing, prompts and command dispatch.

## 3. System Overview

The package exports types and constants from `packages/semantic/src`. Consumers
include terminal and web renderers. The web design system lives in ix-themes.
The [retirement record](../retirement.md) names the native CLI replacements
and identifies the withdrawn requirements for the historical Ink renderer.

## 4. Requirements Architecture

[StR-001](stakeholder/StR-001-consistent-terminal-design-language.md) covers
consistent state meanings. [StR-002](stakeholder/StR-002-zero-dep-semantic-vocabulary.md)
covers independent use. [US-001](usecase/US-001-consume-phase-state-types.md)
covers the typed import. The [seven semantic requirements](functional/semantic/index.md)
define the package contract.

## 5. Verification Strategy

Run the semantic package build and Vitest cases for exported types, glyphs,
spinner frames and runtime dependencies. The historical matrix records the
former workspace and does not define coverage for new changes.

## 6. References

- ISO/IEC/IEEE 29148 for requirements engineering.
- IEEE 828 for configuration management.
- [Public package contract](../packages/semantic/README.md).
