# MathML output — implementation specification

Status: implemented; intent-marker validation against a MathML 4 processor is open. MathML is our canonical structured output: every other format's AST path goes through the same node model, and the uncertainty markers (03-uncertainty.md §3.2) ride MathML 4's `intent`.

## 1. Output shapes

- Numbers → `mn`, identifiers → `mi`, operators → `mo`; fractions → `mfrac`, roots → `msqrt`, groups → `mrow`.
- Decimal text is emitted **verbatim** from the AST — never re-formatted, never float-normalized.
- Uncertainty nodes render the visible form (`value ± magnitude` etc.) **plus** the `intent` marker on the enclosing element; the marker is the lossless channel, the visible form is presentation.

## 2. `intent` marker grammar (novel vocabulary, standards mechanism)

Defined in 03-uncertainty.md §3.2; normative points repeated here:

- Marker names: `standard-uncertainty`, `expanded-uncertainty`, `coverage-interval` — NCName-shaped, `:property` lists (`:concise`, `:shortest`, `:probabilistically-symmetric`), `$ref` arguments for the unit element carrying `arg="unit"`.
- Whitespace inside the marker follows the MathML 4 intent grammar.
- Recognized name + malformed shape ⇒ `Plurimath::Errors::InvalidUncertainty`. Unknown names are left untouched (they are someone else's vocabulary).

## 3. UnitsML embedding

`unitsml(...)` content renders as ordinary math plus an `xref` to the UnitsML `Unit` element per the embedding contract (08-unitsml-embedding.md).

## 4. Reader

MathML input decodes `intent` uncertainty markers back into `Uncertainty` nodes (lossless for the fields the marker carries). `$unit` references re-read as formulas, not UnitsML references — recorded limit.

## 5. Open

- Validate marker strings with a MathML 4 processor / intent dictionary tooling (no standard uncertainty vocabulary exists to validate against — ours is a proposal).
- `xml:lang` interplay for intent literals (W3C i18n issue on intent) — track only.

## Conformance

Render corpus MathML column; MathML marker round-trip vectors in corpora/uncertainty.
