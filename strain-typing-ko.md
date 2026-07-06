# 🏷️ strain-typing

[English](strain-typing) · 🌐 **한국어** · [日本語](strain-typing-ja) · [中文](strain-typing-zh) · [Español](strain-typing-es)

하나 이상의 **어셈블된 세균 게놈**을 타이핑 — **MLST** 시퀀스 타입, 그리고 선택적으로
**혈청형 분석(serotyping)**과 **cgMLST**. 입력은 contig FASTA 또는 그 폴더(배치)입니다. 다른
SciCo 스킬과 동일한 설계: conda로 관리되는 도구, 구조화된 출력 + 로그, 정직한 판정.

> 입력은 **어셈블리**입니다 — 리드만 있나요? 먼저
> [genome-analysis](genome-analysis-ko)로 어셈블한 다음 타이핑하세요.

## 🤖 Claude에서 사용하기

> *"이 어셈블리들을 MLST 타이핑해줘."*
>
> *"이 게놈 폴더에 strain-typing — MLST + SISTR 혈청형 분석"*

## 실행 내용 (레벨은 사용자가 선택)

| 레벨 | 도구 | 참고 |
|---|---|---|
| **MLST**(기본값) | `mlst` | ST + 대립유전자 프로파일; 스킴 내장, DB 다운로드 불필요 |
| **혈청형 분석**(선택) | SISTR / ECTyper | 생물종 특이적(Salmonella / E. coli / …) |
| **cgMLST**(선택) | chewBBACA | 사용자가 제공하는 스킴 필요; 정밀한 역학 타이핑 |

## 예시 출력

12개 분리주(시뮬레이션 데모 데이터)의 타이핑 예시 — **A** MLST 7개 좌위 대립유전자
프로파일 → 시퀀스 타입(ST) 판정(동일한 프로파일은 같은 ST로 묶이고, 단일 좌위 변이를
표시), **B** cgMLST 대립유전자 거리 기반 클러스터링으로 집단발생 클레이드(outbreak clade)를
구분. [scientific-data-viz](scientific-data-viz-ko)에 의해 코드로 렌더링됨.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-typing-example.png" width="96%" alt="strain-typing result: MLST allele profiles with ST calls, cgMLST clustering dendrogram"/>
</p>

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/strain-typing")
import pipeline
pipeline.run(
    input_path="assembly.fasta",  # genome/contigs FASTA, or a directory of them
    out_dir="results",
    serotyper=None,               # e.g. "ectyper"/"seqsero2"/"sistr" to add serotyping
    cgmlst_scheme=None,           # cgMLST scheme name to add core-genome MLST
    threads=4,
)
```

## ⚠️ 참고

- 혈청형 분석은 **생물종 특이적**입니다 — 일치하는 도구만 실행되며, 스킬이 어느 것인지 알려줍니다.
- 부분 / 신규 / 누락 대립유전자는 보고되며, ST를 억지로 부여하지 않습니다.
- cgMLST는 정의된 스킴 경로가 필요합니다.

## 환경

하나의 conda 환경, **`scico-typing`**(`mlst`, `sistr_cmd`, `ectyper`, `chewbbaca`) — 최초
사용 시 생성됩니다(먼저 확인함). [Installation](Installation-ko)을 참고하세요.

---

[← 홈](Home-ko)
