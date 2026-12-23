# OMML (Word) output — implementation specification

Status: implemented; third-party editor behavior open. WordprocessingML has no annotation mechanism for uncertainty, so the spec defines a **novel encoding**: markers travel as hidden phantom runs.

## 1. Encoding

- Uncertainty nodes render the visible Office Math form (`value ± magnitude` …).
- The lossless marker text — identical grammar to the MathML intent markers (04-mathml.md §2) — is emitted inside an `m:phant` (phantom) run configured invisible/zero-width, attached to the same `m:oMath` region.
- Writers hide phantoms; our reader decodes them back into `Uncertainty` nodes. Recognized-name + malformed shape ⇒ `InvalidUncertainty`, matching MathML.

## 2. Known risks (documented, not fixable by us)

- Consumers that strip or render phantoms will show the marker text as literal content.
- Word's behavior when a user *edits* a phantom-adjacent run is untested (docs/uncertainty.adoc `:502-504`) — open item: round-trip through real Word.
- Decimal runs inside phantoms: Word splits runs unpredictably (#503/#505 address emission; editing remains external).

## 3. Non-goals

- No OOXML custom XML parts or content controls: they don't survive round-trips through common Word flows and would couple us to document templates. Phantom runs keep the payload inside the equation it annotates.

## Conformance

Render corpus OMML column; OMML phantom round-trip vectors in corpora/uncertainty.
