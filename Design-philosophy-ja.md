# 🔬 設計思想

[English](Design-philosophy) · [한국어](Design-philosophy-ko) · 🌐 **日本語** · [中文](Design-philosophy-zh) · [Español](Design-philosophy-es)

スイート内のすべてのスキルで共有される原則。

- **近似ではなく正確に** — データ図はコードで描画され、値が画像モデルによって捏造される
  ことはない。
- **誠実な統計** — 使用した検定は正式名称で明示し（例: 「Mann–Whitney U 検定、U = 41.0、
  P = 0.003」）、多重比較補正を適用し、何も捏造しない。
- **再現可能** — 実行ごとに生成用スクリプトと編集可能なベクター出力を出すため、
  結果を再生成・検証できる。
- **組み合わせ可能** — スキルは互いに再利用し合う（例: [amplicon-analysis](amplicon-analysis-ja)
  は [scientific-data-viz](scientific-data-viz-ja) を通して描画）。
- **手間いらず** — ツールは**低摩擦**に設計されている: ワンコマンドの CLI、妥当なデフォルト、
  標準的な入出力形式により、ユーザーは負担なく導入できる。

---

[← ホーム](Home-ja)
