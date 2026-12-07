# MacGuffin Works (`@y22t19053`)

Independent developer building small games in **Godot 4 / Web** and **deterministic verification harnesses** that stop coding agents from grading their own homework.

---

### Agent Verification & Hybrid LLM Tooling

| Repository | Stack | What it does |
|---|---|---|
| **[game-de-ai](https://github.com/y22t19053/game-de-ai)** | Node.js ≥22 (0 deps, ESM) | **Adversarial delivery court (`court.mjs`) + 7 agent workflow skills** for shipping games without AI slop. Enforces hard rejection rules in code (`SELF_VERIFICATION`, `JUDGE_IS_AUTHOR`, `EVIDENCE_LAUNDERING`, SHA-sealed jury ballots) across 20 real cases and 468 hash-chained audit log entries. Built to pair with CLI coding agents (`grok-build`, Claude Code, Codex). |
| **[novel-lint](https://github.com/y22t19053/novel-lint)** | Python 3.9+ (stdlib only) | **Two-tier prose linter** with CI exit codes. Splits millisecond regex/statistical checks (`writing_scan.py`) from OpenAI-compatible / Ollama LLM judgment (`writing_check.py`), requiring verbatim `grep`-verifiable quotes and running an adversarial false-positive pass on every finding. |
| **[yanyan](https://github.com/y22t19053/yanyan)** | Python 3.8+ (stdlib only) | **Conversational manipulation & rhetoric structure analyzer.** Scores dialogues across 6 structural axes (Barnum vagueness, fear-to-cure chains, isolation cues, cold-reading echoes, persona contradictions) with strict zero-false-positive regression suites on clean conversations. |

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
- **Deterministic first, LLM second.** Anything regex, AST, or swept-segment geometry can decide should never burn tokens or hallucinate; save model calls for ambiguity and verify every model claim against verbatim source quotes.
- **Zero unnecessary dependencies.** CLI tools in pure Python `stdlib` or single-file Node ESM stay runnable years later without broken lockfiles.
