# Jason Yao · MacGuffin Works (`@y22t19053`)

Independent researcher and developer turning cross-domain problems into **runnable software, reproducible verifiers, primary-source editions, playable games, and long-form writing**.

Projects on this account span multiple disciplines by design, but every public repository states **what claim or artifact it produces, how an independent reader can test or falsify it, and where external review currently stands**.

## External Verification Ledger

Different domains require different evidence standards: passing a local test suite or a proof kernel is not the same as upstream acceptance or specialist consensus. Results below separate externally accepted contributions from open submissions awaiting review.

### 1. Accepted & Published Upstream

- **Integer Sequences ([OEIS](https://oeis.org/))**: Published sequence extension **[`A362633`](https://oeis.org/A362633)** (`a(29)..a(40)`, exact counts of permutation-fair dice sets, credited as *Changrui Yao*).
- **Geometric Packing & Covering Records ([Erich's Packing Center](https://erich-friedman.github.io/packing/))**: **32 certified records** verified in exact rational / algebraic arithmetic and published live (*Changrui Yao*):
  - `19` unequal-circle product-of-radii packings in a unit square (`n = 5, 6, 8, 9, 11..25`) on **[Math Magic (`1219.html`)](https://erich-friedman.github.io/mathmagic/1219.html)**
  - `6` circles-covering-squares records (`n = 13..18`) on **[`circovsqu`](https://erich-friedman.github.io/packing/circovsqu/)**
  - `7` triangles-covering-triangles records (`n = 18..24`) on **[`tricovtri`](https://erich-friedman.github.io/packing/tricovtri/)**
- **IIIF Ecosystem Registry ([IIIF/awesome-iiif](https://github.com/IIIF/awesome-iiif))**: Merged **[`#505`](https://github.com/IIIF/awesome-iiif/pull/505)** indexing `han-forensics` under Image Tools.
- **Historical & Classical Cipher Benchmarks**:
  - **[dbourdeau/cyphersolver](https://github.com/dbourdeau/cyphersolver)**: Merged **[`#2462`](https://github.com/dbourdeau/cyphersolver/pull/2462)** (Henry Debosnys 1883 4-page `1,081`-glyph primary-scan audit), **[`#2467`](https://github.com/dbourdeau/cyphersolver/pull/2467)** (Count Bernstorff 1917 German Diplomatic Hat Code 75 expansion to `797` entries & Foreign Office No. 206 text), and **[`#2470`](https://github.com/dbourdeau/cyphersolver/pull/2470)** (*Liber Primus* Top 25 `#4` 75-page corpus reconciliation & 5-control verifier).
  - **[Dukotah/cicada3301](https://github.com/Dukotah/cicada3301)**: Merged **[`#54`](https://github.com/Dukotah/cicada3301/pull/54)** (`C21` blind 60-rune classical cipher solver, `12/12` across `113` held-out seeds).

### 2. Open Submissions & Under External Review

- **Lean 4 / Mathlib ([leanprover-community/mathlib4](https://github.com/leanprover-community/mathlib4))**:
  - **[`#47486`](https://github.com/leanprover-community/mathlib4/pull/47486)** — Zero-`sorry` formalization of **Ford's theorem (`Q190026`)** on tangent Ford circles (*open, CI build passing, awaiting maintainer review*).
  - **[`#47484`](https://github.com/leanprover-community/mathlib4/pull/47484)** — Coordinate-free **Menelaus's theorem (`Q193882`)** (*closed in favor of and consolidated into active upstream PR [`#39809`](https://github.com/leanprover-community/mathlib4/pull/39809) per maintainer guidance*).
- **Blind Running-Key Cryptanalysis ([Dukotah/cicada3301](https://github.com/Dukotah/cicada3301))**: **[`#61`](https://github.com/Dukotah/cicada3301/pull/61)** — `C23` five-tier blind running-key solver crossing `66.4%` (Tier A), `67.2%` (Tier B), `75.2%` (Tier D), and `83.2%` (Tier E) (*open, awaiting benchmark review*).
- **OEIS Pending Queue**: **`A403805`** (Erdős Problem `#535` $f_3(n)$ exact values, *proposed draft awaiting OEIS editorial review*).
- **Standards & Museum Cataloguing Submissions**:
  - **Unicode Script Encoding Working Group**: Docketed as **`SEW/26-153`** (`2026-12-15`, *Shuishu* `ISO 15924 Shui/530` 852-codex IIIF attestation; *awaiting working-group review*).
  - **Institutional Curatorial Errata**: IIIF canvas-level errata and physical-format identifications acknowledged and routed to cataloguing teams at the **British Library EAP** (`EAP143`/`EAP460`), **Wellcome Collection** (`Collections Information`), **Stiftsbibliothek St. Gallen** (`Cod. Sang. 553`), **Archivo de la Corona de Aragón**, **Uppsala University Library**, and **Tallinn City Archives** (*routed for curatorial evaluation; catalogue updates remain at each institution's discretion*).

## Repository Map & Lifecycle Status

Repositories follow four explicit operational states so breadth never depends on memory: **`Active`** (currently under iteration), **`Awaiting Review`** (artifact complete, tracking external feedback), **`Stable`** (shipped runnable tool, game, or edition), and **`Archived`** (completed exploration preserved with reproducible scripts).

### Mathematics, Physics & Cybernetic Modeling

| Repository | Status | Evidence Standard | Scope |
| :--- | :---: | :--- | :--- |
| **[verified-archival-ciphers-oeis-2026](https://github.com/y22t19053/verified-archival-ciphers-oeis-2026)** | `Active` | Exact `Fraction` / SymPy certificates (`32` records live) | Exact-arithmetic geometric packings and coverings, C++17 OEIS sequence extensions, and standalone historical cipher verifiers. |
| **[lean4-ford-menelaus](https://github.com/y22t19053/lean4-ford-menelaus)** | `Awaiting Review` | Lean 4 `v4.37.0` kernel (`0 sorry`, standard axioms) | Standalone companion package for Ford's theorem (`Q190026`, `mathlib4#47486`) and coordinate-free Menelaus's theorem (`Q193882`). |
| **[dice-combinatorics-2026](https://github.com/y22t19053/dice-combinatorics-2026)** | `Stable` | Exact enumeration + OEIS `A362633` live | Exact enumeration of permutation-fair dice sets (`A362633`) and multi-tournament Schütte dice constructions. |
| **[padded-golomb-threshold-2026](https://github.com/y22t19053/padded-golomb-threshold-2026)** | `Stable` | Constructive proof + exhaustive checker | Proof of $a(n) = \text{A006463}(n)$ for OEIS `A400044` and exact sub-threshold schedules for Problem 4 of Gupta & O'Brien. |
| **[ark-81-coupled-lattice](https://github.com/y22t19053/ark-81-coupled-lattice)** | `Stable` | Zero-dep simulation + 6/6 deterministic audit tests | 81-scenario coupled-feedback audit (`2027Q1–2036Q4`) testing open-loop orbital AI compute extrapolations against physical bottleneck couplings. |

### Computational Philology & Historical Manuscripts

| Repository | Status | Evidence Standard | Scope |
| :--- | :---: | :--- | :--- |
| **[han-forensics](https://github.com/y22t19053/han-forensics)** | `Archived` | IIIF primary-scan coordinates + CP-SAT (`v1.2.0`) | 5-blade forensics engine separating mislabelled prints/rubbings from manuscripts across `533+` overseas records, exact `65`-edge *Guangyun* polyphonic cut, and 3D IAU 1976 compass precession (`IIIF/awesome-iiif#505`). |
| **[open-silkroad-eastasian-rare-texts](https://github.com/y22t19053/open-silkroad-eastasian-rare-texts)** | `Archived` | `18/18` verifiers + [Zenodo DOI](https://doi.org/10.5281/zenodo.25128423) (`v2.0.0`) | 29-track multilingual primary-source diplomatic editions and Renaissance/early-modern cipher reconstructions via strict IIIF region pointers. |
| **[shuishu-unicode-attestation-2026](https://github.com/y22t19053/shuishu-unicode-attestation-2026)** | `Awaiting Review` | `18,839` IIIF canvases + `SEW/26-153` filing | Full-corpus IIIF census of `852` endangered Sui *Shuishu* codices in BL `EAP143`/`EAP460`, rescuing `38` undated or misattributed volumes via sexagenary colophon checks. |
| **[xuannu-qimen-somatic-origins-2026](https://github.com/y22t19053/xuannu-qimen-somatic-origins-2026)** | `Awaiting Review` | Primary text alignment (`v1.0.0`, scholar correspondence) | Comparative philological study linking Tsinghua *Shifa* somatic diagrams, Nine-Palace hemerology, and an 18th-century 56-card cipher deck. |
| **[wellcome-ms3563-decipherment](https://github.com/y22t19053/wellcome-ms3563-decipherment)** | `Awaiting Review` | Folio-level cipher table (*historical claims open to review*) | Substitution-table decipherment and diplomatic transcription of the coded *Emerald Tablet* and red-ink formulae in Wellcome MS. 3563; proposed historical attributions await specialist paleographic review. |

### Agent Verification & Rhetoric / Prose Tooling

| Repository | Status | Evidence Standard | Scope |
| :--- | :---: | :--- | :--- |
| **[game-de-ai](https://github.com/y22t19053/game-de-ai)** | `Stable` | Adversarial `court.mjs` code-level rejection gates | Zero-dependency delivery court and 8 agent skills enforcing independent judge separation (`JUDGE_IS_AUTHOR`), monolith caps, and anti-slop prose/audio checks. |
| **[novel-lint](https://github.com/y22t19053/novel-lint)** | `Stable` | Deterministic stdlib AST/regex + verbatim quote check | Two-tier Chinese prose linter (`Python 3.9+`, 0 deps) catching telegraph "period cancer", simile runs, and fake-colloquial padding with CI exit codes. |
| **[yanyan](https://github.com/y22t19053/yanyan)** | `Stable` | `84`-check zero-false-positive regression suite | Six-axis conversational manipulation and rhetoric structure analyzer (Barnum vagueness, double-bind cold reading, fear-to-cure chains, persona shifts). |

### Shipped Games, Web Apps & Long-Form Writing

| Repository | Status | Delivery Format | Scope |
| :--- | :---: | :--- | :--- |
| **[roll-cut-die](https://github.com/y22t19053/roll-cut-die)** | `Archived` | Godot 4.3 · **[Play on itch.io](https://y22t19053.itch.io/roll-cut-die)** | Isometric soundstage roguelike (4 acts, 12 sets) where every prior take replays across the stage floor; shipped for GitHub Game Off 2026 & Tiny Loop Jam 2026. |
| **[heli-suspect](https://github.com/y22t19053/heli-suspect)** | `Stable` | Web / Windows Desktop / Android APK + AI bot tests | *Reasonable Doubt: Trial of the Century* (`合理怀疑·世纪审判`) — multiplayer & AI-backfilled courtroom bluffing and hidden-testimony game. |
| **[bie-bai-guan-gong](https://github.com/y22t19053/bie-bai-guan-gong)** | `Stable` | 59,158-char Monograph (`v1.0` PDF / Markdown / Web) | *Stop Worshipping Guan Gong* (`别拜关公`) — book-length historical and cultural critique published in full readable editions (Oct 2026). |
| **[FuShengPai](https://github.com/y22t19053/FuShengPai)** | `Stable` | Vanilla JS · **[Live App](https://y22t19053.github.io/FuShengPai/)** | Open-source card-based decision reflection tool hosted on GitHub Pages. |
| **[drop](https://github.com/y22t19053/drop)** | `Stable` | Vanilla JS + CF Worker · **[Live App](https://y22t19053.github.io/drop/)** | Zero-build static media and LivePhoto extractor running client-side on GitHub Pages with optional single-file edge relay. |

*(Remaining public repositories consist of active upstream contribution forks — `cyphersolver`, `cicada3301`, `mathlib4`, `awesome-iiif` — and the `y22t19053.github.io` static Pages root.)*

## Working Principles

- **Separate self-checks from external acceptance.** Code tests prove deterministic consistency; Lean kernels prove theorem validity relative to definitions; only upstream maintainers, editors, curators, and players grant external acceptance.
- **Deterministic first, model calls second.** Anything exact rational arithmetic, CP-SAT, swept-segment geometry, or zero-dependency parsers can decide should not rely on probabilistic generation.
- **Zero unnecessary dependencies & clean archival.** Pure `stdlib` CLI tools and static web builds stay runnable years after an exploration is paused or archived.
