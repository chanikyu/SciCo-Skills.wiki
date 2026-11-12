# Installation

[English](Installation) · 🌐 **한국어** · [日本語](Installation-ja) · [中文](Installation-zh) · [Español](Installation-es)

## 1. Claude Code에 플러그인 추가

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

그 다음 데이터나 그림을 설명하기만 하면 — Claude가 알맞은 스킬을 불러옵니다.

## 2. Python 환경

각 스킬은 의존성을 `skills/<skill>/requirements.txt`에 명시하며, 가상
환경은 최초 사용 시 생성됩니다. 스킬별 참고 사항:

| 스킬 | 의존성 | Python |
|---|---|---|
| [scientific-data-viz](scientific-data-viz-ko) | matplotlib, numpy, scipy, pandas, squarify | 3.9+ |
| [amplicon-analysis](amplicon-analysis-ko) | + **scikit-bio** | **≤ 3.12** (scikit-bio) |
| [scientific-workflow-viz](scientific-workflow-viz-ko) | 없음(프롬프트); 선택적 렌더링은 표준 라이브러리 사용 | 무관 |

`amplicon-analysis`의 경우, Python 3.12로 venv를 생성하세요(예: [uv](https://github.com/astral-sh/uv) 사용):

```bash
uv venv --python 3.12 venv
uv pip install --python venv/bin/python -r skills/amplicon-analysis/requirements.txt
```

## 3. VectorCraft (scientific-workflow-viz에 필수)

`scientific-workflow-viz`는 **VectorCraft** 데스크톱 앱으로 그림을 직접 그리고 PDF · SVG · PNG로
내보냅니다. 스킬을 쓰기 전에 <https://getartcraft.com/apps/vectorcraft> 에서 설치하세요
— API 키는 필요 없습니다.

자세한 내용은 [scientific-workflow-viz](scientific-workflow-viz-ko)를 참고하세요.
