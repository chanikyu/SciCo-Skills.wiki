# 📊 scientific-data-viz

[English](scientific-data-viz) · 🌐 **한국어** · [日本語](scientific-data-viz-ja) · [中文](scientific-data-viz-zh) · [Español](scientific-data-viz-es)

**실제 데이터**를 **출판 품질의 저널 그림**(Nature / Cell / eLife 스타일)으로 바꿉니다.
AI 이미지 생성기가 아니라, 여러분의 **정확한** 수치를 렌더링하는 `matplotlib` 코드를 작성한 뒤,
편집 가능한 벡터 PDF와 재현 가능한 스크립트를 내보냅니다.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/plot_catalogue.png" width="82%" alt="Plot catalogue"/>
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/palettes.png" width="66%" alt="Palettes"/>
</p>

## 🤖 Claude에서 사용하기

**데이터와 원하는 그림을 설명하면** — Claude가 알맞은 플롯을 고르고, 어떤
팔레트를 쓸지 묻고, 렌더링한 뒤, PNG + 편집 가능한 PDF를 저장합니다. 예를 들어 이렇게 말하면 됩니다:

> *"이 그룹들에 대해 Mann-Whitney 검정을 넣은 출판용 박스 플롯을 만들어줘."*
>
> *"이 CSV로 PCoA / forest plot / 히트맵을 저널 스타일로 그려줘"*

`journal_style` / `stats` 모듈이 Claude가 내부적으로 사용하는 것입니다.

## 기능

| | |
|---|---|
| 🎯 알맞은 플롯을 자동으로 | 의도 기반 가이드가 데이터 형태 → 가장 명확한 차트로 매핑 |
| 🧑‍🔬 저널 하우스 스타일 | 흰 배경, 최소한의 장식, 굵은 패널 문자, 채워진 점, 편집 가능한 PDF |
| 🎨 20가지 팔레트 | 색각 이상 안전 · 저널(NPG/AAAS/NEJM/Lancet/JAMA/JCO/D3) · 다범주(tab20/igv/kelly) |
| 📐 범례 바깥 배치 | 데이터를 절대 가리지 않음 |
| 📈 선택적 통계 | Welch's t / Mann–Whitney / paired-t / Wilcoxon / ANOVA / Kruskal / 상관 / 로그순위(log-rank) / PERMANOVA — 전체 검정 이름, Holm 사후검정 |
| 📁 구조화된 출력 | `images/*.png,*.pdf` + `script/*.py` |

## 지원 플롯

비교(막대+점, 도트, 그룹 막대) · 분포(박스, 바이올린, 레인클라우드,
스트립/스웜, 히스토그램, KDE, ECDF) · 관계(산점도+적합+CI, 버블, 헥스빈) ·
추세(선+밴드, 다중 선, 영역) · 조성(누적, 100% 누적, 트리맵, 파이) ·
순위(정렬 막대, 롤리팝) · 짝(슬로프, 차이) · 효과 크기(forest) ·
행렬(히트맵, 클러스터맵, 모자이크) · 생존(Kaplan–Meier, 누적 발생) ·
일치도(Bland–Altman) · 다변량(PCA, UMAP, PCoA) · 흐름(Sankey, chord).

## 직접 실행하기 (Python)

스킬이 이를 대신 실행해 주지만, 직접 실행할 수도 있습니다:

```python
import sys; sys.path.insert(0, "skills/scientific-data-viz")
import journal_style as J
J.set_style(palette="tab20")           # 20 palettes; default tab20
fig, axes = J.figure_grid(1, 3, width="2col", panel_h=2.6)
# ...plot exact data; J.legend_outside(ax); J.sig_bracket(...)...
J.save(fig, f"{images_dir}/figure1")   # -> .png (300 dpi) + editable .pdf
```

통계는 `stats.py`(`compare`, `posthoc`, `permanova`, `report`)에 있습니다. 의존성:
matplotlib, numpy, scipy, pandas, squarify.

---

[← 홈](Home-ko)
