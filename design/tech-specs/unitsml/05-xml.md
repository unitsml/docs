# XML — the UnitsML 1.0 output contract

Status: implemented for the emitted element set; uncertainty representation is a recorded WG gap. Normative schema: `schemas/unitsml/unitsml-v1.0.xsd`.

## 1. Elements emitted

- `Unit` (with `xml:id`, symbols, `unitSystem`, roots/prefixes, `dimensionURL`), `Prefix`, `Quantity` (`QuantityName`, `QuantitySymbol`, `quantityType`, `dimensionURL`), `Dimension`.
- `QuantityReference` (0..*) per unit — selection follows the primary-reference policy (03-quantity.md §2); never raw `.first`.
- `Conversions` (0..1) per unit: `Float64ConversionFrom` with the full affine attribute set (`initialUnit`, `initialAddend`, `multiplicand`, `divisor`, `finalAddend`, `exact`, digit metadata) when conversion data is carried; `SpecialConversionFrom`/`WSDLConversionFrom` are never emitted synthetically.
- MathML embedding: unit symbols carry `xref` to the UnitsML `xml:id` (07-unitsml-embedding.md).

## 2. Versioning

Documents declare the schema version they target; the emitter never invents attributes outside the XSD (the openCDD corpus's duplicate lowercase attributes are source-data defects we tolerate on read deterministically and never reproduce on write).

## 3. Recorded gap: no uncertainty element

UnitsML 1.0 has no first-class uncertainty/measurement-result element. Measured values live in the math layer (plurimath 02-uncertainty.md). If document-level uncertainty is wanted, the natural shape is a sibling of `QuantityReference` carrying category, exact decimal text, k, p, interval kind, and endpoints — **a WG decision; no schema is invented unilaterally**.

## Conformance

Round-trip vectors: emitted XML validates against the XSD; `xref` targets resolve; `corpora/conversion/` covers conversion-element round-trips (unitsml/unitsml-testsuite#1).
