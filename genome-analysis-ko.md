# 🔬 genome-analysis

[English](genome-analysis) · 🌐 **한국어** · [日本語](genome-analysis-ja) · [中文](genome-analysis-zh) · [Español](genome-analysis-es)

표준 **세균 분리주** 게놈 백본 — 리드 QC → 어셈블리 → 어셈블리 QC →
어노테이션 → 종 동정 — 원시 FASTQ 또는 어셈블된 contig FASTA로부터. [shotgun-analysis](shotgun-analysis-ko)와
동일한 설계: 어느 단계에서든 시작, conda로 관리되는 도구, 사용자가 제공하는
데이터베이스, 구조화된 출력 + 로그.

## 🤖 Claude에서 사용하기

**분리주를 Claude에게 설명하면** — conda 환경을 설정하고, 각 단계를 실행하며(로그 저장),
출력물로 안내합니다. 예를 들어:

> *"이 분리주의 리드를 어셈블하고 어노테이션한 다음, 종을 동정해줘."*
>
> *"contigs.fasta로 genome-analysis 실행 — QUAST + CheckM2 + Bakta + GTDB-Tk"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-workflow.png" width="92%" alt="genome-analysis pipeline: FASTQ → read QC → assembly → assembly QC, annotation and species identification → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ trimmed ─(assembler)→ contigs.fasta
  assembler — Illumina: SPAdes / Unicycler / Shovill / SKESA · long: Flye / Canu / Raven · hybrid: Unicycler(+long)
contigs.fasta ┬─(QUAST + CheckM2)→ assembly QC
              ├─(Bakta | Prokka)→ annotation
              └─(GTDB-Tk | fastANI)→ species identification
→ assembly/ qc/ annotation/ species/ logs/ report.md
```

어느 단계에서든 시작: **FASTQ → 전체 파이프라인; contig FASTA → 어셈블리 QC부터.**

## 예시 출력

실제 실행 — 실제 레퍼런스(*M. genitalium*, 580 kb)에서 시뮬레이션한 리드에 대해 QC → SPAdes 어셈블리 → QUAST → prodigal:
**A** 어셈블리 연속성(2 contig, N50 410 kb, **게놈의 99.7% 복원**),
**B** contig 크기, **C** 어셈블리 vs 레퍼런스(GC 일치). [scientific-data-viz](scientific-data-viz-ko)에 의해
정확히 코드로 렌더링됨. (GTDB-Tk와 CheckM2를 이용한 종 동정은 사용자가 제공하는 대용량 DB를 사용하며 — 표시되지 않음.)

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-example.png" width="96%" alt="genome-analysis result: assembly contiguity, contig sizes, assembly vs reference (matching GC)"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/genome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / contigs FASTA / genome (stage auto-detected)
    out_dir="results",
    assembler="spades",           # short-read assembler (long/hybrid also supported)
    long_reads=None,              # path to long reads to enable hybrid assembly
    annotator="bakta",            # or "prokka"
    speciesid="gtdbtk",           # or "fastani"
    threads=8,
)
```

## ⚠️ 실행 전 주의 사항

- **데이터베이스는 크고 사용자가 제공합니다:** **GTDB-Tk ~100 GB**, Bakta ~30–70 GB, CheckM2
  (작음). DB가 없으면 → 해당 단계는 안내와 함께 건너뛰며, 절대 위조하지 않습니다.
- **어셈블리 QC(QUAST + CheckM2)는 어노테이션 전에 실행**되어, 어노테이션을 믿기 전에
  어셈블리가 신뢰할 만한지 알 수 있게 합니다.
- **범위 밖(별도 스킬):** MLST / 혈청형 분석 → [strain-typing](strain-typing-ko);
  AMR / 병독성 / 플라스미드 → [amr-profiling](amr-profiling-ko).
- **앞단 단계는 아직 종단 검증되지 않았습니다** — 표준 도구 명령어이며, 여러분의 데이터로 확인하세요.

## 환경

하나의 conda 환경, **`scico-genome`** — 최초 사용 시 생성됩니다(먼저 확인함). [Installation](Installation-ko)을 참고하세요.

---

[← 홈](Home-ko)
