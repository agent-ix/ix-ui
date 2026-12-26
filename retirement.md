# Retire the Ink renderer while keeping the semantic vocabulary

AGE-2382 slice G applies [FR-206](https://github.com/agent-ix/ix-cli/blob/main/spec/functional/host/FR-206-retire-typescript-packages.md)
only to `@agent-ix/ix-ui-cli`. Keep this draft on hold until the Rust default
switch, rollback window closure and recorded owner clearance. First attach
migration tests or an explicit drop decision for the former ix host, local
and elements packages, ix-cli-core and each maintained direct or transitive
consumer. Slice E must have completed. Record each tested revision and
installed graph on AGE-2382 before removing the source.

## Requirement disposition

The [previous specification](https://github.com/agent-ix/ix-ui/tree/250dface9050e4e28e69a30311220e470bd64dcb/spec)
and [former matrix](history/ink-test-matrix.md) preserve the original identifiers.

| Scope | Disposition |
| --- | --- |
| `functional/cli` FR-001 through FR-010 and FR-016 | Withdraw the Ink renderer, components, hooks, entry point and theme API. The Rust ix host uses its ix-ui crate for terminal output. ix-cli-kit provides stream and exit handling for other native commands. |
| `non-functional/cli` NFR-001 through NFR-003 | Withdraw the Ink redraw timing, stdout ownership and shared JSX style constraints with the renderer. |
| US-002 through US-004 | Withdraw the npm progress table, framing and centralized Ink theming stories. Each native renderer owns its presentation. |
| StR-001 | Keep the shared phase vocabulary and glyphs. Withdraw the terminal framing and Ink import criteria. |
| StR-002, US-001 and `functional/semantic` FR-001 through FR-007 | Keep the dependency-free vocabulary, its API and its tests. |

## Notice for owner review only

Scope covers every published version of `@agent-ix/ix-ui-cli`.

> Use the ix-ui crate in the Rust ix host and ix-cli-kit for native commands. The Ink renderer has no npm replacement. @agent-ix/ix-ui-semantic remains supported.

Obtain a dated registry decision before any notice. Preserve exact-version
installation for historical consumers. Check that a pinned old CLI installs
and that the current semantic package installs without a warning. Keep
`agent-ix/ix-ui` active for the semantic package.
