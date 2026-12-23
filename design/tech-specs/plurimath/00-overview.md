# Plurimath specification set — overview

Status: draft for maintainer review (plurimath/plurimath#525). These specs separate **dialects** from **formats**: the two front-end languages below, and the per-format output/input layers that both feed.

## 1. The two-dialect model

Plurimath's asciimath implementation has already diverged from the real asciimath.org language — unitsml embedding, lenient fallback symbols, and the (unreleased) uncertainty forms. Pretending these are one thing is the root of every shim. The spec set therefore fixes **two dialects**, with different contracts:

| | **Dialect L — legacy asciimath** | **Dialect P — plurimath ascii (pma)** |
|---|---|---|
| Purpose | consume/produce asciimath.org-compatible documents | the featureful authoring/evaluation language |
| Compatibility | asciimath.org contract (§ contract in 01) | none until first release; editioned after |
| Extensions | **quoted compatibility syntax only** — asciimath's own `"…"` string literal, so every other processor sees a harmless string | first-class syntax: constructors, measured literals, reserved words |
| Uncertainty | **none** (carried via the quoted channel when rendering into L) | native: `(v +/- u)` literals, `ustd/uexp/ucov` constructors |
| Units | `"unitsml(...)"` quoted channel | `unit(...)` constructor, unquoted |
| Errors | lenient where asciimath.org is lenient | strict, closed grammar; no fallbacks |

The dialects share everything behind the front end: one registry, one AST, one set of renderers (03–08) and the evaluator.

## 2. Shared substrate

- **Registry** (vocabulary v2): string → layout class + primitive binding + **dialect tags** (`legacy`/`pma`/both). Both grammars are generated from it; unit terminals are composed from unitsdb (asciiunits artifact), never copied. Reserved words fail the build on collision with vocabulary ∪ unitsdb.
- **One AST**: `Uncertainty`, `Unitsml`, `Symbol`, `Function::*` — dialect-free. The evaluator (#514) targets it; renderers consume it.
- **Concept levels** (Pendrill 2024 / isq-smart): L0 kind-of-quantity = derived from dimensions (arithmetic gating); L1 quantity = `quantities.yaml` (semantic gating, the `::` assertion type); L2 dedicated quantity = binding metadata, out of syntax; L3 measured value = our measured-literal layer. unitsdb carries L0/L1 data; the language surface is L3.

## 3. File map

- `01-legacy-asciimath.md` — dialect L: compatibility contract, quoted extension channel, closed deviation ledger.
- `02-pma.md` — dialect P: the featureful language.
- `03-uncertainty.md` — the uncertainty model and per-format syntaxes (dialect-independent).
- `04-mathml.md`, `05-omml.md`, `06-unicodemath.md`, `07-latex.md` — output/input format layers.
- `08-unitsml-embedding.md` — the `unitsml(...)`/`unit(...)` contract with the unitsml side.

unitsml-side specifications: `../unitsml/01-05` (asciiunits grammar, conversions, quantity, data chain, XML).

## 4. Conformance strategy

- Dialect L: asciimath.org specimen corpus renders unchanged; a ledger-audit test proves no unledgered divergence (every quoted-string extension parses per its channel grammar).
- Dialect P: its own corpus plus the shared corpora (unitsml/unitsml-testsuite#1).
- Cross-dialect: L → AST → P round-trip through the quoted channel; byte-identical Ruby/TS everywhere.
