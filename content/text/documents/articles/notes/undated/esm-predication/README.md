# Predication Inference Engine

A post-Shannon computer that performs logical inference via categorical morphisms over the bilattice-valued predication algebra.
Four npm packages under `@561-group/*`, coordinated as a monorepo via npm workspaces.

## The packages

- **[`@561-group/predication-algebra`](./packages/predication-algebra/)** — the pure algebra.
  Bilattice 2⊗2, claims, fibers, the five morphism classes.
  Stateless; no I/O.
- **[`@561-group/predication-algebra-model`](./packages/predication-algebra-model/)** — a model of the algebra.
  The stateful runtime that settles claims through the morphism cascade.
  Historically PAM.
- **[`@561-group/predication-algebra-model-filesystem-server`](./packages/predication-algebra-model-filesystem-server/)** — backs a model with a unix filesystem.
  Directory walk, content-addressed blob store, format projectors, snapshot + delta replay.
- **[`@561-group/predication-algebra-model-context-protocol-server`](./packages/predication-algebra-model-context-protocol-server/)** — exposes a model over MCP.
  JSON-RPC transport, content-addressed senders, the dispatch pipeline.

## Quickstart

```bash
cd engine
npm install                   # sets up workspace symlinks for the four packages
npm test --workspaces         # runs all tests
./start.sh                    # boots the MCP server against the 561 repo root
```

For a code-first tutorial, see [`docs/getting-started.md`](./docs/getting-started.md).

## Development

See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Documentation

- **Usage docs live with each package** — each `packages/<name>/docs/` has guides and runnable examples specific to that package.
- **Engine-level docs** — cross-cutting design and decisions — live in [`docs/`](./docs/README.md):
  - [Principles](./docs/architecture/principles.md) — the ten load-bearing design commitments
  - [Layering](./docs/architecture/layering.md) — package graph + where things live
  - [ADRs](./docs/adr/README.md) — Architecture Decision Records
- **The paper** — the mathematical foundation — is at [`library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md`](../library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md).

## License

MIT.
See [`LICENSE`](./LICENSE).
