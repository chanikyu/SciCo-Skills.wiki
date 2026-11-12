# 📈 transcriptome-analysis

[English](transcriptome-analysis) · 🌐 **한국어** · [日本語](transcriptome-analysis-ja) · [中文](transcriptome-analysis-zh) · [Español](transcriptome-analysis-es)

표준 **벌크 RNA-seq** 파이프라인 — QC → 정량 → **차등 발현(differential expression)** →
농축 분석(enrichment) — 원시 FASTQ 또는 유전자 카운트 행렬로부터. 다른 SciCo 스킬과 동일한 설계: 어느
단계에서든 시작, conda로 관리되는 도구, 사용자가 제공하는 레퍼런스. DE는 **pydeseq2**(DESeq2 모델, 순수
Python)를 사용하며, 그림은 [scientific-data-viz](scientific-data-viz-ko)를 재사용합니다.

## 🤖 Claude에서 사용하기

> *"이 카운트 행렬로 transcriptome-analysis 실행, condition = treatment."*
>
> *"FASTQ에서 RNA-seq: salmon quant → pydeseq2 DE → volcano + PCA"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-workflow.png" width="92%" alt="transcriptome-analysis pipeline: FASTQ → QC + quantification → gene count matrix → differential expression + enrichment → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ ─(quantify, --aligner salmon | kallisto | star)→ gene × samples counts
counts + metadata ─(pydeseq2: size factors → dispersion → Wald → BH-FDR)→ DE genes ─(enrichment)→
→ tables/ images/ (PCA, volcano, heatmap) script/ logs/ report.md
```

어느 단계에서든 시작: **FASTQ → 전체; 유전자 카운트 행렬 → DE부터; DE 테이블 → 그림.**

## 예시 출력

합성 카운트(2000 유전자 × 12 샘플, Control vs Treatment)에 대한 실제 **pydeseq2** 실행 — **A**
샘플 PCA(95% 타원), **B** 볼케이노(DE 유전자), **C** 히트맵(상위 DE 유전자). [scientific-data-viz](scientific-data-viz-ko)에
의해 정확히 코드로 렌더링됨; 입력은 시뮬레이션 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-example.png" width="96%" alt="transcriptome-analysis result: PCA, volcano, heatmap"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/transcriptome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / count matrix (stage auto-detected)
    metadata="metadata.csv",      # sample_id + condition column
    condition="condition",
    out_dir="results",
    aligner="salmon",             # quantifier (e.g. salmon)
    ref_level=None,               # baseline/control level of the condition
    min_count=10,                 # low-count gene filter
    padj_thr=0.05, lfc_thr=1.0,
    threads=4,
)
```

## 참고

- pydeseq2는 원시 **카운트**(TPM/FPKM 아님)가 필요합니다; 저카운트 유전자는 필터링되고 보고됩니다.
- 레퍼런스 인덱스 / GTF / 유전자 세트는 사용자가 제공합니다; 최초 사용 시 `scico-transcriptome` 환경. [Installation](Installation-ko)을 참고하세요.

---

[← 홈](Home-ko)
