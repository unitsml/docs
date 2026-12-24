# Data — unitsdb schema, collections, and the release chain

Status (verified 2026-12-23): schema 2.2.0 current; latest data tag v2.2.7. unitsdb is the **single source of truth**; every quantity kind, unit symbol, scale class, and conversion factor in the ecosystem resolves from here — code never hardcodes them.

## 1. Collections

`units.yaml`, `prefixes.yaml`, `dimensions.yaml`, `quantities.yaml`, `scales.yaml`, `unit_systems.yaml`, `currencies.yaml`. Each carries a shared `schema_version`; loaders enforce uniformity (unitsdb-ruby splits REQUIRED/OPTIONAL collections: optional collections are absent-tolerant but version-checked when present).

## 2. Schema policy

- Schema evolution is a maintainer decision; `schema_version` never moves without one.
- Schema 2.1.0 added: canonical SI conversions per unit (`canonical_conversion` factor/offset) and scale **operation legality** (per-scale `operations` lists — machine-checkable, §4 of 03-quantity.md).
- Schema 2.2.0 added: the primary quantity reference (`quantity_references[].primary: true`) and L1 `equivalence_class` on quantities (03-quantity.md §2).

## 3. Content rules

- **Terminals for the grammars** (asciiunits) are generated from unit/prefix symbols — data and grammar cannot drift.
- **Currencies are denominations:** every ISO 4217 code is its own base; no root units, no cross-currency factors (exchange rates float). Minor units: ISO's "N.A." is recorded as **absent, not 0** (owner decision; 13 metallocode-style cases). 178 active List One codes with ISO numeric identifiers.
- Provenance: non-SI-sourced data (e.g. the openCDD/IEC 62720 conversion corpus, #134) records its source snapshot and licensing; IEC backing is never claimed.

## 4. Release chain (strict order)

```
unitsdb data (tag v*) → unitsdb-ruby (submodule pin + version + UNITS_DATA_VERSION)
  → unitsml-ruby (dependency bump) → unitsdb-ts / unitsml-ts (dataset rebuild) → npm (bare names)
```

- Data and gem versions are independent semvers, linked via `UNITS_DATA_VERSION`.
- npm package names are **unprefixed and unsuffixed** (`unitsml`, `unitsdb`, `asciiunits`) — archived legacy packages (`@unitsml/*`) are historical only.
- Every release lands via PR + owner merge; releases are PATCH bumps unless the owner states otherwise.

## 5. Validation (CI-enforced)

`unitsdb validate identifiers|references|si_references` + JSON-schema validation of every YAML against `schemas/*-schema.yaml`; numeric-uniqueness and lockstep checks for currencies.

## Conformance

unitsdb repo CI; dataset parity checks in unitsdb-ts (collections present in the release appear in the npm dataset — currencies included since unitsml/unitsdb-ts#5).
