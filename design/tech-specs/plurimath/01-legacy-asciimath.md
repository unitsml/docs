# Dialect L — legacy asciimath (compatibility specification)

Status: implemented except where noted; this spec **restricts** the current surface (the unreleased uncertainty forms move to dialect P — see 02-pma.md). Engine: the amath grammar/artifact, regenerated from the shared registry.

## 1. The compatibility contract

1. Every asciimath.org construct parses and renders with unchanged meaning.
2. The **only** permitted extensions ride the quoted compatibility channel (§2) — nothing else may grow.
3. Every behavioral deviation from asciimath.org is enumerated in the closed deviation ledger (§3); additions require a spec edition.

## 2. The extension channel: quoted compatibility syntax

AsciiMath's own `"…"` string literal is the channel: every other asciimath processor sees a harmless text string; plurimath dispatches on the content namespace.

- `"unitsml(...)"` — the unitsml embedding; content parsed by the asciiunits artifact grammar (see 08-unitsml-embedding.md).
- New extension namespaces follow the same shape (`"<name>(...)"`), each with a normative content grammar and a ledger entry.
- Rendering uncertainty **into** dialect L uses the same channel: `"ustd(10.3, 0.2)"` — visibly foreign, machine-round-trippable by plurimath, invisible to everyone else (03-uncertainty.md §3.1).

## 3. Deviation ledger (closed)

| Deviation | Kind | Rationale |
|---|---|---|
| Quoted-string extensions (`"unitsml(...)"`) | additive | compatibility channel per §2 |
| Lenient fallback symbols (unrecognized tokens → letters) | lenient | never breaks an asciimath.org document |
| Locale decimal rejection in ambiguity-prone contexts (`AmbiguousDecimalError`) | strict | prevents silent misreads; asciimath.org-valid inputs unaffected |
| ~~Bareword uncertainty call forms (`ustd/uexp/ucov`)~~ | **removed** | never released; re-homed as dialect P constructors (02-pma.md). Standard asciimath has no uncertainty, so no corpus depends on them |

## 4. What is deliberately absent

No uncertainty syntax, no `unit(...)` constructor, no measured literals, no `::` annotations. Dialect L is not a place where features grow — it is the compatibility surface. Feature work belongs to dialect P.

## 5. Conformance

- asciimath.org specimen corpus renders byte-identically.
- Ledger-audit test: no unledgered divergence; every quoted-string extension parses per its channel grammar.
- Regression corpora: unitsml/unitsml-testsuite render corpus (L columns).
