# 🦠 shotgun-analysis

[English](shotgun-analysis) · 🌐 **한국어** · [日本語](shotgun-analysis-ja) · [中文](shotgun-analysis-zh) · [Español](shotgun-analysis-es)

표준 **샷건 메타지노믹스** 워크플로우를 처음부터 끝까지 — 원시 FASTQ 또는 존재비
테이블로부터 — **[amplicon-analysis](amplicon-analysis-ko)와 동일한 설계**로: 어느 단계에서든 시작,
conda로 관리되는 도구, 사용자가 제공하는 데이터베이스. 하류 군집 분석(다양성 +
차등 존재비)은 **amplicon-analysis 코어를 재사용**하며, 그림은
[scientific-data-viz](scientific-data-viz-ko)를 재사용합니다.

## 🤖 Claude에서 사용하기

Python을 직접 실행할 필요가 없습니다 — **데이터를 Claude에게 설명하면** 파이프라인을 실행합니다
(conda 환경 설정, 도구 실행, 다양성 + 차등 존재비 계산, 그림과 `report.md` 저장). 예를 들어:

> *"이 FASTQ 디렉터리에 대해 MetaPhlAn으로 shotgun-analysis를 실행하고 `condition`으로 그룹화해줘."*
>
> *"metagenome 어셈블리 트랙: MEGAHIT → MAGs (MetaBAT2 / CONCOCT / SemiBin2 + DAS_Tool) → CheckM2 + GTDB-Tk"*

Claude는 입력이 어느 단계에 있는지 감지하고, 필요한 데이터베이스 경로를 물어보며, 데이터에
맞는 도구 옵션을 선택하고, 각 단계를 실행하며(로그 저장), 출력물로 안내합니다.

## 파이프라인

```
raw FASTQ ─(fastp QC + host removal[optional, Bowtie2])→ clean reads
clean reads ┬─ READ track (default): MetaPhlAn | Kraken2+Bracken → species × samples abundance
            │                        (+ optional HUMAnN → pathway / gene-family abundance)
            └─ ASSEMBLY track: MEGAHIT|metaSPAdes → map → bin (MetaBAT2 + CONCOCT + SemiBin2
                               → DAS_Tool consensus) → CheckM2 QC → GTDB-Tk taxonomy → CoverM
                               → MAG × samples abundance
abundance table (taxa OR MAGs) → CORE (reused): preprocess → alpha → beta (PCoA, PERMANOVA)
                               → differential abundance → tables/ images/ script/ logs/ report.md
```

트랙은 `track="read"`(기본값) 또는 `track="assembly"`로 선택하고, 프로파일러는
`profiler="metaphlan"` / `"kraken2"`로 선택합니다. 진입점: FASTQ → 전체 파이프라인; 존재비 테이블 →
다양성 + 차등; 거리 행렬 → PCoA + PERMANOVA; 알파 테이블 → 그룹 검정.

## 예시 출력

합성 종 존재비 테이블(20 샘플, Healthy vs Disease)에 대한 **검증된 하류 분석**의
예시 4패널 결과 — **A** 분류학적 조성(종), **B** 알파 다양성
(Shannon), **C** 베타 다양성(Bray–Curtis PCoA + PERMANOVA, 95% 그룹 타원), **D** 종별 차등
존재비. [scientific-data-viz](scientific-data-viz-ko)를 통해 정확히 코드로 렌더링됩니다; 입력은 시뮬레이션 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/shotgun-example.png" width="96%" alt="shotgun-analysis result: species composition, alpha, beta PCoA with PERMANOVA and ellipses, differential abundance by species"/>
</p>

## ⚠️ 실행 전 주의 사항

- **데이터베이스는 크고 사용자가 제공합니다.** 직접 다운로드해서 경로를 넘겨주세요 —
  스킬은 절대 이를 번들하거나 조용히 다운로드하지 않습니다:
  - Kraken2 표준 DB **~50–100 GB**, **GTDB-Tk ~100 GB**(어셈블리), HUMAnN DB(큼),
    MetaPhlAn(~수 GB), 숙주 Bowtie2 인덱스. DB가 없으면 → 해당 선택 단계는 위조가 아니라 **건너뜁니다**.
- **어셈블리 트랙은 연산 부담이 큽니다** — 어셈블리(특히 공동 어셈블리(co-assembly))는
  **수십~100 GB 이상의 RAM**이 필요할 수 있으니, 노트북이 아니라 워크스테이션/클러스터에서 실행하세요.
- **conda 환경이 큽니다** — 최초 `scico-shotgun` 생성 시 많은 도구를 받습니다(fastp, bowtie2,
  metaphlan, kraken2, humann, megahit, metabat2, concoct, semibin, das_tool, checkm2, gtdb-tk, coverm).

## 직접 실행하기 (Python)

```python
import sys; sys.path.insert(0, "skills/shotgun-analysis")
import pipeline
pipeline.run(
    input_path="abundance.tsv",   # FASTQ dir / abundance table / distance matrix / alpha table
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    profiler="metaphlan",         # read track: "metaphlan" or "kraken2"
    track="read",                 # or "assembly"
)
```

## 환경

하나의 conda 환경, **`scico-shotgun`** — 최초 사용 시 생성됩니다(먼저 확인함). [Installation](Installation-ko)을 참고하세요.

## 정직성

모든 도구, 버전, 데이터베이스, 임계값이 명시되고, 다중 검정은 보정되며, 숙주
제거와 기능적 / 어셈블리 단계는 선택 사항이고 보고됩니다; DB가 없으면 명확한 안내와 함께 해당
단계를 건너뜁니다; 유의성은 절대 지어내지 않습니다.

---

[← 홈](Home-ko)
