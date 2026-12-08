# speakershaha

Undergraduate in Electronic Information Engineering at Southwest University

[Portfolio](https://speakershaha.github.io) · [Email](mailto:hanxiaosheng536@gmail.com) · [CV available on request](mailto:hanxiaosheng536@gmail.com?subject=CV%20Request)

<!-- When the CV is public, point the request link to the portfolio's assets/cv/CV.pdf. -->

## Featured Work

| Track | Project | Evidence |
| --- | --- | --- |
| Signal Processing & Empirical Benchmarking | [robust-psd-bench](https://github.com/speakershaha/robust-psd-bench) · v0.5.0 · MIT · Python ≥ 3.11<br>[![Benchmark CI](https://github.com/speakershaha/robust-psd-bench/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/speakershaha/robust-psd-bench/actions/workflows/ci.yml) | Reproducible PSD benchmarks under burst interference ([Report](https://github.com/speakershaha/robust-psd-bench/blob/main/docs/REPORT.md)):<br>• **M1:** Fragmenting a 256-sample burst into single samples raised Median Welch MAE by **+3.8823 dB** (95% CI 3.8589–3.9057).<br>• **M2 (128 seeds, L=16):** Blind MAD-Schwock cut MAE **1.9110 → 0.9716 dB**; support-counting oracle hit **4.3137 dB**.<br>• **M3 (matched 16/63 masks):** Concentrating vs. dispersing lowered MAE by **0.5923 dB** (Median Welch) and **1.0436 dB** (UTOSF).<br>• **M4 (6 NOAA/Navy SanctSound CC0 sites, 114 pairs):** UTOSF achieved lowest MAE (**3.3572 dB** paired vs. 3.9741 Median / 5.6829 Mean; **3.9769 dB** adjacent vs. 4.3890 Median); Blind MAD (**4.3425 dB** paired) trailed Median Welch on real-site average.<br>• **M5 (600 AR(2) records, r=0.95, 75% overlap):** Equivalent-count adjustment (13 frames → **7.030**) restored 95% peak CI coverage **90.50% → 95.83%** (Hann peak attenuation **0.277 dB**). |
| Signal Processing & Empirical Benchmarking | [robust-psd-c](https://github.com/speakershaha/robust-psd-c) · [v0.1.0](https://github.com/speakershaha/robust-psd-c/releases/tag/v0.1.0) · MIT · C99 · CMake/CTest<br>[![C99 library CI](https://github.com/speakershaha/robust-psd-c/actions/workflows/ci.yml/badge.svg)](https://github.com/speakershaha/robust-psd-c/actions/workflows/ci.yml) | Streaming PSD library with zero core heap allocation (`nm -u`), 0 B each in `.data` and `.bss`, a **76,582 B** caller-owned workspace (`N=256`, `hop=128`, `Kmax=63`), and a **448 B** maximum single core stack frame.<br>Python ↔ C99 golden tests covered **14,124 PSD comparisons** and **874,656 mask-bit comparisons** across 128 held-out Q1 seeds × 9 conditions plus 25 boundary fixtures. Maximum bin error was **3.42e-14 dB**, maximum band MAE difference was **7.11e-15 dB**, and mask agreement was **100%** (max Δp̂ = 0).<br>The software-only HIL fault harness passed with **287 event rows per run** on GCC and MSVC.<br>Host timing (Windows x86-64, GCC 16.2.0, Intel Core Ultra 9 275HX, 120 measured records) was **93.8 / 166.2 µs** (P50 / P99) to push a complete record and **130.5 / 220.8 µs** for a record-end Blind MAD-Schwock query. |
| Formal Verification & Open-Source Contributions | [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures) | Lean 4 formalizations. [Pull requests](#open-source-contributions) |
| AI Engineering & Reproducible Tooling | [gemini-codex-bridge](https://github.com/speakershaha/gemini-codex-bridge) · v2.0.1 · MIT · Node.js ≥ 24 ESM<br>[![Bridge CI](https://github.com/speakershaha/gemini-codex-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/speakershaha/gemini-codex-bridge/actions/workflows/ci.yml) | T3 Code native delegation templates and academic/review checklists, plus a standalone local MCP bridge. The bridge pins `@modelcontextprotocol/sdk@1.32.2` and `@openai/codex-sdk@0.173.0` and uses a SQLite task and receipt ledger, deduplication, and a read-only sandbox (`shell_tool: false`). Includes a 10-test offline suite and a zero-token mock demo. |
| AI Engineering & Reproducible Tooling | [mcp-fixture-diff](https://github.com/speakershaha/mcp-fixture-diff) · v0.2.0 | Fixture diffing utility for reproducible MCP workflows. |

## Open-Source Contributions

**google-deepmind/formal-conjectures** · Lean 4

- [PR #9630 · Terai’s conjecture on exponential equations](https://github.com/google-deepmind/formal-conjectures/pull/9630)
- [PR #9649 · Cyclic Legendre pairs conjecture](https://github.com/google-deepmind/formal-conjectures/pull/9649)

<!-- Add future upstream PRs here as Markdown list items with the repository, PR number, public URL, and any verified status. -->

## Technical Stack

- **Scientific and embedded computing** — Python, pytest, Ruff, C99, CMake/CTest
- **Formal verification** — Lean 4
- **Developer tooling and CI** — TypeScript SDK integration from Node.js ESM, SQLite, GitHub Actions
