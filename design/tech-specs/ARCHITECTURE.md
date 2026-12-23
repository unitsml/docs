# Architecture — the pma/unitsml multi-runtime stack (Ruby-first)

Status: draft, 2026-10-28; last verified 2026-12-23 against the parsanol/lutaml/leptris orgs and GitHub issue states. Companion to the tech-spec set (README.md).

## 1. The governing principle

**Artifacts are the product; engines are interchangeable.** Everything shareable is compiled to a checksummed artifact; every runtime replays the same corpora; byte-identity is enforced by contract testing at release gates, not by shared binaries. Ruby is the reference implementation: it lands each semantic layer first, and its outputs are frozen as the oracle corpora every other runtime must replay.

## 2. Layers

```
L5  Applications: Metanorma pipelines, DCC/calibration, evaluator services
L4  Domain libraries (corpora-verified byte-identical):
      plurimath-ruby/-ts/-rs      unitsml-ruby/-ts/-rs
      evaluator core: canonical Rust crate → wasm npm + FFI platform gems
L3  Generated model layer — lutaml-model LML schemas (#1033):
      AST · Uncertainty · Formula/Unit/Conversions · Quantity · evaluator JSON
      ──codegen──▶ Ruby classes · TS types+runtime · Rust structs+serde
L2  Engines:
      PARG: parsanol-ruby · parsanol-rs · parsanol-ts (wasm) · parsanol-python
            + parsanol-codegen (PARG → Rust source, the compiled frontier)
      XML:  moxml interface (frozen cross-language contract)
            Ruby: Nokogiri/Oga/Ox/leptris · TS: leptris-wasm + DOM/xmldom
            Rust: leptris-rs (+ quick-xml)
      Data: yeptris (YAML/JSON) · teptris (TOML)
L1  ARTIFACTS (checksummed, versioned — the cross-language contract):
      PARG grammar artifacts (pma, asciiunits) · registry v2 · unitsdb dataset
      LML schemas · conformance corpora · asciimath.org specimen corpus
L0  Sources: .parg grammars · unitsdb YAML · vocabulary registry · LML
```

## 3. Component strategy

| Component | Strategy | Why |
|---|---|---|
| PARG engines | per-language interpreters (all exist today) | artifacts are simple to interpret; parsing is DX-hot; corpora enforce identity |
| Model layer | LML codegen into all three languages (lutaml-model#1033): Ruby-scope portable declarations delivered; Rust realization in lutaml-rs; TypeScript realization open | generated code has zero drift; codegen-first, never runtime ports |
| Renderers | per-language, render-oracle frozen | output shaping is DX-sensitive |
| Evaluator (rationals, t-quantiles, pinned Wichmann–Hill MCM, LPU+GUF₂) | **one canonical Rust core** → wasm npm + FFI gems; pure Ruby/TS engines as replay oracles | the determinism-critical surface is written once (the leptris house pattern) |
| unitsdb data | dataset artifact + generated typed loaders | data, not logic |
| XML | moxml interface as the contract; moxml-ts/moxml-rs implement it | pluggable backends; security policy (no XXE, entity limits) at the facade |

## 4. Decisions recorded

### 4.1 Implemented / landed (verified 2026-12-23)

- **lutaml-model LML**: LML-as-schema codegen = yes — the Ruby-scope portable declaration form and plan schema landed (lutaml-model#1033, closed); lutaml-model itself as a wasm runtime = no (generated native code replaces it). The Rust realization is in lutaml-rs (lutaml-rs#31, #33, #37 closed); the TypeScript realization remains open (re-homed to the TS lane).
- **Evaluator**: canonical Rust core (plurimath#523, closed); exact-decimal contract — Ruby `Rational` ↔ TS BigInt rationals ↔ Rust rationals, decimal strings on every boundary, IEEE-754 never crosses.
- **moxml/leptris**: moxml interface as the contract, realized by moxml-ts (in use in unitsml-ts) and moxml-rs (in use in lutaml-rs), over leptris-wasm/leptris-rs (leptris-rs to follow teptris-rs).
- **Opal**: not part of this architecture (archived).

### 4.2 Future / open decisions

- **UnitsML 2.0 logical model artifact**: no concrete logical model artifact exists in `unitsml/docs/sources` as of 2026-12-23. This is an explicit follow-up before any 2.0 schema work; tracked by unitsml/docs#28 (Phase 2 specification parts) and unitsml/schemas#15 (roadmap). Do not duplicate those issues.
- **LML TypeScript realization**: open (re-homed from lutaml-model#1033 to the TS lane on the lutaml roadmap).
- **Cross-language lanes**: the S7 items whose source issues are closed are landed; `parsanol-rs` replay, evaluator wasm/FFI packaging and `leptris-rs` are to be confirmed per repo before being marked done.

## 5. The Ruby-first graph

```
S1 DATA        unitsdb#130 canonical conversions · #134 IEC 62720 · #135 primary ref · #136 L1 kind relations   (closed; landed schema 2.1.0/2.2.0)
S2 ALGEBRA     unitsml-ruby#92 <Conversions> + Abs/Diff + scales · #94 primary rendering          (closed)      (needs S1)
S3 SYNTAX      amath#16 registry v2 + pma grammar → amath#17 dialect-L restriction (after #16)     (closed)
               amath#13 exponent → plurimath#524 surface extensions                                 (closed)      (parallel)
S4 MODELS      lutaml-model#1033 Phase 1 (LML exporter) → pilots: mml; UnitsML Unit/Conversions + Uncertainty  (closed, Ruby scope)
               moxml interface freeze (moxml team)                                                 (parallel; moxml-ts/moxml-rs in use)
S5 EVALUATOR   plurimath#523 semantics · #527 H.1.7 derivation → vectors                           (closed)      (needs S2+S3+S1)
S6 CONFORMANCE unitsml-testsuite#1 — Ruby generates; corpora frozen per stage                      (closed)
S7 CROSS-LANG  only after S6: unitsml-ts#12/#13 · unitsdb-ts#5 · parsanol-rs replay lane ·
               evaluator wasm/FFI · LML TS/Rust codegen · moxml-ts/moxml-rs · leptris-rs
               unitsml-ts#12/#13 and unitsdb-ts#5 closed; TS LML realization open; remaining lanes to verify
```

Umbrella: unitsml/unitsml-ruby#95 (closed). Specs: plurimath#525 (closed), unitsml/docs#10 (closed; drafts in `design/tech-specs/`).

## 6. Follow-ups (verified 2026-12-23)

- **UnitsML 2.0 logical model artifact** — not yet produced (no artifact in `unitsml/docs/sources`). Tracked in unitsml/docs#28 and unitsml/schemas#15; this ledger does not duplicate them.
- **LML TypeScript realization** — open; re-homed from lutaml-model#1033 to the TS lane.
- **Remaining cross-language lanes** — parsanol-rs replay lane, evaluator wasm/FFI packaging, leptris-rs: confirm status in their repos.
