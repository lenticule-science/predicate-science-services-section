# Layering

Four packages, strictly additive in capability.
Each layer adds one thing over the one below.

```
┌──────────────────────────────────────────────────────────────────┐
│ @561-group/predication-algebra-model-context-protocol-server     │
│   JSON-RPC transport, message reification, dispatch pipeline     │
└──────────────────────────────────────────────────────────────────┘
                       ▼ registers reducers
┌──────────────────────────────────────────────────────────────────┐
│ @561-group/predication-algebra-model-filesystem-server           │
│   Directory walk, blob store, format projectors, snapshot+delta  │
└──────────────────────────────────────────────────────────────────┘
                       ▼ uses model API + event log
┌──────────────────────────────────────────────────────────────────┐
│ @561-group/predication-algebra-model                             │
│   Stateful runtime: geometry, message(), match(), settlement,    │
│   event-log/ (channels, replay, reducer registry)                │
└──────────────────────────────────────────────────────────────────┘
                       ▼ imports morphisms + primitives
┌──────────────────────────────────────────────────────────────────┐
│ @561-group/predication-algebra                                   │
│   Pure math: bilattice, claim, fiber, five morphism classes      │
└──────────────────────────────────────────────────────────────────┘
```

Each arrow is a one-way dependency.
There are **no cycles**.

## What each package is

### @561-group/predication-algebra

Pure math.
The bilattice 2⊗2, subject-predicate-object claims, fibers, the five morphism classes (specialization, inversion, composition, fusion, implication) plus constraint detection.
Stateless; no I/O; no dependencies on other engine packages.
Just JavaScript functions over plain data.

The paper at [`library/.../the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md`](../../../library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md) is the spec.
Every export in this package is the image of some structure in that paper.

### @561-group/predication-algebra-model

A model of the algebra, in the model-theoretic sense: a concrete structure that realizes the axioms of the abstract theory.
Historically called PAM.

Adds **state** to the algebra: - A **geometry** — the running collection of claims plus indexes for efficient dispatch - **Settlement** — the fiber-functor dispatcher that applies morphism declarations to claims until fixpoint - **`reify()` + `messageBatch()`** — the reification discipline that makes every input a sender-attributed, content-addressed message (principle 3).
Used by both peer servers. - **`message()`** — single-claim convenience over the same discipline - **`match()`** — the lawful read primitive over a returned geometry - **`prove()`**, **`abduct()`** — inference operations - **`event-log/`** — the event-sourcing persistence layer: append-only channels, content-hashed event IDs, replay, reducer registry.
See [event-log.md](./event-log.md).

### @561-group/predication-algebra-model-filesystem-server

Backs a predication-algebra-model with a unix filesystem.
Adds **filesystem I/O** to the model as a retraction pair: - **Extract** (Bytes → Claims) — happens inline at file-ingest time.
The file-event reducer translates each substrate event into the unix-layer claims plus the projector output for that file's format, and emits one hostname-sender message carrying both.
There is no separate enrichment phase that walks the geometry — that walk was an out-of-bounds query (principle 4).
Format projectors for markdown, yaml, json, jsonl, javascript live in `format-projectors/`. - **Create** (Claims → Bytes) — `format-projection.create` writes model state back to source files.
This walk is response/output-producing (principle 4 case 1).

Plus the supporting infrastructure: - **Directory walk** with gitignore honoring - **Content-addressed blob store** for file bytes - **Model snapshot + delta replay** — fast restart with cross-session consistency

### @561-group/predication-algebra-model-context-protocol-server

Exposes a predication-algebra-model over MCP.
Adds **JSON-RPC I/O** to the model: - **MCP server** on stdin/stdout with one tool: `message` - **Message reification** — sender identity derivation, content-addressed messages - **Dispatch pipeline** — reify → accept → settle → query → serialize.
See [dispatch-pipeline.md](./dispatch-pipeline.md). - **Message-event reducer** — applies messages/dispatch + messages/retract events (registered with the event log on import)

## Composition

The MCP server and filesystem server are **peers**.
Either or both can wrap a predication-algebra-model:

- **Filesystem alone**: an inference model driven by source files
- **MCP alone**: an ephemeral in-memory inference model over JSON-RPC
- **Both together**: the canonical "substrate over a repo" — the filesystem backs the state, MCP exposes it

The MCP server can wrap any predication-algebra-model.
This is why "Model Context Protocol" in the name is honest despite being verbose: the server is a protocol for exposing a *model* (PAM) as *context* to clients.

## The event log's location

The event log lives inside the predication-algebra-model package at `event-log/`, not as a peer package.
Reasons:

- Persistence is a property of the model.
  A model that can't persist its history is a different kind of object than one that can.
- The reducer-dispatch interface is coupled to the model's shape.
- Factoring it out would create a fifth package without strong justification; if there's ever a second, non-PAM consumer of the event-sourcing machinery, extraction is straightforward.

## The reducer registration flow

Domain reducers (filesystem events, MCP message events) are NOT statically imported by the event log — that would create cycles.
Instead, each projector package **registers its reducers as a side effect of being imported**:

```js
// In predication-algebra-model-filesystem-server/index.js:
import * as eventLog from "@561-group/predication-algebra-model/event-log/index.js";
import * as fileEventReducer from "./file-event-reducer.js";

eventLog.registerReducer("substrate", "ingest-file",  fileEventReducer.ingestFile);
// ...
```

The composition root (typically `server.js`) imports both projector packages, triggering their registrations, before any replay runs.
See [ADR-0003](../adr/0003-event-first-architecture.md).
