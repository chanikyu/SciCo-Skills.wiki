# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · 🌐 **한국어** · [日本語](scientific-workflow-viz-ja) · [中文](scientific-workflow-viz-zh) · [Español](scientific-workflow-viz-es)

고품질 **BioRender 스타일** 과학 일러스트 — 워크플로우, 파이프라인, 메커니즘, 비교, 타임라인,
또는 다중 패널 인포그래픽 — 를 **VectorCraft 데스크톱 앱으로 직접 그립니다**.
결과물은 **PDF · SVG · PNG 세 파일**이며, 라벨은 진짜 글자라서 나중에 다시 입력할 필요가 없습니다.

> **[VectorCraft](https://getartcraft.com/apps/vectorcraft) 설치가 필요합니다** — 오픈소스 데스크톱
> 벡터 편집기입니다([소스](https://github.com/storytold/vectorcraft)). 먼저 설치하세요. 설치돼 있지
> 않으면 스킬이 멈추고 설치를 요청합니다.

> [scientific-data-viz](scientific-data-viz-ko)의 *개념 그림* 자매 스킬: 데이터가 없는
> 개략도/다이어그램에는 이것을 사용하고, 실제 데이터를 플롯하려면 `scientific-data-viz`를 사용하세요.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure drawn in VectorCraft by scientific-workflow-viz — a four-stage shotgun-metagenomics workflow"/>
</p>

<p align="center"><sub>예시 출력 — shotgun-analysis 파이프라인을 이 스킬이 VectorCraft로 그린 그림.</sub></p>

## 🤖 Claude에서 사용하기

**시각화하려는 방법이나 과정을 설명하면** — Claude가 그림을 설계하고 VectorCraft로 그린 뒤
PDF · SVG · PNG를 건네줍니다. 예를 들어 이렇게 말하면 됩니다:

> *"이 파이프라인에 대한 BioRender 스타일 워크플로우 그림을 만들어줘."*

아래 단계는 Claude가 따르는 방법입니다.

## 5단계 프로세스

1. **내용 분석** — 핵심 개체, 단계/관계, 하나의 주요 메시지.
2. **디자인 결정** — 선형 파이프라인 · 다중 패널 · 비교 · 계층 누적 ·
   순환/루프 · 메커니즘/네트워크 · 하이브리드(패널 수는 내용에 따르며 — 절대 3개로 강제하지 않음).
3. **구성 요소 설정** — 구체적인 블록과 그들이 연결되는 방식.
4. **일러스트 선택** — 실제 방법에 기반한 아이콘 / 미니 다이어그램.
5. **VectorCraft로 그리기** — 앱에서 그리고, 내보내서 눈으로 확인하고, 잘못된 곳을 고친 뒤
   **PDF + SVG + PNG**로 제공.

**하우스 스타일:** 플랫한 과학 아이콘, 흰 배경, 진회색 텍스트, 둥근 테두리 / 컬러
헤더 바가 있는 부드러운 색상 코드 섹션, 명확한 화살표, 기본 16:9.

**일러스트 품질:** 단계 표지와 진한 헤더 띠, 테두리와 두 가지 톤을 가진 아이콘, 칩에 담은 도구 이름,
크고 굵은 글자, 내용으로 채운 패널 — 이 위키의 워크플로우 그림을 기준으로 맞춥니다.

**화살표:** 가늘고 진한 회색 화살표 한 가지, 전체가 한 방향, 가로 또는 세로로만,
각 상자는 한 번만 그림.

## 필수 조건: VectorCraft

1. **<https://getartcraft.com/apps/vectorcraft>** 에서 데스크톱 앱을 설치합니다.
2. 그게 전부입니다 — Claude가 앱의 로컬 제어 서버로 VectorCraft 창을 따로 띄우고, 함께 들어 있는
   `vectorcraft_control.py`(표준 라이브러리만 사용, 설치 불필요)로 그리기 명령을 보냅니다.
   이미 열어 둔 VectorCraft에는 붙지 않습니다.

---

[← 홈](Home-ko)
