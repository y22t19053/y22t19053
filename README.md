# MacGuffin Works (`@y22t19053`)

Independent developer building small games in **Godot 4 / Web** and **deterministic verification harnesses** that stop coding agents from grading their own homework.

---

### Agent Verification & Hybrid LLM Tooling

| Repository | Stack | What it does |
|---|---|---|
| **[game-de-ai](https://github.com/y22t19053/game-de-ai)** | Node.js ≥22 + Python 3 (0 deps) | **Adversarial delivery court (`court.mjs`) + cross-engine truth gates + 8 agent workflow skills** for shipping games without AI slop. Enforces code-level rejection rules (`SELF_VERIFICATION`, `JUDGE_IS_AUTHOR`, `EVIDENCE_LAUNDERING`, SHA-sealed jury ballots), blocks `>1000`-line monoliths, silent WebGL→Canvas2D fallbacks, pure-sine `Oscillator` fake foley, and prose "period cancer" (`copy_scan.py` G01–G17), and documents a zero-pollution Godot 4 Movie Maker showcase pipeline (33 tests). |
| **[novel-lint](https://github.com/y22t19053/novel-lint)** | Python 3.9+ (stdlib only) | **Two-tier Chinese prose linter** with CI exit codes. Splits millisecond deterministic checks (`writing_scan.py` — simile runs, telegraph "period cancer", fake-colloquial profanity padding, direct emotion labels, semicolon overload) from OpenAI-compatible / Ollama LLM judgment (`writing_check.py`) with verbatim `grep`-verifiable quotes and adversarial false-positive filtering. |
| **[yanyan](https://github.com/y22t19053/yanyan)** | Python 3.8+ (stdlib only) | **Conversational manipulation & rhetoric structure analyzer.** Scores dialogues across 6 structural axes (Barnum vagueness, double-bind cold reading, fear-to-cure chains, isolation cues, Tarot + playing-card divination misuse, persona contradictions) backed by an 84-check zero-false-positive regression suite on clean conversations. |

---

### Shipped Games & Web Tools

| Project | Stack / Live Link | Summary |
|---|---|---|
| **[roll-cut-die](https://github.com/y22t19053/roll-cut-die)** | Godot 4.3 · **[Play on itch.io](https://y22t19053.itch.io/roll-cut-die)** | Isometric soundstage roguelike (4 acts, 12 sets). Every finished take is recorded and walks the stage floor back toward you on the next take. Submitted to GitHub Game Off 2026 & Tiny Loop Jam 2026. |
| **[drop](https://github.com/y22t19053/drop)** | Vanilla JS + CF Worker · **[Live App](https://y22t19053.github.io/drop/)** | Zero-build static media & LivePhoto extractor running on GitHub Pages, with an optional single-file Cloudflare Worker edge relay. |
| **[FuShengPai](https://github.com/y22t19053/FuShengPai)** | Vanilla JS · **[Live App](https://y22t19053.github.io/FuShengPai/)** | Open-source card-based decision reflection web tool. |
| **[heli-suspect](https://github.com/y22t19053/heli-suspect)** | Vanilla JS | Two-player courtroom bluffing & hidden-testimony card game. |

---

### Engineering Principles

- **Skills rely on compliance; courts rely on code rejection.** When an agent both writes and verifies an artifact, "all checks green" only proves the checks stopped where the author stopped.
- **No precision theater or monolith patch loops.** Static screenshots and 3-decimal console telemetry cannot substitute for continuous `20–35s` audio-verified gameplay footage; keep business modules `<=650` lines, halt after 2 consecutive assertion failures to re-verify geometry/architecture premises, and re-branch clean-room from a validated playtest baseline whenever feature creep degrades feel.
- **Deterministic first, LLM second.** Anything regex, AST, or swept-segment geometry can decide should never burn tokens or hallucinate; save model calls for ambiguity and verify every model claim against verbatim source quotes.
- **Zero unnecessary dependencies.** CLI tools in pure Python `stdlib` or single-file Node ESM stay runnable years later without broken lockfiles.
