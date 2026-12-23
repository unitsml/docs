# LaTeX output — implementation specification

Status: implemented, **output-only and lossy by construction**; reader is an open decision. LaTeX has no annotation channel comparable to MathML `intent` — comments would be the only carrier and they do not survive LaTeX processing — so this format honestly renders the visible form and declares what is lost.

## 1. Output contract

- Absolute notation: `value \pm magnitude` (e.g. `10.0 \pm 0.3`).
- Concise notation: parenthesized last-place digits (e.g. `1.230(4)`), matching siunitx/GUM §7.2.2 form 2 conventions.
- Expanded: visible `U` with its k (and p when present) as trailing content; coverage intervals render as endpoints.
- Unit: rendered textually; when the AST carries a UnitsML unit, the symbol is rendered and **no** UnitsML linkage survives.
- Decimal text verbatim; no float normalization.

## 2. What is lost (stated, not hidden)

Category (standard vs expanded vs interval), interval kind, and the machine-readable k/p pairing do not survive: they are not representable in plain LaTeX. See the round-trip matrix (03-uncertainty.md §5).

## 3. Reader — open decision

A lossless LaTeX reader requires a novel macro family (e.g. `\plrmuncert{category}{value}{magnitude}[k][p]`) that we would define and emit optionally. Plain siunitx input (`\qty{1.230(4)}{cm}`) can be read as concise **standard** uncertainty only — a lossy, documented degradation. siunitx is a third-party package: no upstream filings; any interop goes through our own macros.

## Conformance

Render corpus LaTeX column; no read-back vectors (output-only) until the macro decision.
