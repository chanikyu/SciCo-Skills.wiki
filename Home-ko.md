<div align="center">

[English](Home) · 🌐 **한국어** · [日本語](Home-ja) · [中文](Home-zh) · [Español](Home-es)

<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/logo.png" width="150" alt="SciCo-Skills logo"/>

# SciCo-Skills

### 과학 연구와 논문 출판을 위한 **Claude Code 스킬** 모음.

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-Skills-8A2BE2?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code Skills">
  <img src="https://img.shields.io/badge/version-1.6.0-1f77b4?style=for-the-badge" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-2ca02c?style=for-the-badge" alt="MIT">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="python">
  <a href="https://github.com/chanikyu/SciCo-Skills"><img src="https://img.shields.io/badge/repo-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
</p>

데이터를 자연어로 설명하면 Claude가 알맞은 스킬을 실행합니다 —
**코드로 렌더링되고, 정확하며, 정직한** 과학 결과물(다양성, 통계, 그림)을 만들어냅니다.

</div>

---

## 📦 스킬

<details>
<summary><b>마이크로바이옴 — 군집</b></summary>

**메타지놈 (DNA)**

| 스킬 | 하는 일 |
|---|---|
| 🧬 [amplicon-analysis](amplicon-analysis-ko) | 16S/ITS 마이크로바이옴 파이프라인 — FASTQ(DADA2) 또는 피처 테이블 → 전처리 → **알파** 및 **베타** 다양성(거리, PCoA, PERMANOVA) → **차등 존재비(differential abundance)** — 저널용 그림 포함. 어느 단계에서든 시작 가능하며, scikit-bio 기반이고 `scientific-data-viz`를 재사용합니다. |
| 🦠 [shotgun-analysis](shotgun-analysis-ko) | 샷건 메타지노믹스 — QC + 숙주 제거 → **리드 기반** 프로파일링(MetaPhlAn / Kraken2+Bracken, HUMAnN) **또는** **어셈블리 기반** MAG(MEGAHIT → MetaBAT2 + CONCOCT + SemiBin2 → DAS_Tool, CheckM2, GTDB-Tk) → 다양성 및 **차등 존재비**. amplicon-analysis 코어를 재사용합니다. |
| 👾 [virome-analysis](virome-analysis-ko) | 메타지놈에서 바이롬 / 파지 분석 — geNomad 바이러스 동정 → CheckV QC → vOTU(95% ANI / 85% AF) → CoverM 존재비(breadth ≥75%) → 다양성 및 차등. amplicon 코어를 재사용하고, shotgun 어셈블리 위에서 동작합니다. |
| 💊 [resistome-analysis](resistome-analysis-ko) | 메타지놈의 리드로부터 얻는 레지스톰 / 군집 수준 AMR — ARG 검출(RGI/CARD, DeepARG, AMR++) → hAMRonization → 정규화(RPKM + 세포당) → 약물 계열별 집계 → ARG × 샘플 → 다양성 및 차등 분석. amplicon 코어를 재사용합니다(단일 분리균주 대상 amr-profiling과 대비). |
| 🧭 [strain-tracking](strain-tracking-ko) | 메타지놈 코호트 전반의 균주 추적 — 동일 균주 공유 / 전파 / 지속: 프로파일링(StrainPhlAn 4, inStrain popANI) → 종별 균주 거리 행렬 → 공유 네트워크 + 종단적 지속성. 코호트를 대상으로 합니다(단일 분리균주 대상 strain-typing과 대비). |

**메타전사체 (RNA)**

| 스킬 | 하는 일 |
|---|---|
| 🧪 [metatranscriptome-analysis](metatranscriptome-analysis-ko) | 군집 **RNA-seq** — QC + 숙주 제거 → **rRNA 제거(SortMeRNA)** → 활성 군집에 대한 기능적(HUMAnN) 및 분류학적(MetaPhlAn) 프로파일링 → 다양성 및 **차등 존재비**. shotgun + amplicon 코어를 재사용합니다. |

**메타볼롬 (대사물질)**

| 스킬 | 하는 일 |
|---|---|
| ⚗️ [microbiome-metabolome-analysis](microbiome-metabolome-analysis-ko) | 주석된 피처 테이블에서 시작하는 메타볼로믹스 — 필터링/대치 → PQN → log+Pareto → 단변량(BH-FDR, 볼케이노) → PCA / PLS-DA + VIP + 순열검정 → 히트맵; 선택적 ORA. |

**멀티오믹스 통합**

| 스킬 | 하는 일 |
|---|---|
| 🔗 [microbiome-multiomics-analysis](microbiome-multiomics-analysis-ko) | 짝지어진 메타지놈 + 메타전사체 + 메타볼롬 통합 — 오믹스별 CLR/log → PERMANOVA → 오믹스 간 Spearman 네트워크(BH-FDR) → Procrustes/Mantel 일치도; 선택적 MOFA+. |

