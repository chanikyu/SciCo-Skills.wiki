# ⚗️ microbiome-metabolome-analysis

[English](microbiome-metabolome-analysis) · [한국어](microbiome-metabolome-analysis-ko) · 🌐 **日本語** · [中文](microbiome-metabolome-analysis-zh) · [Español](microbiome-metabolome-analysis-es)

標準的な**ノンターゲットメタボロミクスの統計ワークフロー** — **アノテーション済み feature table** から
（MetaboAnalyst の「Statistical Analysis」スコープ; 生のピークピッキングは完了済みと仮定）— フィルタリング →
正規化 → 変換 + スケーリング → 単変量 → 多変量 → ヒートマップ → オプションでエンリッチメント。他の SciCo
スキルと同じ設計: 任意の段階から開始でき、conda 管理の**純 Python**統計。図は
[scientific-data-viz](scientific-data-viz-ja) を再利用します。

## 🤖 Claude での使い方

> *"この代謝物テーブルで microbiome-metabolome-analysis、group = condition。"*
>
> *"メタボロミクス統計: PQN → log+Pareto → PLS-DA + VIP に並べ替え検定つき"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-workflow.png" width="92%" alt="microbiome-metabolome-analysis pipeline: annotated feature table → clean → normalize, transform, scale → univariate + multivariate statistics → output"/>
</p>

```
annotated table ─(clean: drop >50% missing → half-min impute → prevalence/variance filter, group-blind)→
   ─(normalize: PQN)→ ─(transform: log)→ ─(scale: Pareto)→
univariate: t / Mann-Whitney (2 grp) · ANOVA / Kruskal (>2) + fold-change → BH-FDR → volcano
multivariate: PCA → PLS-DA + VIP + CV accuracy + permutation test → heatmap (top features)
→ tables/ images/ (PCA, volcano, PLS-DA + VIP, heatmap) script/ logs/ report.md
```

任意の段階から開始: **feature table → フル。統計/結果テーブル → 図。**

## 出力例

合成データ（40 サンプル × 200 代謝物、Control vs Disease）に対するスキルの実際の実行 — **A**
メタボローム PCA、**B** 単変量 volcano（BH-FDR）、**C** 誠実な並べ替え *P* つきの PLS-DA スコア、**D**
VIP（>1）で選んだ上位特徴。[scientific-data-viz](scientific-data-viz-ja) によって正確にコード描画。入力は
シミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-example.png" width="96%" alt="microbiome-metabolome-analysis result: PCA, volcano, PLS-DA, VIP"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/microbiome-metabolome-analysis")
import pipeline
pipeline.run(
    input_path="metabolites.csv", # samples x metabolites table
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    impute="halfmin",             # missing-value imputation
    norm="pqn",                   # normalization (probabilistic quotient)
    scale="pareto",               # scaling before multivariate stats
    padj_thr=0.05, lfc_thr=1.0,
)
```

## 注意

- 順序は固定: **filter → PQN → log + Pareto → stats**、すべて group-blind（リークなし）。
- **PLS-DA は過学習しやすい** — CV 精度と並べ替え検定を常に報告します。
- エンリッチメント（ORA）は**独立したヘルパー**（KEGG/HMDB ID が必要）で、自動実行はされません。結果は
  アノテーション信頼度（MSI レベル）の不確実性を引き継ぎます。純 Python; 環境 `scico-metabolome`。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
