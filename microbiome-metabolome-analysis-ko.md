# ⚗️ microbiome-metabolome-analysis

[English](microbiome-metabolome-analysis) · 🌐 **한국어** · [日本語](microbiome-metabolome-analysis-ja) · [中文](microbiome-metabolome-analysis-zh) · [Español](microbiome-metabolome-analysis-es)

표준 **비표적 메타볼로믹스 통계 워크플로우** — **주석된 피처 테이블**에서 시작합니다
(MetaboAnalyst의 "Statistical Analysis" 범위; 원시 피크 피킹은 완료된 것으로 가정) — 필터링 →
정규화 → 변환 + 스케일링 → 단변량 → 다변량 → 히트맵 → 선택적 농축 분석. 다른 SciCo 스킬과 동일한
설계로, 어느 단계에서든 시작할 수 있으며 conda로 관리되는 **순수 Python** 통계입니다. 그림은
[scientific-data-viz](scientific-data-viz-ko)를 재사용합니다.

## 🤖 Claude에서 사용하기

> *"이 대사물질 테이블에 microbiome-metabolome-analysis를 실행해줘, group = condition."*
>
> *"메타볼로믹스 통계: PQN → log+Pareto → PLS-DA + VIP에 순열검정까지"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-workflow.png" width="92%" alt="microbiome-metabolome-analysis pipeline: annotated feature table → clean → normalize, transform, scale → univariate + multivariate statistics → output"/>
</p>

```
annotated table ─(clean: drop >50% missing → half-min impute → prevalence/variance filter, group-blind)→
   ─(normalize: PQN)→ ─(transform: log)→ ─(scale: Pareto)→
univariate: t / Mann-Whitney (2 grp) · ANOVA / Kruskal (>2) + fold-change → BH-FDR → volcano
multivariate: PCA → PLS-DA + VIP + CV accuracy + permutation test → heatmap (top features)
→ tables/ images/ (PCA, volcano, PLS-DA + VIP, heatmap) script/ logs/ report.md
```

어느 단계에서든 시작: **피처 테이블 → 전체 실행; 통계/결과 테이블 → 그림.**

## 예시 출력

합성 데이터(샘플 40개 × 대사물질 200개, Control vs Disease)에 대해 스킬로 실제 실행한 결과 — **A**
메타볼롬 PCA, **B** 단변량 볼케이노(BH-FDR), **C** 정직한 순열 *P* 값과 함께 표시한 PLS-DA 점수,
**D** VIP(>1) 기준 상위 피처. [scientific-data-viz](scientific-data-viz-ko)로 코드 렌더링; 입력은
시뮬레이션된 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-example.png" width="96%" alt="microbiome-metabolome-analysis result: PCA, volcano, PLS-DA, VIP"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/microbiome-metabolome-analysis")
import pipeline
pipeline.run(
    input_path="metabolites.csv", # samples x metabolites table
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    impute="halfmin",             # missing-value imputation
    norm="pqn",                   # normalization (probabilistic quotient)
    scale="pareto",               # scaling before multivariate stats
    padj_thr=0.05, lfc_thr=1.0,
)
```

## 참고

- 순서는 고정: **필터 → PQN → log + Pareto → 통계**, 모두 그룹 정보를 배제(group-blind)하여 누출(leakage)이 없습니다.
- **PLS-DA는 과적합됩니다** — CV 정확도와 순열검정을 항상 함께 보고합니다.
- 농축 분석(ORA)은 **별도의 헬퍼**(KEGG/HMDB ID 필요)로, 자동 실행되지 않습니다. 결과는 주석
  신뢰도(MSI 수준)의 불확실성을 그대로 물려받습니다. 순수 Python; 환경 `scico-metabolome`. [Installation](Installation-ko)을 참고하세요.

---

[← Home](Home-ko)
