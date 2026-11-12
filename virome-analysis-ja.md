# 👾 virome-analysis

[English](virome-analysis) · [한국어](virome-analysis-ko) · 🌐 **日本語** · [中文](virome-analysis-zh) · [Español](virome-analysis-es)

メタゲノムから **ウイルス叢（virome）** — 細菌プロファイラー（MetaPhlAn / Kraken）が
見落とすウイルスとバクテリオファージ — を回収して解析します: ウイルス性コンティグの同定 → QC →
**vOTU** への重複除去 → リードマッピングによる存在量 → 多様性＋示差解析。他の SciCo スキルと
同じ設計思想です。下流は **[amplicon-analysis](amplicon-analysis-ja) のコアを再利用**し、図は
[scientific-data-viz](scientific-data-viz-ja) を再利用、[shotgun-analysis](shotgun-analysis-ja)（アセンブリ）を土台にします。

## 🤖 Claude での使い方

> *"これらのコンティグで virome-analysis を実行 — geNomad → CheckV → vOTUs → これらのリードをマッピング → グループごとの示差解析。"*
>
> *"この vOTU 存在量テーブルを解析して: Jaccard 多様性＋示差的 vOTU"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-workflow.png" width="92%" alt="virome-analysis pipeline: contigs → viral identification + QC (geNomad, CheckV, dereplication) → vOTU abundance → community analysis → output"/>
</p>

```
contigs (≥1.5 kb) ─(geNomad: viral identification)→ ─(CheckV: QC + provirus excision, keep Medium+)→
   ─(dereplicate: 95% ANI / 85% AF, MIUViG)→ vOTUs ─(map reads: CoverM, breadth ≥75%)→ vOTU × samples abundance
abundance → CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
          → differential abundance → tables/ images/ script/ logs/ report.md
```

オプション / 外部（自動実行しない）: taxonomy · iPHoP による宿主予測 · BACPHLIP によるライフスタイル · vConTACT3 · VirSorter2。
任意の段階から開始: **コンティグ → フルパイプライン; vOTU 存在量テーブル → 多様性＋示差解析。**

## 出力例

合成 vOTU テーブル（30 サンプル、Healthy vs Disease）に対する、スキルによる**実際の下流処理** — **A** CheckV
の品質ティア＋重複除去（210 ゲノム → 120 vOTU）、**B** グループごとの vOTU リッチネス、**C** ベータ多様性
（**Jaccard** PCoA + PERMANOVA、95% 楕円）、**D** 示差的 vOTU。[scientific-data-viz](scientific-data-viz-ja) による
コード描画で、入力はシミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-example.png" width="96%" alt="virome-analysis result: CheckV quality tiers, vOTU richness, Jaccard PCoA, differential vOTUs"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/virome-analysis")
import pipeline
pipeline.run(
    input_path="contigs.fasta",   # contigs FASTA / vOTU abundance table (stage auto-detected)
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    reads_dir="reads/",           # required at the contigs stage (maps reads for vOTU abundance)
    min_score=0.7,                # geNomad viral-score cutoff
    da_method="clr_test",         # differential abundance test
    metric="braycurtis",          # beta-diversity distance
)
```

## 注意

- **vOTU は被覆幅（coverage-breadth）≥ 75% を超えた場合にのみ「存在」とみなされます**（たった 1 本の迷いリードでは不可）。
- **宿主予測（iPHoP）は信頼度が低く**、ウイルス分類も粗い — その旨を明記し、自動実行はしません。
- ウイルスの RPKM は**組成的（compositional）**です（CLR で処理; virome テーブルは疎なので `min_prevalence` を高めに）;
  リッチネスは**シーケンス深度に交絡**します; Bray–Curtis と併せて **Jaccard** も報告します。DB は大きく（geNomad ~1.4 GB、
  CheckV ~10 GB、iPHoP ~40 GB はオプション）、環境は `scico-virome`。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
