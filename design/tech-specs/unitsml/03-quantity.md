# Quantity — kinds, dimensions, scales, and difference typing

Status (verified 2026-12-23): dimensions + scale gates implemented in unitsml-ruby (R-A1/A2); scale data landed (schema 2.1.0); primary quantity reference landed in unitsdb schema 2.2.0 (unitsml/unitsdb#135, closed); difference typing specified under unitsml-ruby#92 (closed). Quantities are **data-driven from unitsdb — never hardcoded**.

## 1. Kinds and dimensions

- A **dimension** is a vector over the SI base dimensions; a **quantity kind** is a semantic entry in `quantities.yaml` (202 kinds in unitsdb v2.2.7, each with `dimension_reference` and NIST/unitsml identifiers).
- Same dimension ≠ same kind: `Hz` and `Bq` share NISTd24; `Sv` and `Gy` share NISTd25. Dimension gates arithmetic; kinds gate meaning.
- A unit carries `quantity_references` 0..*; a *value* denotes exactly one kind at a time.

## 2. Primary reference (policy — unitsdb#135)

Consumers must not render `quantity_references.first` (YAML order is arbitrary: J would otherwise render "Lagrange function"). Landed in unitsdb schema 2.2.0: an explicit `primary: true` designation on `quantity_references` (every multi-reference unit has exactly one — 104 such units in v2.2.7); callers' explicit kinds always win. Verified targets: J→energy, W→power, K→thermodynamic temperature, Hz→frequency, Bq→activity referred to a radionuclide, Sv→dose equivalent, Gy→absorbed dose, rad→plane angle.

## 3. Membership and gating

- A stated kind must be a member of the unit's `quantity_references` for named units (`J::torque` invalid; `N·m::torque` valid).
- Strict conversion gating: dimension-compatible units with disjoint kinds are rejected unless the kind is stated (`Bq`↔`Hz`, `Sv`↔`Gy`).
- Compound expressions are dimension-checked only.

## 4. Scale legality (from `scales.yaml` operations — machine-checkable)

| Scale | Permitted |
|---|---|
| `continuous_ratio` | +, −, scaling, ×, ÷, comparison |
| `continuous_interval` | +, −, comparison (no ×, ÷, scaling) |
| `logarithmic_ratio`, `logarithmic_field`, `discrete` | per data |

Operations forbidden by the unit's scale are **specified errors naming the scale** (`10 °C × 2` → error on `continuous_interval`). `Quantity#scale` must read the unit's `scale_reference` from unitsdb — caller-supplied defaults are not authority (current defect, #92 Task 6).

## 5. Absolute vs difference typing (invariants)

- **I1** `Diff(Q)` closed under `+`/`−` (same dimension) and factor-only conversion; never reachable by affine conversion; `Diff × scalar` legal.
- **I2** `Abs − Abs` on a non-ratio scale yields `Diff`; `Abs + Abs`, `Abs × Abs`, `Abs ÷ Abs` are scale errors there.
- **I3** Type is a property of the value's **provenance** (operation history); the unit's `scale_reference` bounds legal operations, the history determines the conversion law.
- **I4** Uncertainties are always `Diff` — factor-only conversion (02-conversions.md §2).

Differences are typed in the algebra; **no delta pseudo-units** are added to unitsdb.

## Conformance

Scale/difference/quantity vectors in `corpora/conversion/` + `corpora/conformance/` (unitsml/unitsml-testsuite#1), byte-identical across unitsml-ruby and unitsml-ts.
