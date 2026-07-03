# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · 🌐 **한국어** · [日本語](scientific-workflow-viz-ja) · [中文](scientific-workflow-viz-zh) · [Español](scientific-workflow-viz-es)

고품질 **BioRender 스타일** 과학 그림 — 워크플로우, 파이프라인, 메커니즘, 비교, 타임라인,
또는 다중 패널 인포그래픽 — 을 위한 **바로 붙여넣을 수 있는 이미지 프롬프트**를 생성합니다.
주 출력은 텍스트 프롬프트입니다(FigureLabs / BioRender AI / 임의의 AI 이미지
도구에 붙여넣기); **선택적으로**, Google **Nano Banana**(Gemini image API)로 곧바로 이미지로 렌더링할 수 있습니다.

> [scientific-data-viz](scientific-data-viz-ko)의 *개념 그림* 자매 스킬: 데이터가 없는
> 개략도/다이어그램에는 이것을 사용하고, 실제 데이터를 플롯하려면 `scientific-data-viz`를 사용하세요.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure produced from a scientific-workflow-viz prompt — a BioRender-style scientific workflow infographic"/>
</p>

<p align="center"><sub>Example output — a figure rendered from a scientific-workflow-viz prompt.</sub></p>

## 🤖 Claude에서 사용하기

**시각화하려는 방법이나 과정을 설명하면** — Claude가 바로 붙여넣을 수 있는
이미지 프롬프트를 작성합니다(Nano Banana 키를 제공하면 렌더링도 가능). 예를 들어 이렇게 말하면 됩니다:

> *"이 파이프라인에 대한 BioRender 스타일 워크플로우 그림을 만들어줘."*
>
> *"...그리고 Nano Banana로 렌더링해줘"* (`GEMINI_API_KEY`를 설정한 후)

아래 단계는 Claude가 그 프롬프트를 작성할 때 따르는 방법입니다.

## 5단계 프로세스

1. **내용 분석** — 핵심 개체, 단계/관계, 하나의 주요 메시지.
2. **디자인 결정** — 선형 파이프라인 · 다중 패널 · 비교 · 계층 누적 ·
   순환/루프 · 메커니즘/네트워크 · 하이브리드(패널 수는 내용에 따르며 — 절대 3개로 강제하지 않음).
3. **구성 요소 설정** — 구체적인 블록과 그들이 연결되는 방식.
4. **일러스트 선택** — 실제 방법에 기반한 아이콘 / 미니 다이어그램.
5. **프롬프트 작성** — 하우스 스타일로 조립하여, 일반 코드 블록에 담음.

**하우스 스타일:** 플랫한 과학 아이콘, 흰 배경, 진회색 텍스트, 둥근 테두리 / 컬러
헤더 바가 있는 부드러운 색상 코드 섹션, 명확한 화살표, 기본 16:9.

## 선택: Google Nano Banana로 렌더링

**Google Gemini API 키**가 있으면 프롬프트를 직접 렌더링할 수 있습니다(표준 라이브러리만 쓰는 헬퍼, 설치 불필요):

```bash
export GEMINI_API_KEY="your-key"        # from https://aistudio.google.com/apikey — never commit it
python nano_banana.py --prompt-file prompt.txt --out figure.png --aspect 16:9
```

옵션: `--model`(기본값 `gemini-2.5-flash-image`), `--aspect`, `--api-key`. 키는
`GEMINI_API_KEY` / `GOOGLE_API_KEY`에서 읽으며 절대 저장하거나 출력하지 않습니다. AI가 생성한
이미지는 여전히 텍스트를 뭉갤 수 있으니 — 최종 그림에서는 **PowerPoint에서 레이블/수식을 다시 입력하세요**.

---

[← 홈](Home-ko)
