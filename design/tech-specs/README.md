# Tech specification drafts — for review

Drafts of the specification sets proposed in plurimath/plurimath#525 and unitsml/docs#10.

Status (verified 2026-12-29): the drafts have been converted to AsciiDoc and have
landed. This directory is tracked in `unitsml/docs` under `design/tech-specs/`;
the landed AsciiDoc sources are authoritative and the drafts are retained as the
design record.

Landed UnitsML sources (`unitsml/docs`):

- Part 1 General — `sources/unitsml-36812-general/`
- Part 2 Numeric and serialization contract — `sources/unitsml-36813-numeric/`
- Part 3 UnitsDB register — `sources/unitsml-36814-unitsdb/`
- Part 4 Units model — `sources/unitsml-36815-units-model/`
- Part 5 Conversions — `sources/unitsml-36816-conversions/`
- Part 6 asciiunits content language — `sources/unitsml-36817-asciiunits/`
- Part 7 XML usage — `sources/unitsml-36818-xml-usage/`
- Part 8 Conformance — `sources/unitsml-36819-conformance/`
- Part 9 Localization model — `sources/unitsml-36820-localization/`
- Part 10 UnitsML 2.0 logical model — `sources/unitsml-36821-logical-model/`
- Generated XSD specification — `sources/unitsml-xml-schema/`

Landed Plurimath pages: `plurimath/plurimath/docs/`.

- `plurimath/` — the plurimath specification set, organized around the **two-dialect model**:
  - `00-overview.md` — dialect L (legacy asciimath) vs dialect P (plurimath ascii), shared substrate, Pendrill L0–L3 concept frame, conformance strategy.
  - `01-legacy-asciimath.md` — dialect L: asciimath.org compatibility contract, quoted-string extension channel, closed deviation ledger.
  - `02-pma.md` — dialect P: the featureful language (constructors, measured literals, quantity assertions).
  - `03-uncertainty.md` — the uncertainty model and per-format syntaxes (dialect-independent).
  - `04-mathml.md`, `05-omml.md`, `06-unicodemath.md`, `07-latex.md`, `08-unitsml-embedding.md` — format layers.
- `unitsml/` — the unitsml specifications: `01-asciiunits` (content grammar), `02-conversions`, `03-quantity` (Pendrill-mapped type system), `04-data` (release chain), `05-xml`.

The drafted sets have landed as AsciiDoc in `plurimath/plurimath/docs/` and `unitsml/docs/` respectively; this directory is the design record.

Standing conventions across all specs:

1. Each spec states **implemented / proposed / open** per feature, with issue links.
2. Normative grammar excerpts reference the checksummed PARG artifacts or unitsdb schemas — prose never restates a grammar without a pointer to its artifact.
3. Each spec has a **Conformance** section naming the testsuite corpora that enforce it.
4. Uncertainty is specified once (`plurimath/03-uncertainty.md`) as a language-neutral model plus per-format concrete syntaxes; dialects differ only in their front-end surface. Where a host language has no native mechanism, a novel extension is defined and flagged as such.
5. Dialect L never grows features; all feature work lands in dialect P (plurimath ascii).
