# Dialect P — plurimath ascii (pma) — the featureful language

Status: **proposed** (the #513 R-B1 expression language, named). A new PARG grammar and parser, generated from the shared registry (00-overview.md §2), cross-language via the asciiunits pattern (Ruby + TS runtimes, checksummed artifact). No compatibility obligation until first release; editioned thereafter.

## 1. Design principles

1. **We own the grammar**, so there are no shims: reserved words, unambiguous tokens, strict errors. No strings-as-syntax, no fallback-to-letters, no load-bearing whitespace tricks.
2. **Reserved-word safety**: constructors are grammar terminals; the build fails on any collision with the vocabulary ∪ unitsdb symbols/names (verified empty today for `unit`, `ustd`, `uexp`, `ucov`, `diff`, `quantity`).
3. **Explicit input**: values are typed explicitly; reporting conventions are output-only renderings (concise form, GUM §7.2.2 — 03-uncertainty.md §4).
4. **One AST**: pma desugars into the same node model as dialect L — every renderer and the evaluator come free.

## 2. Grammar surface

### 2.1 Constructors (atomic, `keyword(args)`, malformed = parse error — never fallback)

```
unit(m/s^2)                            unit expression — asciiunits artifact grammar, unquoted
ustd(10.3, 0.2) unit(m)                measured value, standard u
uexp(10.0, 0.3, 2, 0.95) unit(cm)      expanded U with k, p
ucov(10.0, 9.7, 10.3, 0.95, shortest) unit(cm)
diff(5 unit(degC))                     difference-typed quantity (name open: diff/delta/∆)
```

A trailing `unit(...)` attaches to the whole measured quantity; the uncertainty is a difference in that unit.

### 2.2 Measured literals (sugar for the standard case)

```
(10.3 +/- 0.2) unit(m)        canonical
(10.3 +/- 2%) unit(m)         relative
(3.85 +/- 0.23)e4 unit(m)     shared exponent (value and u shift together)
(0.5 +/- 0.01) ~rect unit(m)  distribution tag (JCGM families, closed set)
(10.3 ± 0.2) unit(m)          ± sugar — fenced only; `+/-` stays canonical ASCII
```

`+/-` is one terminal; `3 + (-1)` stays arithmetic. `unit(J::energy)` asserts the L1 quantity (00-overview.md §2, unitsml/03-quantity.md).

### 2.3 Rejected syntaxes

- Concise `10.3(2)` as input (pattern-matches multiplication/application; output-only rendering).
- `+-` (the `3+-1` reading; Python `uncertainties` precedent), bare `pm`, `pm`/`\pm` (picometre).
- Conversion syntax — conversion is an evaluator API operation (`convert(q, target)`), not document syntax.

## 3. Semantics hooks

- Differences are typed in the algebra (I1–I4, unitsml/03-quantity.md §5); `diff(...)` and `Abs − Abs` produce them; conversion of differences is factor-only.
- Quantity kinds resolve from unitsdb; explicit `::` wins; primary-reference default; strict gating (Bq↔Hz, Sv↔Gy).

## 4. Relationship to dialect L

- P renders into L through the quoted channel (`"ustd(10.3, 0.2)"`); L renders into P natively.
- The unreleased amath call forms migrate here unchanged in meaning (`ustd(y, u)` — same shape, now with strict errors and no fallback).

## 5. Conformance

P's own corpus + the shared corpora (`corpora/uncertainty`, `corpora/conversion`, `corpora/conformance` — unitsml/unitsml-testsuite#1); byte-identical across Ruby and TS runtimes.
