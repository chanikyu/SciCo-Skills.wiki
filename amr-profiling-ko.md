# 🛡️ amr-profiling

[English](amr-profiling) · 🌐 **한국어** · [日本語](amr-profiling-ja) · [中文](amr-profiling-zh) · [Español](amr-profiling-es)

하나 이상의 **어셈블된 세균 게놈**에서 **AMR 유전자, 병독성 인자(virulence factor),
플라스미드 레플리콘(plasmid replicon)**을 검출 — **AMRFinderPlus**와 **abricate**를 통해. 입력은 contig FASTA 또는
그 폴더(배치)입니다. 다른 SciCo 스킬과 동일한 설계: conda로 관리되는 도구, 구조화된
출력 + 로그, 정직한 판정.

> 입력은 **어셈블리**입니다 — 리드만 있나요? 먼저
> [genome-analysis](genome-analysis-ko)로 어셈블한 다음 검출하세요.

## 🤖 Claude에서 사용하기

> *"이 어셈블리들에서 AMR, 병독성, 플라스미드를 검출해줘."*
>
> *"이 게놈에 amr-profiling — AMRFinderPlus with --organism Escherichia"*

## 실행 내용

| 대상 | 도구 | 데이터베이스 |
|---|---|---|
| **AMR**(주) | AMRFinderPlus | NCBI AMR (`amrfinder -u` / `--amrfinder-db`) |
| **AMR**(보조) | abricate | CARD / ResFinder(내장) |
| **병독성** | abricate | VFDB(내장) |
| **플라스미드 레플리콘** | abricate | PlasmidFinder(내장) |

배치 실행 시 데이터베이스별로 게놈 전반의 abricate **존재/부재 요약**을 얻습니다.

## 예시 출력

12개 분리주(시뮬레이션 데모 데이터)의 예시 화면 — **A** 저항체(resistome): AMR 유전자의
존재/부재를 항생제 계열(antibiotic class)별로 묶고 색으로 표시; **B** 병독성 인자와 플라스미드
레플리콘. 음영 = 해당 히트의 동일성(%). [scientific-data-viz](scientific-data-viz-ko)에 의해
코드로 렌더링됨.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amr-profiling-example.png" width="96%" alt="amr-profiling result: resistome heatmap by drug class, virulence and plasmid presence"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/amr-profiling")
import pipeline
pipeline.run(
    input_path="assembly.fasta",  # genome/contigs FASTA, or a directory of them
    out_dir="results",
    organism=None,                # e.g. "Escherichia"/"Salmonella" for organism-specific AMR calls
    amrfinder_db=None,            # prebuilt AMRFinderPlus DB path (else tool default)
    threads=4,
)
```

## ⚠️ 참고

- 유전자 히트는 **임상 표현형이 아니라 유전형을 예측**합니다 — 리포트에 그렇게 명시됩니다.
- 데이터베이스 + 버전, 그리고 동일성/커버리지 임계값은 항상 보고됩니다.
- AMRFinderPlus는 자체 DB가 필요합니다(`amrfinder -u`, 또는 `--amrfinder-db`); 없으면 → 안내와 함께 건너뜁니다.

## 환경

하나의 conda 환경, **`scico-amr`**(`ncbi-amrfinderplus`, `abricate`) — 최초 사용 시 생성됩니다
(먼저 확인함). [Installation](Installation-ko)을 참고하세요.

---

[← 홈](Home-ko)