</details>

<details>
<summary><b>분리주 — 단일 균주</b></summary>

**게놈 (DNA)**

| 스킬 | 하는 일 |
|---|---|
| 🔬 [genome-analysis](genome-analysis-ko) | 세균 **분리주 게놈** 백본 — FASTQ 또는 contig → QC → 어셈블리(SPAdes/Unicycler/Shovill/SKESA/Flye/Canu/Raven) → **어셈블리 QC**(QUAST, CheckM2) → 어노테이션(Bakta/Prokka) → **종 동정**(GTDB-Tk/ANI). 어느 단계에서든 시작 가능. |
| 🏷️ [strain-typing](strain-typing-ko) | 어셈블된 게놈의 균주 타이핑 — **MLST** 시퀀스 타입(mlst), 선택적 **혈청형 분석(serotyping)**(SISTR/ECTyper)과 **cgMLST**(chewBBACA). |
| 🛡️ [amr-profiling](amr-profiling-ko) | 어셈블된 게놈에서 **AMR 유전자**, **병독성 인자(virulence factor)**, **플라스미드 레플리콘(plasmid replicon)** 검출 — AMRFinderPlus + abricate(CARD/ResFinder, VFDB, PlasmidFinder). |

**전사체 (RNA)**

| 스킬 | 하는 일 |
|---|---|
| 📈 [transcriptome-analysis](transcriptome-analysis-ko) | 벌크 **RNA-seq** — FASTQ 또는 카운트 행렬 → QC → 정량(`--aligner`로 Salmon/kallisto/STAR) → **차등 발현(differential expression, pydeseq2)** → 농축 분석(enrichment), PCA / 볼케이노 / 히트맵 포함. 어느 단계에서든 시작 가능. |

**메타볼롬 (대사물질)**

| 스킬 | 하는 일 |
|---|---|
| ⚛️ [metabolomics-analysis](metabolomics-analysis-ko) | 메타볼로믹스 업스트림 — 원시 LC-MS/GC-MS → 피처 검출(asari/XCMS · eRah/MS-DIAL) → 정렬 → QC(RSD, QC-RLSC 드리프트) → 주석(matchms, MSI 레벨) → 주석된 피처 테이블. microbiome-metabolome-analysis로 이어짐. |

</details>

<details>
<summary><b>시각화</b></summary>

| 스킬 | 하는 일 |
|---|---|
| 📊 [scientific-data-viz](scientific-data-viz-ko) | 실제 데이터로부터 출판 품질의 저널 그림 생성 — 코드로 렌더링되어 모든 수치가 정확합니다. 20가지 팔레트, 범례 바깥 배치, 선택적 통계(t / ANOVA / Mann–Whitney / Kruskal / 상관 / 로그순위(log-rank) / **PERMANOVA**), 구조화된 `images/` + `script/` 출력. |
| 🧫 [scientific-workflow-viz](scientific-workflow-viz-ko) | BioRender 스타일의 고품질 **개념도**(워크플로우 / 메커니즘 / 비교)를 [VectorCraft](https://getartcraft.com/apps/vectorcraft) 데스크톱 앱(**설치 필수**)으로 **직접 그려** **PDF · SVG · PNG** 세 파일로 제공 — 글자 라벨이 정확함. |

</details>

<details>
<summary><b>도구 제작</b></summary>

| 스킬 | 하는 일 |
|---|---|
| 🛠️ [bioinfo-tool-builder](bioinfo-tool-builder-ko) | 연구 목표로부터 **새로운 생물정보학 도구를 자율적으로 구축** — 심층 논문/도구 조사 → 알고리즘 설계 → 타당성 검토 → **실제 경쟁 도구와의 정직한 벤치마크**(정답에 더 가까운지), conda로 격리, 두 관점 리뷰, 낮은 진입 장벽의 CLI. 4개 게이트에서만 보고합니다. |

</details>

## 🚀 빠른 시작

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

전체 설정은 [Installation](Installation-ko) 페이지를 참고하세요.

## 🔬 설계 철학

- **근사가 아닌 정확** — 데이터 그림은 코드로 렌더링되며, 값을 지어내지 않습니다.
- **정직한 통계** — 사용한 검정을 전체 이름으로 명시하고, 보정을 적용하며, 아무것도 꾸며내지 않습니다.
- **재현 가능** — 모든 실행은 스크립트와 편집 가능한 벡터 출력물을 남깁니다.
- **조합 가능** — 스킬들이 서로를 재사용합니다(amplicon-analysis는 scientific-data-viz를 통해 렌더링).

---

저장소: [github.com/chanikyu/SciCo-Skills](https://github.com/chanikyu/SciCo-Skills) ·
README는 English / 한국어 / 日本語 / 中文 / Español로 제공 · MIT 라이선스.
