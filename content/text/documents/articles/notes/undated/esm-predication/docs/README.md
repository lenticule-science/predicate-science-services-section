# Documentation

## If you want to use it

- **[Getting started](./getting-started.md)** — install, tutorial, first inference
- **[Guides](./guides/)** — task-focused how-tos
  - [Sending messages](./guides/sending-messages.md)
  - [Declaring morphisms](./guides/declaring-morphisms.md)
  - [Using format projectors](./guides/using-format-projectors.md)
  - [Using the standard library](./guides/using-the-stdlib.md)
- **[Examples](./examples/)** — runnable `.mjs` scripts

## If you want the API

Each package has its own README with usage + API overview:

- [`@561-group/predication-algebra`](../packages/predication-algebra/README.md)
- [`@561-group/predication-algebra-model`](../packages/predication-algebra-model/README.md)
- [`@561-group/predication-algebra-model-filesystem-server`](../packages/predication-algebra-model-filesystem-server/README.md)
- [`@561-group/predication-algebra-model-context-protocol-server`](../packages/predication-algebra-model-context-protocol-server/README.md)

## If you want to understand the design

- **[Architecture](./architecture/)** — design principles and structure
  - [Principles](./architecture/principles.md) — the ten load-bearing commitments
  - [Layering](./architecture/layering.md) — package graph + where things live
  - [Event log](./architecture/event-log.md) — event-first persistence, snapshot+delta
  - [Projectors](./architecture/projectors.md) — format projectors as retraction pairs
  - [Dispatch pipeline](./architecture/dispatch-pipeline.md) — the MCP server's stages
- **[Decisions](./adr/)** — architecture decision records

## If you want the math

The theory is in [`library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md`](../../library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md).

## If you want to contribute

See [`CONTRIBUTING.md`](../CONTRIBUTING.md).
