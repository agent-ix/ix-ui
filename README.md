# @agent-ix/ix-ui

[![Discord](https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/k8DVhuYBR2)

[**@agent-ix/ix-ui-semantic**](./packages/semantic) provides shared TypeScript
phase states, glyphs and spinner frames. Renderers map these values to their
own output. The package has zero runtime dependencies.

```text
npm install @agent-ix/ix-ui-semantic
```

For native terminal commands, use the Rust [ix-ui crate](https://github.com/agent-ix/ix-cli/tree/main/crates/ix-ui)
in the ix host and [ix-cli-kit](https://github.com/agent-ix/ix-cli-kit) for common
CLI behavior. The [retirement record](retirement.md) describes the migration
from the published Ink renderer. The shared package remains available to web
and terminal clients.

## Development

pnpm workspace monorepo — commands run recursively across packages from the repo root:

```bash
make install        # install all workspace dependencies
make build          # build all packages (Vite)
make test           # test all packages
make lint           # eslint + prettier check
make format         # prettier format
```

```
packages/    # publishable libraries (semantic)
scripts/     # build tooling
```

## License

MIT — see [LICENSE](./LICENSE).
