# Contributing

Guide for making changes to the 561 monorepo.

## Setup

Requires Node 22+ (for active `import.meta`, JSON import assertions, and the `node:test` runner).

```bash
git clone <repo>
cd 561
npm install     # one command at the root; sets up workspace symlinks
```

## Repository layout

- `packages/` — the four npm packages, all under the `@561-group/*` scope.
  See [`docs/architecture/layering.md`](./docs/architecture/layering.md).
- `docs/` — architecture docs, ADRs, guides.
  See [`docs/README.md`](./docs/README.md).
- `library/`, `operations/`, `science/` — the 561 Group's operational records; consumed by the substrate when it runs over this repo.
- `start.sh` — boots the MCP server against this repo.
- `.mcp.json` — MCP client configuration.

## Running tests

Per package:
```bash
cd packages/predication-algebra-model && npm test
```

All packages:
```bash
npm test --workspaces --if-present
```

We use Node's built-in test runner (`node --test`) — no external test framework.

## Running the MCP server

Against this repo:
```bash
./start.sh
```

Against another directory:
```bash
node packages/predication-algebra-model-context-protocol-server/server.js --root /path/to/some/dir
```

The server listens for JSON-RPC messages on stdin.
Piping newline-delimited messages is the easiest way to drive it for testing.

## Making changes

Before changing code in `packages/`, read [`docs/architecture/principles.md`](./docs/architecture/principles.md).
The ten principles are load-bearing.
If a change you're making seems to violate one, stop and ask whether the principle needs to change (rare, requires an ADR) or whether the code is wrong (common).

For architecture decisions, write an ADR under `docs/adr/NNNN-title.md`.
See [`docs/adr/README.md`](./docs/adr/README.md) for the template.

### Adding a morphism class

Morphism classes are in `packages/predication-algebra/morphisms/`.
A morphism module exports `{ name, declarations, applyForClaim, sourcePredicates, TRIGGER_PREDICATES, parseDeclaration }`.
See any existing morphism for the shape.

Before adding a new class, name the structure in the paper that justifies it.
Theorem 2 says specialization, inversion, and composition exhaust fiber homomorphisms; Corollary 1 adds the residuated-pair lift (fusion, implication).
A sixth class would have to fit one of these frames or be an explicit exception (like constraint detection, which isn't a fiber-functor morphism but a pattern detector over the geometry).

Don't forget to add the new module to the `morphisms` array in `packages/predication-algebra/index.js`.

### Adding a format projector

See [`docs/architecture/projectors.md § Adding a new format`](./docs/architecture/projectors.md#adding-a-new-format).

### Adding an event reducer

Domain reducers live in the projector package that owns the event type.
To add a new event type:

1. Pick a channel (existing or new) and an op name.
2. Write the reducer in the owning package — a pure function `(workingModel, event, context) → workingModel`.
3. Register it in the package's `index.js` via `eventLog.registerReducer(channel, op, fn)`.
4. Emit events of this type from somewhere that will be required before any replay runs.

## Code style

- **Prefer small, pure functions** over classes.
  The existing codebase is functional in style.
- **Name things for what they are, not what they currently do.** `format-projection.js` instead of `frontmatter-write-back.js`.
- **Documentation goes with the code.** Each package has a README; complex files have a top-of-file docstring explaining role and invariants.
  Keep the docstrings honest — if code drifts from docstring, fix one of them.
- **No `console.log` in production code.** Use `process.stderr.write` for operational logging (visible in MCP server output) and nothing for library code.

## The paper

If you're making changes that touch the algebra or the morphism classes, you are also making a claim about the math.
[`library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md`](../library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md) is the spec.
Changes to the algebra should correspond to changes in the paper, and vice versa.
