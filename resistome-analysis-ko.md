# 💊 resistome-analysis

[English](resistome-analysis) · 🌐 **한국어** · [日本語](resistome-analysis-ja) · [中文](resistome-analysis-zh) · [Español](resistome-analysis-es)

**레지스톰(resistome)** — 미생물 **군집** 전체의 항생제 내성 유전자(ARG) 집합 — 을
샷건 메타지놈의 **리드(reads)** 로부터 곧바로 프로파일링합니다: ARG 검출 → 정규화 → 약물 계열로 집계 →
**ARG × 샘플 존재비** → 다양성 + 차등 분석. [amr-profiling](amr-profiling-ko)
(단일 분리균주 유전체)과 구별됩니다. 여기서는 입력이 **군집**이며 리드로부터 정량됩니다. 다른
SciCo 스킬과 동일한 설계 방식을 따릅니다. 다운스트림은 **[amplicon-analysis](amplicon-analysis-ko) 코어를 재사용**하고, 그림은
[scientific-data-viz](scientific-data-viz-ko)를 재사용하며, [shotgun-analysis](shotgun-analysis-ko) QC를 재사용합니다.

## 🤖 Claude에서 사용하기

> *"이 리드로 resistome-analysis 해줘 — DeepARG → 정규화 → 그룹별 차등 ARG."*
>
> *"이 ARG 존재비 테이블 분석해줘: 약물 계열 조성 + 다양성 + 차등 분석"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-workflow.png" width="92%" alt="resistome-analysis pipeline: QC'd reads → ARG detection + hAMRonization → normalization → drug-class summary, diversity and differential abundance → output"/>
</p>

```
QC'd reads (host-removed) ─(ARG detection: RGI bwt/CARD · DeepARG · AMR++/MEGARes)→ ARG hits
   ─(hAMRonization: harmonize outputs)→ ─(normalize: RPKM + per-single-copy-gene / per-16S)→ ARG × samples
ARG table ┬─(aggregate to drug classes / mechanisms via ARO)→ drug-class × samples summary
          └─ CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
             → differential abundance (which ARGs differ by group)
→ tables/ (arg_abundance.csv, drug_class.csv) images/ logs/ report.md
```

어느 단계로든 진입할 수 있습니다: **리드 → 전체 실행; hAMRonization 리포트 → 정규화 + 다운스트림; ARG 테이블 → 다양성 + 차등 분석.**

## 데이터베이스 (사용자 제공)

**CARD** (RGI, ~200 MB; 학술/비상업용) 또는 **DeepARG** (모델 내장 — 외부 DB 불필요, 가장 간단)
또는 **MEGARes** (AMR++, ~30 MB, 재배포 가능). DB가 없으면 해당 엔진은 안내 메시지와 함께 건너뜁니다.

## 예시 출력

합성 ARG 테이블(30개 샘플, Control vs 항생제-Treated)에 스킬을 적용한 실제 다운스트림 결과 —
**A** 약물 계열별 레지스톰(β-lactam + tetracycline이 처리 하에서 증가), **B** 그룹별 총 ARG 부하,
**C** 베타 다양성(Bray–Curtis PCoA + PERMANOVA, 95% 신뢰타원), **D** 차등 ARG(CLR
효과, 계열별 라벨). [scientific-data-viz](scientific-data-viz-ko)로 코드 렌더링했으며, 입력은
시뮬레이션한 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-example.png" width="96%" alt="resistome-analysis result: drug-class composition, total ARG load, Bray-Curtis PCoA, differential ARGs"/>
</p>

## Run it directly (Python)

스킬이 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/resistome-analysis")
import pipeline
pipeline.run(
    input_path="arg_abundance.csv",  # reads dir / hAMRonization reports / ARG abundance table (auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    group_col="group",
    out_dir="results",
    engine="deeparg",                # "deeparg" (models bundled) | "rgi" (needs CARD)
    da_method="clr_test",            # differential abundance test
    metric="braycurtis",             # beta-diversity distance
)
```

## 참고사항

- **유전형 ≠ 임상 표현형** — 검출된 ARG는 위험 가능성을 예측할 뿐, 치료 결과를 예측하지 않습니다.
- **데이터베이스가 결과를 좌우함** — DB/파이프라인마다 결과가 **16–45배** 차이 납니다; DB + 버전 + 도구 + 컷오프를 명시하세요.
- 원시 카운트는 서로 비교할 수 없습니다 — **정규화**하세요(RPKM + per-single-copy-gene / per-16S). **ARG 풍부도(richness)는
  시퀀싱 깊이에 교란됩니다** → 알파는 RPKM이 아니라 **rarefy한 카운트**에서 계산하세요. CLR 차등 분석은 스케일 불변이므로,
  per-marker 정규화는 Bray–Curtis + 약물 계열 요약에는 영향을 주지만 CLR 검정에는 영향을 주지 않습니다. env `scico-resistome`
  (DeepARG 모델 내장; RGI용 CARD ~200 MB). [Installation](Installation-ko) 참고.

---

[← Home](Home-ko)
