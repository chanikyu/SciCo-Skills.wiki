# 🔗 microbiome-multiomics-analysis

[English](microbiome-multiomics-analysis) · [한국어](microbiome-multiomics-analysis-ko) · 🌐 **日本語** · [中文](microbiome-multiomics-analysis-zh) · [Español](microbiome-multiomics-analysis-es)

**同じサンプル**上で得られた 2〜3 のペアオミクス — メタゲノム（分類群／機能）、メタトランスクリプトーム
（発現）、メタボローム（代謝物）— を 1 つの解析に**統合**します: どの層が condition シグナルを担うのか、
どの特徴が層をまたいで連動するのか、そして層どうしが一致するのか。他の SciCo スキルと同じ設計で、図は
[scientific-data-viz](scientific-data-viz-ja) を再利用します。オミクスごとのスキル（[shotgun-analysis](shotgun-analysis-ja)、
[metatranscriptome-analysis](metatranscriptome-analysis-ja)、
[microbiome-metabolome-analysis](microbiome-metabolome-analysis-ja)）の上に構築されます — まずそれらを実行して各テーブルを得てください。

## 🤖 Claude での使い方

> *"このメタゲノム + メタボロームテーブルを統合、condition = disease。"*
>
> *"これらのペアオミクスについてオミクス間相関ネットワーク + MOFA 因子"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-workflow.png" width="92%" alt="microbiome-multiomics-analysis pipeline: paired omic tables → align + transform → per-omic footprint, cross-omic correlation, concordance → output"/>
</p>

```
{omic tables} + metadata ─(align samples; report drops)→ per omic ─(CLR [compositional] · log+scale [metabolome])→
 per omic ── PERMANOVA (Aitchison) + dispersion check → condition footprint (R², p) per layer
 cross-omic ── Spearman correlation (A×B) + BH-FDR → significant pairs + bipartite network
 concordance ── Procrustes (PCoA overlay) + Mantel → do the layers arrange samples congruently?
 (optional) MOFA+ shared factors · concatenated-CLR PLS-DA (DIABLO substitute)
→ tables/ images/ (correlation heatmap, PERMANOVA, Procrustes) script/ logs/ report.md
```

## 出力例

合成の**ペア 3-オミクス**（30 サンプル、Healthy vs Disease）に対するスキルの実際の実行 — **A**
オミクスごとの PERMANOVA（condition footprint）、**B** オミクス間 Spearman ρ ヒートマップ（BH-FDR; 連動する
分類群–代謝物ブロックが見える）、**C** Procrustes + Mantel 一致性。[scientific-data-viz](scientific-data-viz-ja) によって
正確にコード描画。入力はシミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-example.png" width="96%" alt="microbiome-multiomics-analysis result: PERMANOVA per omic, cross-omic correlation heatmap, Procrustes concordance"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/microbiome-multiomics-analysis")
import pipeline
pipeline.run(
    omics={                       # one table per omic (samples x features)
        "microbiome": "genus.csv",
        "metabolome": "metabolites.csv",
    },
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    min_overlap=8,                # min shared samples required across omics
    top_n=200,                    # features kept per omic for integration
    do_mofa=False,                # True to add MOFA+ latent factors
    do_plsda=False,               # True to add PLS-DA
)
```

## 注意

- **組成的オミクスは CLR 変換**してから相関／PERMANOVA にかけます（生の相対存在量では偽の負の相関が
  生じます）; メタボロームは log + スケーリング。
- オミクス間検定は範囲を限定し（prevalence／top-N）、**オミクスペアごと**に BH-FDR を適用します; 検定した数を
  報告します。相関 ≠ 因果; ペアサンプルが約 20 未満なら探索的です。
- **DIABLO は R 専用** — 代替として concatenated-CLR PLS-DA を提供します。環境 `scico-multiomics`。
  [Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
