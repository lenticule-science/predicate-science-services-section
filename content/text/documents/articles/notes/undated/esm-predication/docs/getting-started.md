# Getting started

Install the engine, write a few lines of code, see bilattice-valued inference run.

## Install

```bash
npm install @561-group/predication-algebra-model
```

That pulls in `@561-group/predication-algebra` as a dependency.
If you want filesystem integration or MCP transport, install those packages too:

```bash
npm install @561-group/predication-algebra-model-filesystem-server
npm install @561-group/predication-algebra-model-context-protocol-server
```

All four packages are ESM.
Your project needs `"type": "module"` in `package.json`, or file extensions changed to `.mjs`.

## Your first inference

Create `first.mjs`:

```js
import { createModel, message, match } from "@561-group/predication-algebra-model";

// A model is a claim store plus dispatch indexes.
let m = createModel();

// Send a message declaring a specialization morphism:
// "dog" specializes "animal" — every dog-fiber contribution restricts
// to the animal fiber.
({ geometry: m } = message(m, {
  subject: "dog", predicate: "specialization", object: "animal"
}));

// Send a message asserting that fido is a dog.
({ geometry: m } = message(m, {
  subject: "fido", predicate: "dog", object: "true"
}));

// Query the animal fiber. Fido shows up — derived by specialization.
// The object field is the structured witness: a reference back to the
// source claim the derivation came from.
for (const c of match(m, { subject: "fido", predicate: "animal" })) {
  console.log(c);
}
```

Run it:

```bash
node first.mjs
```

Output:

```js
{
  subject: "fido",
  predicate: "animal",
  object: { subject: "fido", predicate: "dog", object: "true" },
  value: "true"
}
```

The `object` field isn't just `"true"` — it's the claim that the derivation witnesses.
This is the **witnessing configuration** you get back from the substrate; the label `true` alone is a derived view, not the answer.

## What just happened

You declared a **morphism** (`specialization`) and asserted a **claim** (`fido is a dog`).
The model's settlement dispatcher ran the morphism to fixpoint, producing a derived claim in the animal fiber.
The derived claim's object slot carries the trace of where it came from.

This is the core pattern: - **Message** → claims enter - **Settlement** → morphisms cascade to fixpoint - **Match** → walk the post-settlement geometry

See the [predication-algebra-model docs](../packages/predication-algebra-model/docs/sending-messages.md) for more on what messages can do, and [declaring morphisms](../packages/predication-algebra-model/docs/declaring-morphisms.md) for the other four morphism classes.

## Adding a filesystem

To back the model with source files:

```js
import * as fs from "@561-group/predication-algebra-model-filesystem-server";
import * as projection from "@561-group/predication-algebra-model-filesystem-server/format-projection.js";
import { match } from "@561-group/predication-algebra-model";
import { blobs } from "@561-group/predication-algebra-model/event-log/index.js";

const root = "./content";

fs.regenerate(root);                        // walk + ingest
const model = fs.open(root);                // replay
projection.extract(model, { root, blobs }); // parse file contents

// Every markdown file's frontmatter is now in the model as claims
for (const c of match(model, { predicate: "type", object: "greeting" })) {
  console.log(c.subject);  // basename of each greeting-typed file
}
```

The substrate persists in `./content/.fars-store/` — you can send messages to it, kill the process, send more later, and it all restores correctly.

See [using format projectors](../packages/predication-algebra-model-filesystem-server/docs/using-format-projectors.md) for format details and the [event-log guide](../packages/predication-algebra-model/docs/event-log.md) for how persistence works.

## Adding MCP

The filesystem-server can stand alone.
The MCP server wraps it for remote clients:

```bash
npx @561-group/predication-algebra-model-context-protocol-server --root ./content
# or in a monorepo: ./start.sh
```

Send JSON-RPC messages over stdin; responses come back over stdout.
Clients like Claude Code, Zed, etc. can drive it via `.mcp.json`.

See [packages/predication-algebra-model-context-protocol-server/README.md](../packages/predication-algebra-model-context-protocol-server/README.md) for the tool schema and client configuration.

## Next

- **Package docs** — each package has guides + examples in its own `docs/` folder:
  - [`predication-algebra/docs/`](../packages/predication-algebra/docs/README.md)
  - [`predication-algebra-model/docs/`](../packages/predication-algebra-model/docs/README.md)
  - [`predication-algebra-model-filesystem-server/docs/`](../packages/predication-algebra-model-filesystem-server/docs/README.md)
  - [`predication-algebra-model-context-protocol-server/docs/`](../packages/predication-algebra-model-context-protocol-server/docs/README.md)
- **Reference** — each package's top-level README has its API surface.
- **Design** — [`architecture/`](./architecture/) has the principles and layering for the monorepo as a whole.
- **The paper** — [`library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md`](../../library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md) is the math.
