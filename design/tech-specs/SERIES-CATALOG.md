# The specification family — series, parts, and bibliography graph

Status: draft v4, 2026-12-29 (v3: 2026-12-23, Part 9 and landed-source references added; v2: 2026-10-30). Supersedes the flat MSPEC catalog. Style: ISO documents (foreword, introduction, scope, normative references, terms, conventions, clauses, annexes, bibliography), per the established house pattern (see `unitsml/docs` `sources/unitsml-xml-schema/`, generated XSD specification).

## 1. The four series (brand = system)

| Series | Register | Owns | Parts |
|---|---|---|---|
| **UnitsML** | unitsml/docs | WHAT: the register, units model, conversions, unit expressions, XML, localization | U1–U10 |
| **asciimath** | plurimath/docs | the legacy math input language: grammar, compatibility, extension channels | A1–A2 |
| **pma** | plurimath/docs | the new strict input language | M1 |
| **Plurimath** | plurimath/docs | the central MATH MODEL, its format interfaces, uncertainty representation, evaluation | P1–P4 |

Boundary rule: **UnitsML owns what things are; Plurimath owns how expressions are modeled, represented and evaluated; asciimath and pma are input languages that materialize into the Plurimath math model.** asciiunits is a UnitsML part — the content language of unit expressions — never a Plurimath component; dialects merely embed it through their channel clauses.

Dependency direction: asciimath/pma → Plurimath math model → UnitsML semantics. No cycles; UnitsML never depends on the math family (one informative exception: U7's uncertainty gap notes P2).

## 2. Parts

### UnitsML series

| Part | Title | Depends on | Absorbs (old MSPEC) |
|---|---|---|---|
| U1 | General — procedures, terms and conformance language | — | 0, 1, 17 (release discipline) |
| U2 | Numeric and serialization contract | U1 | 22 |
| U3 | UnitsDB — the register: data model and content rules | U1, U2 | 16, data rules of 14 |
| U4 | The units model — quantities, scales and the difference law | U3, U2 | 15, semantics of 14 |
| U5 | Conversions — definitions and application | U3, U4, U2 | 13 |
| U6 | asciiunits — the unit expression content language | U3, U1 | 12, channel grammar of 11 |
| U7 | UnitsML XML — usage contract *(base: the generated XSD specification, `unitsml/docs` `sources/unitsml-xml-schema/`; informative annex: measurement-result element proposal)* | U3, U4, U5 | 19, 18-XML, 29 |
| U8 | Conformance — corpora, vector sets and runtime classes | U1, U2; tested docs informative | 24, 25, 26, 27 |
| U9 | Localization model — localized forms, composition, fallback, locale-data provider | U2, U3, U4, U8 | — |
| U10 | UnitsML 2.0 logical model — entity set, composite identity, quantity taxonomy, measurement instantiations, projections | U3, U4, U5 | — |

### asciimath series

| Part | Title | Depends on | Absorbs |
|---|---|---|---|
| A1 | The asciimath language — grammar, vocabulary and semantics | P1 (materialization into the math model) | 3-language |
| A2 | asciimath extension channels — quoted compatibility syntax and conformance | A1, U6 (`"unitsml(...)"` grammar), P2 (uncertainty channel) | 3-channels/ledger |

### pma series

| Part | Title | Depends on | Absorbs |
|---|---|---|---|
| M1 | pma — the plurimath ascii language: grammar, constructors, literals, static semantics | P1, U6 (`unit(...)`), P2, U4, U5 (static validation) | 4, exponent grammar (amath#13) |

### Plurimath series

| Part | Title | Depends on | Absorbs |
|---|---|---|---|
| P1 | The plurimath math model — primitives, registry and the formula tree | U6 (Unitsml node targets) | 30 (as introduction), 5 (registry clause) |
| P2 | Measurement uncertainty — model, representation and round-trip policy | P1, U4 (magnitudes are differences) | 6, 9, 7, 8, 9-UnicodeMath, 10 |
| P3 | Format interfaces — MathML, OMML, UnicodeMath, LaTeX and HTML | P1 (U7 for `xref` targets) | remainder of 10; format-layer specs 04–08 |
| P4 | Evaluation — bindings, propagation, Monte Carlo and conformity decisions | P1, P2, U4, U5, U2 | 23, 21, 20, 28 (as Annex, citing JCGM 100:2008/Amd.1:2026) |

## 3. Bibliography graph

```
UnitsML series (unitsml/docs)
  U1 General ────────────────────────────────────────────────┐
  U2 Numeric(→U1)                                            │
  U3 UnitsDB register(→U1,U2)                                │
  U4 Units model(→U3,U2)   U5 Conversions(→U3,U4,U2)         │
  U6 asciiunits(→U3,U1)    U7 XML usage(→U3,U4,U5)  U8 Conformance(→U1,U2)
  U9 Localization(→U2,U3,U4,U8)
  U10 Logical model(→U3,U4,U5)
                                              ▲ tested docs (informative cites): all

Plurimath family (plurimath/docs)
  P1 Math model(→U6)  ◀── materialization ── A1 asciimath(→P1)
  │                                            └ A2 Channels(→A1, U6, P2)
  │                                            └ M1 pma(→P1, U6, P2, U4, U5)
  P2 Uncertainty(→P1, U4)
  P3 Format interfaces(→P1; U7 for xref)
  P4 Evaluation(→P1, P2, U4, U5, U2)
       └ Annex A: the H.1.7 second-order derivation
         (cites JCGM 100:2008/Amd.1:2026, H.1.7; verifies against JCGM 101 §9.4)
```

Seams between series (exactly four): A2→U6, M1→U6 (unit-expression content grammar); M1→U4/U5, P2→U4, P4→U4/U5 (units semantics); U8↔all (corpora). UnitsML is never normatively dependent on the math family.

## 4. Encapsulation rules (carried over)

R1 single-source normativity (cite, never restate) · R2 parse/evaluate separation (A1/A2/M1 own syntax + static checks; P4 owns dynamics) · R3 data/code separation (register shapes only in U3) · R4 format encodings are leaves of P2 · R5 vectors bind, never define (U8) · R6 informative never normative.

## 5. Document skeleton (house style, per part)

```
sources/unitsml-4-units-model/document.adoc
= UnitsML — Part 4: The units model — quantities, scales and the difference law
:docnumber: 4
:edition: 1
:revdate: 2026-10-30
:copyright-year: 2026
:language: en
:title-intro-en: UnitsML
:title-main-en: Part 4: The units model — quantities, scales and the difference law
:doctype: standard
:docstage: 20
:mn-document-class: iso
:mn-output-extensions: xml,html,doc,pdf
:imagesdir: images

include::sections/00-foreword.adoc[]
include::sections/00-introduction.adoc[]
include::sections/01-scope.adoc[]
include::sections/02-normrefs.adoc[]
include::sections/03-terms.adoc[]
include::sections/04-conventions.adoc[]
include::sections/05-…core-clauses….adoc[]
include::sections/aa-….adoc[]
include::sections/99-bibliography.adoc[]
```

P4's `02-normrefs` cites JCGM 100:2008 **+ Amd.1:2026**, JCGM 101:2008, JCGM 106:2012, U2/U4/U5, P1/P2; Annex A carries the H.1.7 second-order derivation (the amendment's elided terms), verified against JCGM 101 §9.4 — rolled into this document per the amendment-citation rule, never a standalone TR.
