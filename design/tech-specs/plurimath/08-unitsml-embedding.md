# `unitsml(...)` embedding — implementation specification

Status: implemented. Plurimath embeds UnitsML unit semantics inside math via the `"unitsml(...)"` string argument; the content language is specified on the unitsml side (unitsml/01-asciiunits.md).

## 1. Contract

- `Unitsml.parse(text)` (unitsml-ruby; PARG artifact runtime) parses the `unitsml(...)` content into the `Formula` object model; plurimath wraps it as a `Unitsml` function node.
- Rendering to MathML emits the unit's visible symbol plus `xref` to the UnitsML `Unit` `xml:id`, so documents link math to the UnitsML definition.
- In uncertainty calls, `"unitsml(...)"` as the final argument attaches the unit to the **whole** measured quantity — value and uncertainty magnitude alike (the magnitude is a difference in that unit).
- Round-trip: units that are UnitsML-writable survive exactly; textual units render but re-read as text, not references (recorded loss, 03-uncertainty.md §5).

## 2. Engine

- The parser is the asciiunits PARG artifact (unitsml-ruby ≥ 0.6.10): single engine, no runtime selection, Opal raises `PargLoadError` (no JS path through this gem — TS has its own native runtime, unitsml/unitsml-ts).

## 3. Semantics boundary

- This layer is **syntax only**. Dimension, scale, quantity-kind, and conversion semantics belong to the unitsml quantity algebra (unitsml/03-quantity.md) and are enforced there, not in plurimath.

## Conformance

`unitsml/unitsml-testsuite` render corpus (`unitsml(...)` embedding cases); asciiunits artifact corpus for the content grammar.
