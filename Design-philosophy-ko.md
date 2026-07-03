# 🔬 Design philosophy

[English](Design-philosophy) · 🌐 **한국어** · [日本語](Design-philosophy-ja) · [中文](Design-philosophy-zh) · [Español](Design-philosophy-es)

이 스위트의 모든 스킬이 공유하는 원칙.

- **근사가 아닌 정확** — 데이터 그림은 코드로 렌더링되며, 이미지 모델이 값을
  지어내지 않습니다.
- **정직한 통계** — 사용한 검정을 전체 이름으로 명시하고(예: "Mann–Whitney U test, U = 41.0,
  P = 0.003"), 다중 비교 보정을 적용하며, 아무것도 꾸며내지 않습니다.
- **재현 가능** — 모든 실행은 생성 스크립트와 편집 가능한 벡터 출력물을 남기므로,
  결과를 다시 만들어내고 검증할 수 있습니다.
- **조합 가능** — 스킬들이 서로를 재사용합니다(예: [amplicon-analysis](amplicon-analysis-ko)는
  [scientific-data-viz](scientific-data-viz-ko)를 통해 렌더링).
- **손쉬움** — 도구는 **진입 장벽이 낮게** 만들어집니다: 한 줄 명령 CLI, 합리적인 기본값,
  표준 입출력 형식으로, 사용자가 부담 없이 채택할 수 있습니다.

---

[← 홈](Home-ko)
