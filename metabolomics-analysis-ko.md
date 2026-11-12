# ⚛️ metabolomics-analysis

[English](metabolomics-analysis) · 🌐 **한국어** · [日本語](metabolomics-analysis-ja) · [中文](metabolomics-analysis-zh) · [Español](metabolomics-analysis-es)

**업스트림(upstream)** 비표적(untargeted) 메타볼로믹스 파이프라인 — 원시 LC-MS / GC-MS 스펙트럼 → **주석된 피처
테이블(annotated feature table)** — [microbiome-metabolome-analysis](microbiome-metabolome-analysis-ko)(다운스트림
통계)가 이미 완료되었다고 가정하는 바로 그 절반. 검출 → 정렬 → QC → **주석(annotation)**, **LC-MS와
GC-MS 모두** 지원. 다른 SciCo 스킬과 동일한 설계이며, 그림은 [scientific-data-viz](scientific-data-viz-ko)를 재사용합니다.

## 🤖 Claude에서 사용하기

> *"이 mzML 디렉터리에 metabolomics-analysis를 LC-MS로 실행한 다음, 이 MoNA 라이브러리로 주석을 달아줘."*
>
> *"이 피처 테이블(pooled QC + 블랭크)을 QC하고 드리프트 보정한 다음 → 통계로 넘겨줘"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-workflow.png" width="92%" alt="metabolomics-analysis pipeline: raw LC-MS / GC-MS → feature detection → feature QC → annotation → output"/>
</p>

```
raw (mzML/.CDF) ┬─ LC-MS ── feature detection (asari [Python] / XCMS) → RT alignment → gap-fill → isotope/adduct
                └─ GC-MS ── deconvolution (eRah / MS-DIAL) → retention index (RIAssigner) → EI matching
feature table ─(QC: pooled-QC RSD filter + blank filter + QC-RLSC drift correction)→ clean table
clean table + per-feature spectra ─(annotate: matchms spectral match, precursor-gated → MSI level)→ annotations
→ tables/ (feature_table_clean.csv, annotations.csv) images/ (QC RSD, annotation MSI) logs/ report.md
```

어느 단계에서든 시작 가능: **mzML → 전체 실행; 피처 테이블 → QC + 주석; 주석된 테이블 → 통계.**

## 예시 출력

합성 LC-MS 데이터(pooled QC + 블랭크 포함 30개 샘플, 200개 피처)에 대해 스킬로 실제 실행한 결과 —
**A** pooled-QC RSD 필터(재현성), **B** QC-RLSC 드리프트 보정(주입 순서에 따른 원본 대 보정본),
**C** 주석 신뢰도(MSI 레벨 — 대부분의 피처는 추정(putative)/미지(unknown)이며, 이것이 정직한 현실입니다).
[scientific-data-viz](scientific-data-viz-ko)로 코드 렌더링되었으며, 입력은 시뮬레이션된 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-example.png" width="96%" alt="metabolomics-analysis result: QC RSD, QC-RLSC drift correction, annotation MSI levels"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/metabolomics-analysis")
import pipeline
pipeline.run(
    input_path="feature_table.csv",  # raw dir (feature detection) or feature table (stage auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    out_dir="results",
    platform="lc",                   # "lc" (LC-MS) or "gc" (GC-MS)
    engine="asari",                  # LC feature-detection engine
    mode="pos",                      # ionization mode: "pos" or "neg"
    max_rsd=0.30,                    # drop features with QC RSD above this
)
```

## 참고

- **QC 순서**: 블랭크 필터 → QC-RLSC 드리프트 보정 → RSD 필터(드리프트를 RSD보다 먼저).
- **주석(annotation)**에는 피처별 MS2/EI 스펙트럼 + 라이브러리가 필요합니다; **레벨 2는 전구체(precursor)
  정밀 질량 일치가 필요**하며 — 스펙트럼만으로 일치하면 레벨 3입니다; 대부분의 비표적 피처는 레벨 2–3(추정, putative)입니다.
- **GC-MS 디컨볼루션은 eRah / MS-DIAL을 래핑**합니다(순수 Python 옵션 없음); 알케인/FAME 레퍼런스가
  주어지면 RIAssigner를 통해 RI(retention index)를 계산합니다. 환경(env) `scico-metabolomics`. [Installation](Installation-ko) 참고.

---

[← Home](Home-ko)
