# 📊 scientific-data-viz

[English](scientific-data-viz) · [한국어](scientific-data-viz-ko) · 🌐 **日本語** · [中文](scientific-data-viz-zh) · [Español](scientific-data-viz-es)

**実データ**を**出版品質のジャーナル図**（Nature / Cell / eLife スタイル）に変換。
AI 画像ジェネレーターではありません — あなたの**正確な**数値を描画する `matplotlib` コードを書き、
編集可能なベクター PDF と再現可能なスクリプトをエクスポートします。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/plot_catalogue.png" width="82%" alt="Plot catalogue"/>
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/palettes.png" width="66%" alt="Palettes"/>
</p>

## 🤖 Claude での使い方

**データと欲しい図を説明するだけ** — Claude が適切なプロットを選び、どのパレットかを尋ね、
描画して、PNG ＋編集可能な PDF を保存します。例えば、こう言うだけです:

> *"これらのグループの出版用ボックスプロットを Mann-Whitney 検定つきで作って。"*
>
> *"この CSV から PCoA / フォレストプロット / ヒートマップをジャーナルスタイルで描いて"*

`journal_style` / `stats` モジュールが、Claude が内部で使っているものです。

## 機能

| | |
|---|---|
| 🎯 適切なプロットを自動で | 意図ベースのガイドがデータ形状 → 最も明瞭なチャートへマッピング |
| 🧑‍🔬 ジャーナルのハウススタイル | 白背景、最小限の装飾、太字のパネル文字、塗りつぶした点、編集可能な PDF |
| 🎨 20 種のパレット | 色覚多様性対応 · ジャーナル（NPG/AAAS/NEJM/Lancet/JAMA/JCO/D3）· 多カテゴリ（tab20/igv/kelly） |
| 📐 凡例は外側 | データに重ならない |
| 📈 オプションの統計 | Welch の t / Mann–Whitney / 対応のある t / Wilcoxon / ANOVA / Kruskal / 相関 / log-rank / PERMANOVA — 正式な検定名、Holm 事後検定 |
| 📁 構造化された出力 | `images/*.png,*.pdf` + `script/*.py` |

## 対応プロット

比較（バー+点、ドット、グループ化バー）· 分布（ボックス、バイオリン、レインクラウド、
ストリップ/スウォーム、ヒストグラム、KDE、ECDF）· 関係（散布図+フィット+CI、バブル、hexbin）·
トレンド（線+バンド、多重線、面）· 組成（積み上げ、100%積み上げ、ツリーマップ、円）·
ランキング（順序付きバー、ロリポップ）· 対（スロープ、差分）· 効果量（フォレスト）·
行列（ヒートマップ、クラスターマップ、モザイク）· 生存（Kaplan–Meier、累積発生）·
一致（Bland–Altman）· 多変量（PCA、UMAP、PCoA）· フロー（Sankey、コード）。

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/scientific-data-viz")
import journal_style as J
J.set_style(palette="tab20")           # 20 palettes; default tab20
fig, axes = J.figure_grid(1, 3, width="2col", panel_h=2.6)
# ...plot exact data; J.legend_outside(ax); J.sig_bracket(...)...
J.save(fig, f"{images_dir}/figure1")   # -> .png (300 dpi) + editable .pdf
```

統計は `stats.py` にあります（`compare`、`posthoc`、`permanova`、`report`）。依存関係:
matplotlib, numpy, scipy, pandas, squarify。

---

[← ホーム](Home-ja)
