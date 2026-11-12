# 🧪 metatranscriptome-analysis

[English](metatranscriptome-analysis) · 🌐 **한국어** · [日本語](metatranscriptome-analysis-ja) · [中文](metatranscriptome-analysis-zh) · [Español](metatranscriptome-analysis-es)

표준 **군집 RNA-seq(메타트랜스크립톰)** 파이프라인 — QC → 숙주 제거 → **rRNA 제거**
→ **활성** 군집의 기능적 + 분류학적 프로파일링 → 차등 존재비 + 다양성 —
원시 FASTQ 또는 존재비 테이블로부터. [shotgun-analysis](shotgun-analysis-ko)와 동일한 설계이며(이를
재사용), 차이점은 **rRNA 고갈(SortMeRNA)**과 프로파일링이 RNA에 대해 이뤄진다는 점입니다. 하류는
[amplicon-analysis](amplicon-analysis-ko) 코어를 재사용하고, 그림은 [scientific-data-viz](scientific-data-viz-ko)를 재사용합니다.

## 🤖 Claude에서 사용하기

> *"이 HUMAnN pathabundance 테이블로 metatranscriptome-analysis, condition = disease."*
>
> *"FASTQ에서 군집 RNA: SortMeRNA rRNA 제거 → HUMAnN → 차등 경로(pathway)"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-workflow.png" width="92%" alt="metatranscriptome-analysis pipeline: FASTQ → QC, host and rRNA removal → function / taxonomy profiling → community analysis → output"/>
</p>

```
raw FASTQ ─(fastp QC + host removal[opt])→ ─(rRNA removal: SortMeRNA)→ non-rRNA mRNA
mRNA ┬─(HUMAnN)→ pathway / gene-family abundance (function expression)
     └─(MetaPhlAn)→ species abundance (active community)
abundance (functions OR taxa) → CORE (reused): preprocess → alpha → beta (PCoA, PERMANOVA)
                              → differential abundance → tables/ images/ script/ logs/ report.md
```

어느 단계에서든 시작: **FASTQ → 전체; 기능/분류학적 존재비 테이블 → 다양성 + 차등.**

## 예시 출력

합성 경로 존재비 테이블(20 샘플, Healthy vs Disease)에 대한 **검증된 하류 분석**의
예시 — **A** 발현 경로 조성, **B** 알파 다양성, **C** 베타 다양성(Bray–Curtis
PCoA + PERMANOVA, 95% 타원), **D** 경로별 차등 발현. [scientific-data-viz](scientific-data-viz-ko)에 의해
정확히 코드로 렌더링됨; 입력은 시뮬레이션 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-example.png" width="96%" alt="metatranscriptome-analysis result: pathway composition, alpha, beta PCoA, differential by pathway"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/metatranscriptome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / abundance table (stage auto-detected)
    metadata="metadata.csv",      # sample_id + condition column
    condition="condition",
    out_dir="results",
    profiler="humann",            # functional/taxonomic profiler
    da_method="clr_test",         # differential abundance test
    metric="braycurtis",          # beta-diversity distance
    threads=4,
)
```

## 참고

- **rRNA 제거(SortMeRNA)는 메타트랜스크립톰에 필수**입니다; 제거된 % 가 보고됩니다.
- 여기서 존재비는 단순 존재 여부가 아니라 기능/분류군의 **발현**입니다.
- DB(숙주 / rRNA / HUMAnN / MetaPhlAn)는 사용자가 제공합니다; 최초 사용 시 `scico-metatx` 환경. [Installation](Installation-ko)을 참고하세요.

---

[← 홈](Home-ko)
