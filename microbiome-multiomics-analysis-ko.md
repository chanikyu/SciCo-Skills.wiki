# 🔗 microbiome-multiomics-analysis

[English](microbiome-multiomics-analysis) · 🌐 **한국어** · [日本語](microbiome-multiomics-analysis-ja) · [中文](microbiome-multiomics-analysis-zh) · [Español](microbiome-multiomics-analysis-es)

**동일한 샘플**에서 얻은 두세 개의 짝지어진 오믹스 — 메타지놈(분류군 / 기능), 메타전사체
(발현), 메타볼롬(대사물질) — 를 하나의 분석으로 **통합**합니다: 어느 계층(layer)이 condition
신호를 담고 있는지, 어떤 피처가 계층 간에 결합하는지, 그리고 계층들이 서로 일치하는지를 봅니다. 다른
SciCo 스킬과 동일한 설계이며, 그림은 [scientific-data-viz](scientific-data-viz-ko)를 재사용합니다. 오믹스별
스킬([shotgun-analysis](shotgun-analysis-ko),
[metatranscriptome-analysis](metatranscriptome-analysis-ko),
[microbiome-metabolome-analysis](microbiome-metabolome-analysis-ko))을 기반으로 하므로, 먼저 그 스킬들을 실행해 각 테이블을 얻으세요.

## 🤖 Claude에서 사용하기

> *"이 메타지놈 + 메타볼롬 테이블을 통합해줘, condition = disease."*
>
> *"이 짝지어진 오믹스에 대해 오믹스 간 상관 네트워크 + MOFA 팩터"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-workflow.png" width="92%" alt="microbiome-multiomics-analysis pipeline: paired omic tables → align + transform → per-omic footprint, cross-omic correlation, concordance → output"/>
</p>

```
{omic tables} + metadata ─(align samples; report drops)→ per omic ─(CLR [compositional] · log+scale [metabolome])→
 per omic ── PERMANOVA (Aitchison) + dispersion check → condition footprint (R², p) per layer
 cross-omic ── Spearman correlation (A×B) + BH-FDR → significant pairs + bipartite network
 concordance ── Procrustes (PCoA overlay) + Mantel → do the layers arrange samples congruently?
 (optional) MOFA+ shared factors · concatenated-CLR PLS-DA (DIABLO substitute)
→ tables/ images/ (correlation heatmap, PERMANOVA, Procrustes) script/ logs/ report.md
```

## 예시 출력

합성 **짝지어진 3-오믹스**(샘플 30개, Healthy vs Disease)에 대해 스킬로 실제 실행한 결과 — **A**
오믹스별 PERMANOVA(condition 발자국), **B** 오믹스 간 Spearman ρ 히트맵(BH-FDR; 결합된
분류군–대사물질 블록이 보임), **C** Procrustes + Mantel 일치도. [scientific-data-viz](scientific-data-viz-ko)로
코드 렌더링; 입력은 시뮬레이션된 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-example.png" width="96%" alt="microbiome-multiomics-analysis result: PERMANOVA per omic, cross-omic correlation heatmap, Procrustes concordance"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/microbiome-multiomics-analysis")
import pipeline
pipeline.run(
    omics={                       # one table per omic (samples x features)
        "microbiome": "genus.csv",
        "metabolome": "metabolites.csv",
    },
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    min_overlap=8,                # min shared samples required across omics
    top_n=200,                    # features kept per omic for integration
    do_mofa=False,                # True to add MOFA+ latent factors
    do_plsda=False,               # True to add PLS-DA
)
```

## 참고

- **조성적(compositional) 오믹스는 CLR 변환**을 거친 뒤 상관/PERMANOVA에 사용합니다(원시 상대
  존재비는 허위 음의 상관을 만듭니다). 메타볼롬은 log 변환 후 스케일링합니다.
- 오믹스 간 검정은 (유병률 / 상위 N개로) 제한되며 **오믹스 쌍별로** BH-FDR 보정됩니다. 검정한
  개수를 함께 보고합니다. 상관관계 ≠ 인과관계이며, 짝지어진 샘플이 약 20개 미만이면 탐색적 수준입니다.
- **DIABLO는 R 전용**이므로, 연결된(concatenated) CLR PLS-DA를 대체 방안으로 제공합니다. 환경 `scico-multiomics`.
  [Installation](Installation-ko)을 참고하세요.

---

[← Home](Home-ko)
