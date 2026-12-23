# Conversions — UnitsML conversion semantics

Status: canonical-conversion application implemented (unitsml-ruby R-A3); `<Conversions>` execution specified in unitsml/unitsml-ruby#92; corpus ingestion in unitsml/unitsdb#134. Normative equation: UnitsML 1.0 `Float64ConversionFromType` — `y = d + (b/c)(x + a)`; inverse `x = (c/b)(y − d) − a`.

## 1. The conversion law

- `a` = `initialAddend`, `b` = `multiplicand`, `c` = `divisor`, `d` = `finalAddend`, `initialUnit` names the source unit.
- **Exactness:** `exact="true"` conversions compute in exact rationals and publish exact decimals. Attribute decimals are preserved as lexical text and converted to `Rational` — never through floats. Digit metadata (`multiplicandDigits`, `divisorDigits`, `initialAddendDecimalPlace`, `finalAddendDecimalPlace`) is retained for significant-figure handling.
- `exact="false"` keeps its declared precision; results never claim exactness.
- `SpecialConversionFrom` / `WSDLConversionFrom` are **refused with typed errors** naming the conversion — never approximated by a linear factor.

## 2. Absolute vs difference (the law that most implementations get wrong)

With scale map `s(x) = f·x + o`: an absolute value converts as `s(x)`; a **difference** `x₁ − x₂` converts as `f·(x₁ − x₂)` — the offset cancels. Therefore:

- Affine conversions are legal **only at power 1** and only for absolute values; affine units inside composites or at powers ≠ 1 are specified errors.
- Uncertainties, endpoint distances, and any `Diff`-typed quantity convert **factor-only**.
- Concrete vector: `(20 degC − 15 degC) → 5 K`, never `278.15 K` (current unitsml-ruby defect, fixed under #92 Task 6).

## 3. Application paths and precedence

1. A caller-supplied conversion definition; 2. a unitsdb release definition (`<Conversions>` data); 3. the canonical path (`canonical_conversion`, `si_derived_bases`, `root_units`, SI bases). Document-local definitions win over the database; when both exist they must agree — disagreement is a diagnostic, never a silent choice; the two paths are never applied in sequence.

## 4. Data sources

- unitsdb canonical conversions (schema 2.1.0; #130 tracks coverage).
- The openCDD/IEC 62720 corpus (#134): 2559 entities of genuine UnitsML payloads incl. affine examples (degC → kelvin, `finalAddend="273.15" exact="true"`); import preserves the raw definition fields + provenance; conflicts are recorded, not silently resolved; source data defects (e.g. duplicate lowercase `finaladdend` attributes) are reported deterministically.

## 5. Multiplier rule

Currencies are denominations, not physical units: each ISO 4217 code is its own base, and **no cross-currency factor ever enters this table** — floating exchange rates would make any stored factor silently wrong (04-data.md §4).

## Conformance

`corpora/conversion/` vectors (unitsml/unitsml-testsuite#1): degC/degF exact round-trips, percent, non-exact percent-per-degree, difference-skip-addends, affine-in-composite/power≠1 errors, Special/WSDL refusals — replayed byte-identically by unitsml-ruby and unitsml-ts.
