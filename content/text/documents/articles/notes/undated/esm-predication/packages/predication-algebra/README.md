# @561-group/predication-algebra

The pure algebra of bilattice-valued predication.
Four-valued logic (⊥, t, f, ⊤), residuated operations `⊙ ⊣ ⇒`, subject-predicate-object claims, predicate-indexed fibers, the five morphism classes.

Stateless, no I/O, no dependencies.
Just functions over plain data.

## Install

```bash
npm install @561-group/predication-algebra
```

## Quickstart

Verify the Lambek adjunction on the bilattice:

```js
import { fuse, restrict, truthLeq, TRUE, FALSE, NONE, BOTH } from "@561-group/predication-algebra";

// The adjunction: a ⊙ p ≤_t q ⟺ p ≤_t (a ⇒ q)
// Holds on all 64 triples (a, p, q) ∈ {⊥, t, f, ⊤}³
const values = [NONE, TRUE, FALSE, BOTH];
for (const a of values)
  for (const p of values)
    for (const q of values) {
      const lhs = truthLeq(fuse(a, p), q);
      const rhs = truthLeq(p, restrict(a, q));
      console.assert(lhs === rhs);
    }

// Non-boolean surprise: ⊙(⊥, ⊥) = f
// Combining two "no information" values produces "told false" —
// the bilattice is genuinely four-valued, not boolean-with-extras.
console.log(fuse(NONE, NONE));  // "false"
```

## API

### Bilattice values `NONE` · `TRUE` · `FALSE` · `BOTH` — the four values as strings.
`VALUES` · `POST_CLOSURE_VALUES` — arrays of the value set and the settled-only subset.

### Value operations `toPair(v)` · `fromPair([x,y])` — convert between string form and `(positive, negative)` evidence pairs.
`truthLeq` · `truthMeet` · `truthJoin` — the truth ordering ≤_t.
`knowledgeLeq` · `knowledgeMeet` · `knowledgeJoin` — the knowledge ordering ≤_k.
`negate(v)` — swap positive and negative evidence.
`fuse(a, b)` — ⊙, the Lambek product (extending, commutative).
`restrict(a, b)` — ⇒, the Lambek residual (restricting, asymmetric).
`postClose(v)` — maps ⊥ to ⊤; the settled-value closure.
`nelsonImply` · `nelsonFuse` — Nelson-symmetric variants (coincide with fuse/restrict on 2⊗2).
`verifyAdjunction()` · `verifyNelsonCoincidence()` — exhaustive checkers.

### Claims `encodeClaim({subject, predicate, object})` — build a canonical claim object with content address.
`encodeDerivedClaim(...)
` — encode a morphism-derived claim carrying its witness structure.

### Content addressing `addressOf(value, kind?)
` — deterministic sha256 hash of any value.
Returns `"<kind>:<hex>"`.
`canonicalize(value)` — canonical stringification (stable key order).
`clearAddressCache()` — free the address dedup cache.

### Fibers `fiber.*` — fiber type and operations (`createFiber`, `fiberFuse`, `fiberRestrict`, `fiberNeg`, `fiberInvert`, `fiberCompose`, etc.).
Used by the runtime's settlement dispatcher.

### Morphism classes `morphisms` — array of all declared required modules, for the settlement dispatcher.
`specialization` · `inversion` · `composition` · `fusion` · `implication` · `constraint` — individual namespaces.
Each exports `{ name, declarations, applyForClaim, sourcePredicates, TRIGGER_PREDICATES, parseDeclaration }`.

## Learn more

- The paper, [`the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md`](../../../library/theories/science/theories/information/texts/the-adjoint-structure-of-predication-on-bilattice-valued-fibers.md), is the spec.
- [Getting started](../../docs/getting-started.md) — tutorial from install to running inference.
- [Architecture docs](../../docs/architecture/) — design principles and structure.
- To USE this algebra over running state, you want [`@561-group/predication-algebra-model`](../predication-algebra-model).

## License

MIT.
