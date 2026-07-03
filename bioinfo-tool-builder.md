# 🛠️ bioinfo-tool-builder

🌐 **English** · [한국어](bioinfo-tool-builder-ko) · [日本語](bioinfo-tool-builder-ja) · [中文](bioinfo-tool-builder-zh) · [Español](bioinfo-tool-builder-es)

Turn a **research goal into a validated, low-friction bioinformatics tool** — mostly autonomously.
It drives research → gap analysis → algorithm design → feasibility proof → scale-up → **honest
benchmark**, using **deep parallel-subagent** analysis of papers and existing tools, **conda-isolated**
development, and **two-lens review** (code + pipeline flow). It interrupts you **only at 4 critical gates**.

## 🤖 Use it in Claude

> *"Build a bioinformatics tool that <goal>, more accurate than the existing tools."*

Claude runs the whole pipeline and reports at the 4 gates — recommending **reuse** when an existing
tool already wins, and **STOP** when nothing genuinely beats the competitors.

## How it works

- **Deep survey** (parallel subagents): papers + existing tools → the SOTA baseline + the gap.
- **Gates**: G1 evaluable? · G2 **reuse / wrap / build** · G3 **Go/No-Go vs the real competitors** · G4 honest report.
- **Win condition** — closer to the **ground truth** than the actual competing tools (accuracy primary;
  speed/memory secondary; a **one-command CLI + low friction is required**).
- **Honesty** — beats nothing → **STOP**; a win over a trivial baseline is never sold as a win over the competitor.

## Example output

A demo run built **`kani`**, an ANI estimator, and benchmarked it **head-to-head against the real
competitor `sourmash`** on a simulated benchmark with exact truth. kani (adaptive *k*) ties sourmash at
low divergence and is **much closer to the true ANI at high divergence**, where fixed-*k* MinHash breaks.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/bioinfo-tool-builder-example.png" width="82%" alt="kani vs sourmash: ANI estimation error vs sequence divergence"/>
</p>

<p align="center"><sub>Example output from a demo run (simulated benchmark, exact truth). Lower = closer to the true ANI.</sub></p>

## Risk mitigations (built in)

- **Benchmark truth tiers** — established benchmark → simulate exact truth → orthogonal proxy → invariants.
- **Two-scale compute** — a tiny CPU tier for POC/tests, full-scale only after Go (resource estimate first).
- **No-claim-without-test** — a number is reported only from the tested harness; every "we beat SOTA" claim
  is **adversarially verified** by an independent subagent.

## Environment

Conda-isolated per concern (a dev env for the tool, separate pinned envs for the competitors); specs are
preserved in a manifest so the build is reproducible. See [Installation](Installation).

---

[← Home](Home)
