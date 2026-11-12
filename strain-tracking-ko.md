# 🧭 strain-tracking

[English](strain-tracking) · 🌐 **한국어** · [日本語](strain-tracking-ja) · [中文](strain-tracking-zh) · [Español](strain-tracking-es)

**여러 샘플로 이루어진** 샷건 메타지놈 코호트에서 **동일한 세균 균주를 샘플 간에** 추적합니다 —
개체 간(**공유 / 전파**) 또는 한 개체 내에서 시간 경과에 따라(**지속 / 교체**). [strain-typing](strain-typing-ko)
(단일 분리균주 게놈, MLST/cgMLST)과는 다릅니다: 여기서는 입력이 **메타지놈 코호트**이며 질문은
*"두 곳에 있는 것이 같은 균주인가?"* 입니다. 다른 SciCo 스킬과 동일한 설계이며, [shotgun-analysis](shotgun-analysis-ko) QC를
재사용하고, 그림은 [scientific-data-viz](scientific-data-viz-ko)를 재사용합니다.

## 🤖 Claude에서 사용하기

> *"이 메타지놈들에 strain-tracking 해줘 — StrainPhlAn → 누가 균주를 공유하는지, 대상자별로."*
>
> *"이 종별 균주 거리 행렬들을 분석해줘: 공유 네트워크 + 시점 간 지속성"*

## 파이프라인

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-tracking-workflow.png" width="92%" alt="strain-tracking pipeline: QC'd reads → strain profiling → same-strain calls → strain-sharing network and persistence → output"/>
</p>

```
QC'd reads (many samples) ─(profile: StrainPhlAn 4 [marker, default] · inStrain [popANI, ref/MAG])→
   per-species SNV/marker consensus ─(cross-sample compare)→ per-species strain DISTANCE / identity matrix
matrix ─(threshold "same strain": inStrain popANI ≥ 99.999% · StrainPhlAn nucleotide distance)→ shared pairs
   ┬─ across individuals → strain-SHARING network (networkx: who shares which species)
   └─ within individual over time → PERSISTENCE (retained / replaced / undetermined)
→ tables/ (shared_strains.csv, sharing_edges.csv, persistence.csv) images/ logs/ report.md
```

어느 단계로든 진입할 수 있습니다: **리드 → 전체 실행; 종별 균주 거리 행렬 → 동일 균주 판정 + 네트워크 + 지속성.**

## 데이터베이스 (사용자 제공)

**StrainPhlAn / MetaPhlAn 4** 마커 DB(~15 GB; 한 번만 다운로드 — 레퍼런스가 필요 없는 기본값) **또는**
**inStrain**(사용자 게놈/MAG 세트 + Bowtie2 인덱스; popANI, 최고 해상도). **MIDAS2**는
*계획됨 — 아직 연결되지 않음*. DB가 없으면 → 해당 엔진은 안내와 함께 건너뜁니다.

## 예시 출력

합성 코호트(3가구 × 2시점에 걸친 6명 대상자)에 스킬의 실제 코어를 적용 — **A**
균주 공유 네트워크(같은 가구 구성원이 균주를 공유; 엣지 = 공유된 종 수), **B** 종단적
지속성(retained / replaced / undetermined), **C** 한 종에 대한 동일 균주 행렬(블록 =
동일 균주), **D** 가구별 균주 거리 PCoA. [scientific-data-viz](scientific-data-viz-ko)로
코드 렌더링했으며, 입력은 시뮬레이션한 데모 데이터입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-tracking-example.png" width="96%" alt="strain-tracking result: sharing network, persistence, same-strain matrix, strain-distance PCoA"/>
</p>

## Run it directly (Python)

스킬이 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/strain-tracking")
import pipeline
pipeline.run(
    input_path="strain_distance.csv",  # reads dir / per-species strain distance matrix (auto-detected)
    metadata="metadata.csv",           # sample_id + subject / timepoint / group columns
    out_dir="results",
    engine="strainphlan",              # "strainphlan" (marker, default) | "instrain" (popANI)
    metric="distance",                 # "distance" (same if <= threshold) | "identity" (same if >= threshold)
    subject_col="subject",             # cross-subject sharing + within-subject persistence
    time_col="timepoint",              # enables longitudinal persistence
)
```

## 참고사항

- **공유 ≠ 전파** — 두 숙주에서 같은 균주가 나오는 것은 공유된 환경을 반영할 수도 있으므로, 역학적 맥락이 필요합니다.
- **종별 개별 분석** — 모든 판정은 한 종 내에서 이루어지며, 게놈 전체 차원의 답은 없습니다.
- **커버리지가 판정을 좌우함** — breadth/coverage 미만이면 → "다름"이 아니라 **undetermined**입니다(StrainPhlAn
  breadth ~80%; inStrain ≥50% breadth). 도구 + 임계값(**popANI ≥ 99.999%** / nucleotide
  distance) + DB를 명시하세요. env `scico-straintrack`(StrainPhlAn 마커 DB ~15 GB). [Installation](Installation-ko) 참고.

---

[← Home](Home-ko)
