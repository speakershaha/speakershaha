# speakershaha

Undergraduate in Electronic Information Engineering at Southwest University

[Portfolio](https://speakershaha.github.io) · [Case Study (EN)](https://speakershaha.github.io/case-study/) · [中文长文](https://speakershaha.github.io/case-study/zh/) · [CV (PDF)](https://speakershaha.github.io/assets/cv/CV.pdf) · [Email](mailto:hanxiaosheng536@gmail.com)

## Featured Work

| Track | Project | Evidence |
| --- | --- | --- |
| Signal Processing & Empirical Benchmarking | [robust-psd-bench](https://github.com/speakershaha/robust-psd-bench) · v0.5.0 · MIT · Python ≥ 3.11<br>[![Benchmark CI](https://github.com/speakershaha/robust-psd-bench/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/speakershaha/robust-psd-bench/actions/workflows/ci.yml) | Reproducible PSD benchmarks under burst interference. [Empirical report](https://github.com/speakershaha/robust-psd-bench/blob/v0.5.0/docs/REPORT.md) · [Live Interactive Showcase](https://speakershaha.github.io/robust-psd-bench/)<br>• **M1:** Fragmenting a 256-sample burst into single samples raised Median Welch MAE by **+3.8823 dB** (95% CI 3.8589–3.9057).<br>• **M2 (128 seeds, L=16):** Blind MAD-Schwock cut MAE **1.9110 → 0.9716 dB**; support-counting oracle hit **4.3137 dB**.<br>• **M3 (matched 16/63 masks):** Concentrating vs. dispersing lowered MAE by **0.5923 dB** (Median Welch) and **1.0436 dB** (UTOSF).<br>• **M4 (6 NOAA/Navy SanctSound CC0 sites, 114 pairs):** UTOSF achieved lowest MAE (**3.3572 dB** paired vs. 3.9741 Median / 5.6829 Mean; **3.9769 dB** adjacent vs. 4.3890 Median); Blind MAD (**4.3425 dB** paired) trailed Median Welch on real-site average.<br>• **M5 (600 AR(2) records, r=0.95, 75% overlap):** Equivalent-count adjustment (13 frames → **7.030**) restored 95% peak CI coverage **90.50% → 95.83%** (Hann peak attenuation **0.277 dB**). |
| Signal Processing & Empirical Benchmarking | [robust-psd-c](https://github.com/speakershaha/robust-psd-c) · [v0.2.0](https://github.com/speakershaha/robust-psd-c/releases/tag/v0.2.0) · MIT · C99 · CMake/CTest<br>[![C99 library CI](https://github.com/speakershaha/robust-psd-c/actions/workflows/ci.yml/badge.svg)](https://github.com/speakershaha/robust-psd-c/actions/workflows/ci.yml) | Streaming PSD library with zero core heap allocation (`nm -u`), 0 B each in `.data` and `.bss`, a **76,582 B** caller-owned workspace (`N=256`, `hop=128`, `Kmax=63`), and a **448 B** maximum single core stack frame on Windows x86-64.<br>The ARM Cortex-M4F verification ELF used **16,025 B Flash** and **79,740 B static SRAM**, excluding the runtime stack. `librpsd_static.a` contained **5,630 B** of `.text` and 0 B each of `.rodata`, `.data`, and `.bss`.<br>Bare-metal QEMU `mps2-an386` passed **6/6** checks. ASan/UBSan covered **100,000 fuzz cases** and **1,740,906 API calls** with zero findings. [Technical Engineering Report](https://speakershaha.github.io/case-study/)<br>Python ↔ C99 golden tests covered **14,124 PSD comparisons** and **874,656 mask-bit comparisons** across 128 held-out Q1 seeds × 9 conditions plus 25 boundary fixtures. Maximum bin error was **3.42e-14 dB**, maximum band MAE difference was **7.11e-15 dB**, and mask agreement was **100%** (max Δp̂ = 0).<br>The software-only HIL fault harness passed with **287 event rows per run** on GCC and MSVC.<br>Host timing (Windows x86-64, GCC 16.2.0, Intel Core Ultra 9 275HX, 120 measured records) was **93.8 / 166.2 µs** (P50 / P99) to push a complete record and **130.5 / 220.8 µs** for a record-end Blind MAD-Schwock query. |
| Formal Verification & Open-Source Contributions | [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures) | Lean 4 formalizations. [Pull requests](#open-source-contributions) |
| AI Engineering & Reproducible Tooling | [gemini-codex-bridge](https://github.com/speakershaha/gemini-codex-bridge) · v2.0.1 · MIT · Node.js ≥ 24 ESM<br>[![Bridge CI](https://github.com/speakershaha/gemini-codex-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/speakershaha/gemini-codex-bridge/actions/workflows/ci.yml) | T3 Code native delegation templates and academic/review checklists, plus a standalone local MCP bridge. The bridge pins `@modelcontextprotocol/sdk@1.32.2` and `@openai/codex-sdk@0.173.0` and uses a SQLite task and receipt ledger, deduplication, and a read-only sandbox (`shell_tool: false`). Includes a 10-test offline suite and a zero-token mock demo. |
| AI Engineering & Reproducible Tooling | [mcp-fixture-diff](https://github.com/speakershaha/mcp-fixture-diff) · package 0.2.0<br>[![Fixture diff CI](https://github.com/speakershaha/mcp-fixture-diff/actions/workflows/ci.yml/badge.svg)](https://github.com/speakershaha/mcp-fixture-diff/actions/workflows/ci.yml) | Fixture diffing for reproducible MCP workflows. **26 tests** passed on Python 3.10 and 3.12. Trace classification scored **12/12 dev** and **6/6 holdout**, versus 8/12 and 5/6 for the schema-only baseline. |
| Embedded Verification & Reproducible Tooling | [my-agent-skills](https://github.com/speakershaha/my-agent-skills) · `c99-embedded-audit` | **6/6 routing cases**, with zero false positives or negatives. The static audit scanner was smoke-tested on `robust-psd-c@013c861`. [Evaluation report](https://github.com/speakershaha/my-agent-skills/blob/4cfed16edb94de6443cdc8b0982b52c6bc7c9912/c99-embedded-audit/EVAL_REPORT.md) |

## Open-Source Contributions

**ARM-software/CMSIS-DSP**

- [PR #389 · Fix strict aliasing in scalar FFT bit reversal](https://github.com/ARM-software/CMSIS-DSP/pull/389)

**numba/numba**

- [PR #11039 · Preserve 0-D array views with ellipsis indexing](https://github.com/numba/numba/pull/11039)
- [PR #11040 · Fix CFGraph postorder for cross edges](https://github.com/numba/numba/pull/11040)

**mne-tools/mne-python**

- [PR #14674 · Support pickling non-preloaded EpochsFIF](https://github.com/mne-tools/mne-python/pull/14674)

**google-deepmind/formal-conjectures**

- [PR #9630 · Formalize Terai’s conjecture](https://github.com/google-deepmind/formal-conjectures/pull/9630) — Passed cla/google and received approval from bocowgill.
- [PR #9649 · Formalize cyclic Legendre pairs](https://github.com/google-deepmind/formal-conjectures/pull/9649)

## Technical Stack

- **Scientific and embedded computing** — Python, pytest, Ruff, C99, CMake/CTest
- **Formal verification** — Lean 4
- **Developer tooling and CI** — TypeScript SDK integration from Node.js ESM, SQLite, GitHub Actions
