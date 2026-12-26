---
id: StR-001
title: "Shared Phase Meanings Across Renderers"
type: StR
relationships:
  - target: "ix://agent-ix/ix-ui/spec/functional/semantic/FR-001"
    type: "satisfied_by"
    cardinality: "1:N"
  - target: "ix://agent-ix/ix-ui/spec/functional/semantic/FR-003"
    type: "satisfied_by"
    cardinality: "1:N"
---

## Stakeholder Need

Renderers using the semantic package SHALL use the same phase vocabulary
and the corresponding entries of `PHASE_GLYPHS`.

## Rationale

A reader should recognize the same phase across tools and display formats.

## Context

Each renderer owns its layout and color choices. The shared model supplies
the phase names, printable labels, glyphs and animation flags.

## Validation Criteria

| ID | Criteria | Validation |
|----|----------|------------|
| StR-001-VC-1 | Every PhaseState value has a glyph, a plain label and an animation flag in the exported map. | Test |
| StR-001-VC-2 | A renderer can import the phase vocabulary without a terminal library. | Test |

