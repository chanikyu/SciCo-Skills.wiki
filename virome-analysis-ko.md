# 👾 virome-analysis

[English](virome-analysis) · 🌐 **한국어** · [日本語](virome-analysis-ja) · [中文](virome-analysis-zh) · [Español](virome-analysis-es)

메타지놈에서 **바이롬(virome)** — 세균 프로파일러(MetaPhlAn / Kraken)가 놓치는 바이러스와
박테리오파지 — 를 복원하고 분석합니다: 바이러스 contig 동정 → QC → **vOTU**로 dereplication →
리드 매핑 기반 존재비 → 다양성 + 차등 분석. 다른 SciCo 스킬과 동일한 설계를 따릅니다.
다운스트림은 **[amplicon-analysis](amplicon-analysis-ko) 코어를 재사용**하고, 그림은
[scientific-data-viz](scientific-data-viz-ko)를 재사용하며, [shotgun-analysis](shotgun-analysis-ko)(어셈블리) 위에서 동작합니다.

## 🤖 Claude에서 사용하기

> *"이 contig에 virome-analysis 실행해줘 — geNomad → CheckV → vOTU → 이 리드 매핑 → 그룹별 차등 분석."*
>
> *"이 vOTU 존재비 테이블 분석해줘: Jaccard 다양성 + 차등 vOTU"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-workflow.png" width="92%" alt="virome-analysis pipeline: contigs → viral identification + QC (geNomad, CheckV, dereplication) → vOTU abundance → community analysis → output"/>
</p>

```
contigs (≥1.5 kb) ─(geNomad: viral identification)→ ─(CheckV: QC + provirus excision, keep Medium+)→
   ─(dereplicate: 95% ANI / 85% AF, MIUViG)→ vOTUs ─(map reads: CoverM, breadth ≥75%)→ vOTU × samples abundance
abundance → CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
          → differential abundance → tables/ images/ script/ logs/ report.md
```

선택적 / 외부 도구(자동 실행 안 됨): taxonomy · iPHoP host · BACPHLIP lifestyle · vConTACT3 · VirSorter2.
어느 단계에서든 시작 가능: **contig → 전체 파이프라인; vOTU 존재비 테이블 → 다양성 + 차등 분석.**

## 예시 출력

합성 vOTU 테이블(30개 샘플, Healthy vs Disease)에 스킬을 실제로 적용한 다운스트림 결과 — **A** CheckV
품질 등급 + dereplication(210 genome → 120 vOTU), **B** 그룹별 vOTU richness, **C** 베타 다양성
(**Jaccard** PCoA + PERMANOVA, 95% 신뢰타원), **D** 차등 vOTU. [scientific-data-viz](scientific-data-viz-ko)로
코드 렌더링했으며, 입력은 시뮬레이션한 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-example.png" width="96%" alt="virome-analysis result: CheckV quality tiers, vOTU richness, Jaccard PCoA, differential vOTUs"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/virome-analysis")
import pipeline
pipeline.run(
    input_path="contigs.fasta",   # contigs FASTA / vOTU abundance table (stage auto-detected)
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    reads_dir="reads/",           # required at the contigs stage (maps reads for vOTU abundance)
    min_score=0.7,                # geNomad viral-score cutoff
    da_method="clr_test",         # differential abundance test
    metric="braycurtis",          # beta-diversity distance
)
```

## 참고

- **vOTU는 커버리지 breadth ≥ 75% 이상일 때만 존재하는 것으로 간주합니다**(리드 하나 걸린다고 인정하지 않음).
- **숙주 예측(iPHoP)은 신뢰도가 낮고** 바이러스 taxonomy는 거칠기 때문에 — 이를 명시하며 자동 실행하지 않습니다.
- 바이러스 RPKM은 **조성적(compositional)**이며(CLR로 처리; virome 테이블은 희소하므로 `min_prevalence`를 더 높게),
  richness는 **시퀀싱 depth에 교란(depth-confounded)**됩니다; Bray–Curtis와 함께 **Jaccard**도 보고합니다. DB는 큽니다(geNomad ~1.4 GB,
  CheckV ~10 GB, iPHoP ~40 GB 선택). 환경은 `scico-virome`. [Installation](Installation-ko) 참고.

---

[← Home](Home-ko)
