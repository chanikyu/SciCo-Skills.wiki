# 📈 transcriptome-analysis

[English](transcriptome-analysis) · [한국어](transcriptome-analysis-ko) · 🌐 **日本語** · [中文](transcriptome-analysis-zh) · [Español](transcriptome-analysis-es)

標準的な**バルク RNA-seq** パイプライン — QC → 定量 → **発現変動解析（differential expression）** →
エンリッチメント — を、生の FASTQ または遺伝子カウント行列から実行。設計は他の SciCo スキルと同じ: 任意の
段階から開始、conda 管理のツール、ユーザー提供のリファレンス。DE は **pydeseq2**（DESeq2 モデル、純
Python）を使用し、図は [scientific-data-viz](scientific-data-viz-ja) を再利用します。

## 🤖 Claude での使い方

> *"このカウント行列で transcriptome-analysis を実行、condition = treatment。"*
>
> *"FASTQ からの RNA-seq: salmon quant → pydeseq2 DE → ボルケーノ + PCA"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-workflow.png" width="92%" alt="transcriptome-analysis pipeline: FASTQ → QC + quantification → gene count matrix → differential expression + enrichment → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ ─(quantify, --aligner salmon | kallisto | star)→ gene × samples counts
counts + metadata ─(pydeseq2: size factors → dispersion → Wald → BH-FDR)→ DE genes ─(enrichment)→
→ tables/ images/ (PCA, volcano, heatmap) script/ logs/ report.md
```

任意の段階から開始: **FASTQ → フル。遺伝子カウント行列 → DE 以降。DE テーブル → 図。**

## 出力例

合成カウント（2000 遺伝子 × 12 サンプル、Control vs Treatment）に対する実際の **pydeseq2** 実行 — **A**
サンプル PCA（95% 楕円）、**B** ボルケーノ（DE 遺伝子）、**C** ヒートマップ（上位 DE 遺伝子）。
[scientific-data-viz](scientific-data-viz-ja) によって正確にコード描画。入力はシミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-example.png" width="96%" alt="transcriptome-analysis result: PCA, volcano, heatmap"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/transcriptome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / count matrix (stage auto-detected)
    metadata="metadata.csv",      # sample_id + condition column
    condition="condition",
    out_dir="results",
    aligner="salmon",             # quantifier (e.g. salmon)
    ref_level=None,               # baseline/control level of the condition
    min_count=10,                 # low-count gene filter
    padj_thr=0.05, lfc_thr=1.0,
    threads=4,
)
```

## 注意

- pydeseq2 には生の**カウント**が必要です（TPM/FPKM ではない）。低カウント遺伝子はフィルタされ報告されます。
- リファレンスインデックス / GTF / 遺伝子セットはユーザー提供。環境 `scico-transcriptome` は初回使用時に。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
