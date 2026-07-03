# 🧬 amplicon-analysis

[English](amplicon-analysis) · 🌐 **한국어** · [日本語](amplicon-analysis-ja) · [中文](amplicon-analysis-zh) · [Español](amplicon-analysis-es)

표준 **16S/ITS 마이크로바이옴** 워크플로우를 처음부터 끝까지 — 피처 테이블(카운트 또는
상대 존재비) + 샘플 메타데이터로부터. 다양성 / PCoA / PERMANOVA는 **scikit-bio**를 사용하며,
그림과 전체 이름 통계는 [scientific-data-viz](scientific-data-viz-ko)를 재사용합니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon_workflow.png" width="92%" alt="amplicon-analysis pipeline: input → preprocess → alpha / beta / differential abundance → output"/>
</p>

## 🤖 Claude에서 사용하기

Python을 직접 실행할 필요가 없습니다 — **데이터를 Claude에게 설명하면** 전체
파이프라인을 실행합니다(테이블 로드, 다양성 + 차등 존재비 계산, 그림과
`report.md` 저장). 예를 들어 이렇게 말하면 됩니다:

> *"이 피처 테이블 + 메타데이터를 `group` 기준으로 그룹화해서 알파 및 베타 다양성과 차등 존재비를 분석해줘."*
>
> *"counts.csv + metadata.csv로 amplicon-analysis 실행 — 균등 깊이로 rarefy, Bray-Curtis PCoA + PERMANOVA, clr_test"*

Claude는 옵션(메트릭, rarefaction, DA 방법)을 확인하고, 실행한 뒤,
생성된 `tables/`, `images/`, `report.md`로 안내합니다.

## 파이프라인

1. **전처리** — 카운트 vs 상대 존재비 자동 감지; `sample_id`로 조인(불일치는 보고하고,
   조용히 버리지 않음); 저(低)유병 피처 필터링; 선택적 시드 rarefaction; CLR.
2. **알파 다양성** — observed / Shannon / Simpson / Pielou / Chao1, 전체 이름
   그룹 검정 포함(Shapiro–Wilk 정규성 검정으로 모수 vs 비모수 선택).
3. **베타 다양성** — Bray–Curtis / Jaccard → PCoA(% 분산 축 레이블) → **PERMANOVA**.
4. **차등 존재비** — Benjamini–Hochberg(FDR) 보정 적용:
   - `clr_test`(기본값) — CLR + Mann–Whitney / Kruskal(조성 인식(compositional-aware))
   - `kruskal_lfc` — Kruskal–Wallis + log2 배수 변화
   - `pydeseq2`(선택) — DESeq2 방식 음이항(negative-binomial), **카운트만**
5. **출력** — `tables/*.csv`, `images/*.png,*.pdf`(알파 박스, 베타 PCoA, DA 볼케이노 + 막대),
   `script/run_amplicon_analysis.py`, 그리고 쉬운 말로 된 `report.md`.

## 예시 출력

**합성 16S 데이터**(10 샘플, Healthy vs Disease)에 대한 **전체 FASTQ → DADA2 → 분류 → 다양성 → 차등** 파이프라인의
예시 4패널 결과 — **A** 분류학적 조성(속), **B** 알파
다양성(Shannon), **C** 베타 다양성(Bray–Curtis PCoA + PERMANOVA), **D** 속별 차등 존재비.
모든 값은 실제로 계산되며(DADA2 denoise + assignTaxonomy, scikit-bio PCoA/PERMANOVA, CLR + BH-FDR),
[scientific-data-viz](scientific-data-viz-ko)에 의해 정확히 코드로 렌더링됩니다 — 입력은 **실제 실험이 아닌 시뮬레이션 데모 데이터**입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon-example.png" width="96%" alt="amplicon-analysis result: alpha diversity, beta PCoA with PERMANOVA, differential-abundance volcano"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/amplicon-analysis")
import analyze
analyze.run(
    feature_table="feature_table.csv",   # samples × taxa (counts or relative); index=sample_id
    metadata="metadata.csv",             # sample_id + group column
    group_col="group",
    out_dir="results",
    da_method="clr_test",                # or "kruskal_lfc", "pydeseq2"
    metric="braycurtis",                 # or "jaccard"
    do_rarefy=False,                     # True (counts only) to rarefy; reported
)
```

## 환경

**scikit-bio는 Python ≤ 3.12를 요구합니다.** [Installation](Installation-ko)을 참고하세요.

## 정직성

방법과 임계값은 항상 명시되고, 다중 검정은 보정되며, rarefaction은
선택 사항이고 보고됩니다(조성 기반 대안도 함께 제시); Faith PD / UniFrac은
제공된 트리가 있을 때만; 유의성은 절대 지어내지 않습니다.

---

[← 홈](Home-ko)
