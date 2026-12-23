# Uncertainty — language-neutral model and per-language syntaxes

Status: model and the AsciiMath/MathML/OMML/UnicodeMath concrete syntaxes are **implemented** (#495–#509, unreleased until the next plurimath release); extensions marked below are **proposed** (plurimath#524) or **open**. Normative semantics: JCGM 100:2008+Amd.1:2026, JCGM 101, VIM 2.30–2.38; terminology per GUM-5:2026 A.11 (never "confidence interval").

## 1. The model (one node, every language)

An `Uncertainty` node carries exactly:

| Field | Values | Notes |
|---|---|---|
| `value` | exact decimal text | the estimate; text preserved verbatim (`2.10 ≠ 2.1`) |
| `category` | `standard` \| `expanded` \| `coverage_interval` | |
| `magnitude` | exact decimal text | u, or U for expanded |
| `coverage_factor` | exact decimal text | k, expanded only |
| `coverage_probability` | decimal in (0,1) | p; never derived from k (JCGM 100 §6.3.2) |
| `lower`, `upper` | exact decimal text | coverage_interval only |
| `interval_kind` | `shortest` \| `probabilistically_symmetric` | coverage_interval only |
| `notation` | `absolute` \| `concise` | standard only; set **only via lossless markers** — no literal concise input |
| `unit` | UnitsML unit or text | scopes **both** value and magnitude |

Invariants: malformed input raises `InvalidUncertainty`; no computation ever happens at this layer — this is a *record* of what the author wrote (GUM §7.2.2: rounding is the author's). Evaluation semantics live in plurimath#514/#523 and are out of scope here.

Semantics note: the magnitude is a **difference quantity**. Converting the unit applies the factor only — an offset (`degC`→`K`) never applies to an uncertainty (unitsml/unitsml-ruby#92 Task 6).

## 2. Why every language needs its own syntax

There is no cross-format standard for measurement uncertainty. Each host format below has a different native mechanism; where none exists we define a **novel extension** and say so. One AST node renders to all of them and re-reads where marked.

## 3. Per-language concrete syntax

### 3.1 ASCII front ends — per dialect

- **Dialect L (legacy asciimath)**: no uncertainty syntax of its own — by contract (01-legacy-asciimath.md §4). Uncertainty rides the quoted compatibility channel: `"ustd(10.3, 0.2)"` — visibly foreign, round-trippable by plurimath, a harmless string to every other processor.
- **Dialect P (plurimath ascii)**: native constructors `ustd(y,u)` / `uexp(y,U,k[,p])` / `ucov(y,lo,hi,p[,shortest|symmetric])` plus measured literals `(v +/- u)` — see 02-pma.md §2. Interval-kind words: `shortest`, `symmetric`.

### 3.2 MathML 4 — `intent` markers (standards mechanism, novel vocabulary; implemented)

MathML 4 defines `intent` but has no uncertainty concepts, so we define marker vocabulary:

```
standard-uncertainty(1.230,0.004)
standard-uncertainty:concise(1.230,0.004)
expanded-uncertainty(10.0,0.3,2[,0.95][,$unit])
coverage-interval[:shortest|:probabilistically-symmetric](10.0,9.7,10.3,0.95[,$unit])
```

- Names/properties follow the MathML 4 intent grammar (application form, `:property` list, `$ref` to the `arg`-carrying unit element); whitespace per the intent spec.
- A marker with a **recognized name but malformed shape raises `InvalidUncertainty`** — never silently read as content.
- `$unit` references render the unit; on re-read the unit arrives as a formula, not a UnitsML reference (known round-trip limit).

### 3.3 OMML (Word) — hidden phantom runs (novel encoding; implemented)

Word has no annotation channel, so markers travel as **invisible `m:phant` (phantom) runs** carrying the same marker text as MathML. Readers decode them; writers hide them.

- Known risk: OMML consumers that strip phantoms will *display* the marker text (documented; Word edit-behavior untested — open).
- Round-trip: read + write verified in our tests; third-party editors are out of our control by construction.

### 3.4 UnicodeMath — `ⓘ` operator (novel; implemented)

Linear format has no uncertainty operator, so markers ride the `ⓘ("...")` annotation: `ⓘ("standard-uncertainty(1.230,0.004)")`.

- Leading-negative values need invisible brackets `〖…〗` (documented trick).
- Units: `ⓐ(...)` grammar; multi-letter units supported.
- Output emits `(value±magnitude)` with the unit text plus the marker.

### 3.5 LaTeX — output-only, lossy (implemented; reader proposed)

No marker mechanism exists. We render the visible form (`value \pm magnitude`; concise as parenthesized digits); **category, k/p pairing, and interval kind are lost**. Reuse siunitx conventions (`\qty{1.230(4)}{cm}`) for the concise case. A lossless reader would need a novel plurimath macro family (e.g. `\plrmuncert{...}`) — **open decision**; siunitx itself is third-party (no filings there).

### 3.6 HTML — presentation-only (implemented; annotation open)

Renders the visible form like LaTeX, same losses. A lossless channel via `data-*` attributes (e.g. `data-uncertainty="expanded-uncertainty(10.0,0.3,2)"`) is **proposed** in plurimath#524.

### 3.7 UnitsML XML — no element exists (recorded gap)

UnitsML 1.0 has `Conversions` and `QuantityReference` but **no uncertainty element**. Until/unless the WG adds one (see unitsml 05-xml.md), documents carry uncertainty in the math layer only. **Open WG decision** — we do not invent schema unilaterally.

## 4. Rejected syntaxes (with reasons)

- `+-` as an operator: `3+-1` is ambiguous with `3 + (-1)`; Python `uncertainties` deliberately rejects it.
- Bare `±` as uncertainty: it stays the plain `Pm` symbol; adopting it silently would change the meaning of existing documents. Fenced, desugared `±` sugar is **open**.
- `pm`/`\pm` as an uncertainty introducer: collides with the picometre unit symbol.
- Deriving p from k or distributions from spelling: forbidden by JCGM 100 §6.3.2 discipline.
- Concise literals `10.3(2)` as **input** in any dialect: `n(d)` pattern-matches multiplication/application to human readers, and standard asciimath has no uncertainty, so there is no compatibility to preserve. Concise is a *reporting* convention (GUM §7.2.2 form 2) — output-only rendering; the notation travels machine-readably only via the `:concise` marker property. (`n((d))` is the held-in-reserve fallback should transcription demand ever be proven: it has no operation reading anywhere.)

## 5. Round-trip matrix

(The "AsciiMath (L)" column is dialect L's quoted compatibility channel; dialect P carries every field natively — 02-pma.md.)

| Field | AsciiMath (L) | MathML intent | OMML phantom | UnicodeMath | LaTeX | HTML | UnitsML XML |
|---|---|---|---|---|---|---|---|
| exact number text | ✓ | ✓ | ✓ | ✓ | visible | visible | — |
| category | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | no element |
| k, p | ✓ | ✓ | ✓ | ✓ | visible | visible | no element |
| interval kind | ✓ (`shortest`/`symmetric`) | ✓ (`:shortest`/`:probabilistically-symmetric`) | ✓ | ✓ | ✗ | ✗ | no element |
| concise/absolute | ✓ | ✓ (`:concise`) | ✓ | ✓ | visible | visible | no element |
| unit | exact via `"unitsml(...)"`; else lossy on re-read | `$unit` (re-read as formula) | rendered | rendered | rendered | rendered | unit lives in UnitsML; uncertainty does not |
| read-back | ✓ | ✓ | ✓ | ✓ | none | none | — |

Lossiness is a property of the target format, stated here, not fixed by clever encoding — except where a §3 mechanism exists.

## 6. Conformance

`unitsml/unitsml-testsuite` — render corpus (all columns above) + `corpora/uncertainty/` parse/round-trip vectors (unitsml/unitsml-testsuite#1). Property-based invariant: every field in §1 survives every lossless channel byte-identically.

## 7. Open decisions (maintainer)

1. Coverage-interval variant approval and `+a/−b` layout (docs/uncertainty.adoc `:493-496`).
2. Marker-vs-visible disagreement policy: raise or trust (doc `:505-507`).
3. Fenced `±` sugar in/out.
4. LaTeX reader macro family; HTML `data-*` annotation.
5. UnitsML XML uncertainty element — WG path.
