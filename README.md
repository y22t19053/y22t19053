# Jason Yao · MacGuffin Works (`@y22t19053`)

Independent researcher and developer building **computational philology & archival forensics engines**, **verified historical cryptanalysis & formal math packages**, **adversarial agent verification harnesses**, and **indie games in Godot 4 / Web**.

### Computational Philology, Historical Cryptanalysis & Formal Verification

| Repository | Stack / DOI | Verified Scope |
|---|---|---|
| **[han-forensics](https://github.com/y22t19053/han-forensics)** | Python 3.10+ + CP-SAT (`AGPL-3.0`) · **[Live Bench](https://y22t19053.github.io/han-forensics/)** | **Project Breaking Ground (破土计划) 5-blade computational philology & Five-Arts (`山医命相卜`) forensics engine (`v1.2.0`).** Separates mislabelled woodblocks/movable-type prints/Tang-Song rubbings from genuine overseas manuscripts, reconciles `533+` records across Wellcome, Staatsbibliothek zu Berlin (`Sammlung Unschuld`), Oxford Bodleian & BnF, solves the exact `65`-edge CP-SAT polyphonic cut of *Guangyun* (`3,874` rimes, `0` contamination), and audits 28-mansion geomantic compasses (`365.250000` du) via 3D IAU 1976 precession. |
| **[open-silkroad-eastasian-rare-texts](https://github.com/y22t19053/open-silkroad-eastasian-rare-texts)** | Python 3 + IIIF (`CC BY-SA 4.0` / `CC0`) · **[Live Atlas](https://y22t19053.github.io/open-silkroad-eastasian-rare-texts/)** · **[Zenodo DOI](https://doi.org/10.5281/zenodo.25128423)** | **29-track (`v2.0.0`) multilingual primary-source diplomatic editions, keyless Renaissance/early-modern cipher reconstructions, and `18/18` standalone verifiers** across 15+ European, North American, and East Asian collections (strict IIIF region-pointer architecture with zero restricted-image redistribution). |
| **[shuishu-unicode-attestation-2026](https://github.com/y22t19053/shuishu-unicode-attestation-2026)** | Python 3 + IIIF ImageService2 | **Full-corpus IIIF census (`852` endangered Sui *Shuishu* ritual codices, `18,839` canvases)** in British Library EAP143 & EAP460, with diplomatic colophon restorations and sexagenary date verifications for `38` previously unnamed or undated volumes. |
| **[lean4-ford-menelaus](https://github.com/y22t19053/lean4-ford-menelaus)** | Lean 4 `v4.37.0` + `mathlib4` (`Apache-2.0`) | **Zero-`sorry`, standard-axioms-only formalizations** of **Ford's theorem (`Q190026`)** on tangent Ford circles and coordinate-free **Menelaus's theorem (`Q193882`)** over arbitrary fields and normed affine spaces complementing `Mathlib.LinearAlgebra.AffineSpace.Ceva`. |
| **[verified-archival-ciphers-oeis-2026](https://github.com/y22t19053/verified-archival-ciphers-oeis-2026)** | Python 3 (`fractions.Fraction` exact arithmetic) | **Reproducible exact-arithmetic geometric packings & combinatorial verifiers**, including **`19` certified unequal-circle product-of-radii records** (`n = 5, 6, 8, 9, 11..25`, up to `+66.30%` over the `5×5` uniform grid at `n = 25`) published on **[Erich Friedman's Math Magic (Dec 2019)](https://erich-friedman.github.io/mathmagic/1219.html)**. |

### Upstream Benchmark Contributions & Institutional Uptake

- **Historical Cryptanalysis & Cicada 3301 Benchmarks**: Merged primary-scan cipher solutions and blind running-key breakers in **[dbourdeau/cyphersolver](https://github.com/dbourdeau/cyphersolver)** (`#2462` Henry Debosnys 1883 corpus audit, `#2467` Count Bernstorff 1796 diplomatic cipher; open `#2470` *Liber Primus* 75-page corpus reconciliation & 5-control verifier) and **[Dukotah/cicada3301](https://github.com/Dukotah/cicada3301)** (`#54` C21 6-family blind running-key solver; open `#61` C23 5-tier blind solver crossing `66.4%–83.2%` across Tiers A, B, D, and E).
- **Lean 4 / Mathlib Formalizations**: Native `leanprover-community/mathlib4` PRs for coordinate-free **Menelaus's theorem** ([`#47484`](https://github.com/leanprover-community/mathlib4/pull/47484), `Q193882`) and **Ford circles / Ford's theorem** ([`#47486`](https://github.com/leanprover-community/mathlib4/pull/47486), `Q190026`).
- **Geometric Optimization Leaderboard**: `19` improved unequal-circle packings in a unit square (`n = 5..25`) verified in exact rational arithmetic and published live on **[Erich's Packing Center / Math Magic (`1219.html`)](https://erich-friedman.github.io/mathmagic/1219.html)**.
- **Museum & Archival Cataloguing Contributions**: Open curatorial errata, paleographic identifications, and IIIF metadata tables acknowledged or routed to cataloguing teams at the **British Library Endangered Archives Programme** (`EAP143`/`EAP460`), **Wellcome Collection** (`Collections Information`), **Stiftsbibliothek St. Gallen** (`Cod. Sang. 553` 5th-century *Vetus Latina* uncial offset), **Archivo de la Corona de Aragón** (`Sástago 193` & `Reserva 12`), **Uppsala University Library** (`O okat. 86` & `O Rosen X:14`), and **Tallinn City Archives** (`NYPL MssCol 948` Reval charters, `1331–1546`).

### Agent Verification & Prose / Rhetoric Tooling

| Repository | Stack | What it does |
|---|---|---|
| **[game-de-ai](https://github.com/y22t19053/game-de-ai)** | Node.js ≥22 + Python 3 (0 deps) | **Adversarial delivery court (`court.mjs`) + cross-engine truth gates + 8 agent workflow skills** for shipping games without AI slop. Enforces code-level rejection rules (`SELF_VERIFICATION`, `JUDGE_IS_AUTHOR`, `EVIDENCE_LAUNDERING`, SHA-sealed jury ballots), blocks `>1000`-line monoliths, silent WebGL-to-Canvas2D fallbacks, pure-sine fake foley, and prose "period cancer" (`copy_scan.py` G01–G17). |
| **[novel-lint](https://github.com/y22t19053/novel-lint)** | Python 3.9+ (stdlib only) | **Two-tier Chinese prose linter** with CI exit codes. Splits millisecond deterministic checks (`writing_scan.py` — simile runs, telegraph "period cancer", fake-colloquial padding, direct emotion labels, semicolon overload) from OpenAI-compatible / Ollama LLM judgment (`writing_check.py`) with verbatim `grep`-verifiable quotes. |
| **[yanyan](https://github.com/y22t19053/yanyan)** | Python 3.8+ (stdlib only) | **Conversational manipulation & rhetoric structure analyzer.** Scores dialogues across 6 structural axes (Barnum vagueness, double-bind cold reading, fear-to-cure chains, isolation cues, divination misuse, persona contradictions) backed by an 84-check zero-false-positive regression suite. |

### Shipped Games & Web Tools

| Project | Stack / Live Link | Summary |
|---|---|---|
| **[roll-cut-die](https://github.com/y22t19053/roll-cut-die)** | Godot 4.3 · **[Play on itch.io](https://y22t19053.itch.io/roll-cut-die)** | Isometric soundstage roguelike (4 acts, 12 sets). Every finished take is recorded and walks the stage floor back toward you on the next take. Submitted to GitHub Game Off 2026 & Tiny Loop Jam 2026. |
| **[drop](https://github.com/y22t19053/drop)** | Vanilla JS + CF Worker · **[Live App](https://y22t19053.github.io/drop/)** | Zero-build static media & LivePhoto extractor running on GitHub Pages, with an optional single-file Cloudflare Worker edge relay. |
| **[FuShengPai](https://github.com/y22t19053/FuShengPai)** | Vanilla JS · **[Live App](https://y22t19053.github.io/FuShengPai/)** | Open-source card-based decision reflection web tool. |
| **[heli-suspect](https://github.com/y22t19053/heli-suspect)** | Vanilla JS | Two-player courtroom bluffing & hidden-testimony card game. |

### Engineering Principles

- **Skills rely on compliance; courts rely on code rejection.** When an agent both writes and verifies an artifact, "all checks green" only proves the checks stopped where the author stopped.
- **Deterministic first, LLM second.** Anything regex, AST, CP-SAT, exact rational arithmetic, or swept-segment geometry can decide should never burn tokens or hallucinate; save model calls for ambiguity and verify every claim against primary scans or verbatim quotes.
- **Zero unnecessary dependencies.** CLI tools in pure Python `stdlib` or single-file Node ESM stay runnable years later without broken lockfiles.
