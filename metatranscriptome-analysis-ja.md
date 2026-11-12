# 🧪 metatranscriptome-analysis

[English](metatranscriptome-analysis) · [한국어](metatranscriptome-analysis-ko) · 🌐 **日本語** · [中文](metatranscriptome-analysis-zh) · [Español](metatranscriptome-analysis-es)

標準的な**群集 RNA-seq（メタトランスクリプトーム）**パイプライン — QC → 宿主除去 → **rRNA 除去**
→ **活動中**の群集の機能的＋分類学的プロファイリング → 示差的存在量＋多様性 —
を、生の FASTQ または存在量テーブルから実行。設計は [shotgun-analysis](shotgun-analysis-ja) と同じ（それを
再利用）で、違いは **rRNA 除去（SortMeRNA）** とプロファイリングが RNA に対して行われる点です。下流は
[amplicon-analysis](amplicon-analysis-ja) のコアを再利用し、図は [scientific-data-viz](scientific-data-viz-ja) を再利用します。

## 🤖 Claude での使い方

> *"この HUMAnN pathabundance テーブルで metatranscriptome-analysis、condition = disease。"*
>
> *"FASTQ からの群集 RNA: SortMeRNA で rRNA 除去 → HUMAnN → 示差的パスウェイ"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-workflow.png" width="92%" alt="metatranscriptome-analysis pipeline: FASTQ → QC, host and rRNA removal → function / taxonomy profiling → community analysis → output"/>
</p>

```
raw FASTQ ─(fastp QC + host removal[opt])→ ─(rRNA removal: SortMeRNA)→ non-rRNA mRNA
mRNA ┬─(HUMAnN)→ pathway / gene-family abundance (function expression)
     └─(MetaPhlAn)→ species abundance (active community)
abundance (functions OR taxa) → CORE (reused): preprocess → alpha → beta (PCoA, PERMANOVA)
                              → differential abundance → tables/ images/ script/ logs/ report.md
```

任意の段階から開始: **FASTQ → フル。機能/分類の存在量テーブル → 多様性＋示差解析。**

## 出力例

合成パスウェイ存在量テーブル（20 サンプル、Healthy vs
Disease）に対する**検証済みの下流**による例 — **A** 発現パスウェイ組成、**B** アルファ多様性、**C** ベータ多様性（Bray–Curtis
PCoA + PERMANOVA、95% 楕円）、**D** パスウェイごとの発現変動。[scientific-data-viz](scientific-data-viz-ja) によって正確に
コード描画。入力はシミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-example.png" width="96%" alt="metatranscriptome-analysis result: pathway composition, alpha, beta PCoA, differential by pathway"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/metatranscriptome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / abundance table (stage auto-detected)
    metadata="metadata.csv",      # sample_id + condition column
    condition="condition",
    out_dir="results",
    profiler="humann",            # functional/taxonomic profiler
    da_method="clr_test",         # differential abundance test
    metric="braycurtis",          # beta-diversity distance
    threads=4,
)
```

## 注意

- **rRNA 除去（SortMeRNA）はメタトランスクリプトームに必須**です。除去された%を報告します。
- ここでの存在量は機能/分類群の**発現**であり、単なる有無ではありません。
- DB（宿主 / rRNA / HUMAnN / MetaPhlAn）はユーザー提供。環境 `scico-metatx` は初回使用時に。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
