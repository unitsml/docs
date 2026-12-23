# asciiunits — the `unitsml(...)` content language

Status: grammar v2 implemented (asciiunits 0.1.x, PARG). asciiunits is a grammar-only repository: it compiles the PARG grammar into a **checksummed artifact** (`artifacts/unitsml.json`) consumed by unitsml-ruby, unitsml-ts, and asciiunits-ts. No runtime code lives here.

## 1. Grammar surface (artifact is normative)

- **Expression grammar:** products, quotients (`/`, `//` with exponent inversion), powers (`^`, integer and specified-fraction forms), `sqrt(...)`, parentheses, extenders (`⟶`, dimension extensions), the dimension symbols (`dim_L`, `dim_M`, `dim_I`, `dim_Θ`, `dim_N`, `dim_J`, `dim_Φ`), and the number `1`.
- **Terminals are unitsdb symbols:** every unit symbol, prefix symbol, and registered multi-term symbol (e.g. `dB`, `mbar`, `kgf`, `cSt`, `ton-force (2000 lb)`) is generated from the unitsdb release — the grammar never hardcodes vocabulary. Prefixed-symbol registration (grammar v2) resolves prefix+unit ambiguities deterministically.
- **Trailing-extender rejection:** an extender may not terminate an expression (v2).
- Whitespace: a single space separates juxtaposed factors; no space inside a terminal.

## 2. Artifact contract

- `artifacts/unitsml.json` + checksums are committed; consumers **verify checksums** before loading.
- Grammar edits regenerate artifact + the 143-case corpus in the same change; consuming runtimes stay green by CI (dependent-gems workflows target unitsml/unitsml-ruby).

## 3. Editions

- Edition 2 (parsanol `fix/v2-trivia-class` until release) carries the v2 changes; the artifact records its edition. Consumers pin accordingly.

## 4. Deliberately out of scope

- Numbers with uncertainty, quantities, conversions: uncertainty lives in the math layer (plurimath 02-uncertainty.md); conversion/quantity semantics live in the unitsml data + algebra (02/03). asciiunits parses **unit expressions only**.

## Conformance

asciiunits corpus (143 cases) replayed by every runtime; render corpus in unitsml-testsuite for `unitsml(...)` embedding.
