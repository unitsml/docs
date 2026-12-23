# UnicodeMath output/input — implementation specification

Status: implemented (output + marker read path). UnicodeMath (linear format) is plain text with a rich operator set but **no uncertainty concept**, so the spec defines a novel annotation: the `ⓘ` information operator carries the same marker grammar as MathML/OMML.

## 1. Output

- Visible form: `(value±magnitude)` with unit text, e.g. `(10.0±0.3) cm`.
- Marker: `ⓘ("expanded-uncertainty(10.0,0.3,2[,0.95][,$unit])")` adjacent to the annotated expression — grammar identical to 04-mathml.md §2.
- Leading-negative values wrap the number in invisible brackets `〖…〗` so the unary minus cannot bind to the following operator.
- Units use the `ⓐ(...)` unit grammar; multi-letter units are supported (#507).

## 2. Input

- `ⓘ("…")` markers with recognized names decode to `Uncertainty` nodes; malformed ⇒ `InvalidUncertainty`.
- Plain `±` remains the `Pm` symbol — no implicit uncertainty (03-uncertainty.md §4).

## 3. Open

- Exponent-bearing literals `(3.85±0.23)e4` — blocked on the shared-amath grammar work (plurimath/amath#13, plurimath#524).
- Round-trip through Word's UnicodeMath entry (Alt+=) — phantom/invisible-char survival untested; same open item as OMML editing.

## Conformance

Render corpus UnicodeMath column; UnicodeMath marker round-trip vectors in corpora/uncertainty.
