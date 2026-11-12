<div align="center">

[English](Home) · [한국어](Home-ko) · 🌐 **日本語** · [中文](Home-zh) · [Español](Home-es)

<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/logo.png" width="150" alt="SciCo-Skills logo"/>

# SciCo-Skills

### 科学研究と論文発表のための **Claude Code スキル**集。

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-Skills-8A2BE2?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code Skills">
  <img src="https://img.shields.io/badge/version-1.6.0-1f77b4?style=for-the-badge" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-2ca02c?style=for-the-badge" alt="MIT">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="python">
  <a href="https://github.com/chanikyu/SciCo-Skills"><img src="https://img.shields.io/badge/repo-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
</p>

データを自然言語で説明するだけで、Claude が適切なスキルを実行 —
**コード描画で、正確、そして誠実な**科学的成果物（多様性、統計、図）。

</div>

---

## 📦 スキル

<details>
<summary><b>マイクロバイオーム — 群集</b></summary>

**メタゲノム（DNA）**

| スキル | 機能 |
|---|---|
| 🧬 [amplicon-analysis](amplicon-analysis-ja) | 16S/ITS マイクロバイオーム解析パイプライン — FASTQ（DADA2）または特徴量テーブル → 前処理 → **アルファ**・**ベータ**多様性（距離、PCoA、PERMANOVA）→ **示差的存在量（differential abundance）** — ジャーナル体裁の図つき。任意の段階から開始でき、scikit-bio ベースで `scientific-data-viz` を再利用。 |
| 🦠 [shotgun-analysis](shotgun-analysis-ja) | ショットガンメタゲノミクス — QC＋宿主除去 → **リードベース**プロファイリング（MetaPhlAn / Kraken2+Bracken、HUMAnN）**または** **アセンブリベース**の MAGs（MEGAHIT → MetaBAT2 + CONCOCT + SemiBin2 → DAS_Tool、CheckM2、GTDB-Tk）→ 多様性・**示差的存在量**。amplicon-analysis のコアを再利用。 |
| 👾 [virome-analysis](virome-analysis-ja) | メタゲノムからの**ウイルス叢**／**ファージ** — geNomad によるウイルス同定 → CheckV QC → **vOTUs**（95% ANI/85% AF）→ CoverM 存在量（breadth ≥75%）→ 多様性・**示差解析**。amplicon のコアを再利用し、shotgun のアセンブリを土台にする。 |
| 💊 [resistome-analysis](resistome-analysis-ja) | メタゲノムのリードから得る**レジストーム**／群集の **AMR** — ARG 検出（RGI/CARD、DeepARG、AMR++）→ hAMRonization → 正規化（RPKM + per-cell）→ 薬剤クラスへの集約 → ARG × サンプル → 多様性・**示差解析**。amplicon のコアを再利用（単一分離株向けの amr-profiling とは対照的）。 |
| 🧭 [strain-tracking](strain-tracking-ja) | メタゲノムのコホートにわたる**株トラッキング** — 同一株の**共有／伝播／持続性**: プロファイリング（StrainPhlAn 4、inStrain popANI）→ 菌種ごとの株距離行列 → 共有ネットワーク + 経時的な持続性。コホート向け（単一分離株向けの strain-typing とは対照的）。 |

**メタトランスクリプトーム（RNA）**

| スキル | 機能 |
|---|---|
| 🧪 [metatranscriptome-analysis](metatranscriptome-analysis-ja) | 群集 **RNA-seq** — QC＋宿主除去 → **rRNA 除去（SortMeRNA）** → 活動中の群集の機能的（HUMAnN）・分類学的（MetaPhlAn）プロファイリング → 多様性・**示差的存在量**。shotgun + amplicon のコアを再利用。 |

**メタボローム（Metabolome）**

| スキル | 機能 |
|---|---|
| ⚗️ [microbiome-metabolome-analysis](microbiome-metabolome-analysis-ja) | アノテーション済み feature table からのメタボロミクス — フィルタリング／欠測値補完 → PQN → log+Pareto → **単変量解析**（BH-FDR、volcano）→ PCA / PLS-DA + VIP + 並べ替え検定 → ヒートマップ；オプションで **ORA**。 |

**マルチオミクス統合（Multi-omics integration）**

| スキル | 機能 |
|---|---|
| 🔗 [microbiome-multiomics-analysis](microbiome-multiomics-analysis-ja) | ペアリングされた**メタゲノム + メタトランスクリプトーム + メタボローム**を統合 — オミクスごとの CLR/log → **PERMANOVA** → オミクス間 Spearman ネットワーク（BH-FDR）→ Procrustes/Mantel 一致性；オプションで **MOFA+**。 |

</details>

<details>
<summary><b>分離株 — 単一生物</b></summary>

**ゲノム（DNA）**

| スキル | 機能 |
|---|---|
| 🔬 [genome-analysis](genome-analysis-ja) | 細菌の**分離株ゲノム**の基盤 — FASTQ またはコンティグ → QC → アセンブリ（SPAdes/Unicycler/Shovill/SKESA/Flye/Canu/Raven）→ **アセンブリ QC**（QUAST、CheckM2）→ アノテーション（Bakta/Prokka）→ **種同定**（GTDB-Tk/ANI）。任意の段階から開始可能。 |
| 🏷️ [strain-typing](strain-typing-ja) | アセンブル済みゲノムの株タイピング — **MLST** シーケンスタイプ（mlst）、オプションで**血清型別（serotyping）**（SISTR/ECTyper）と **cgMLST**（chewBBACA）。 |
| 🛡️ [amr-profiling](amr-profiling-ja) | アセンブル済みゲノムを **AMR 遺伝子**、**病原性因子**、**プラスミドレプリコン**についてスクリーニング — AMRFinderPlus + abricate（CARD/ResFinder、VFDB、PlasmidFinder）。 |

**トランスクリプトーム（RNA）**

| スキル | 機能 |
|---|---|
| 📈 [transcriptome-analysis](transcriptome-analysis-ja) | バルク **RNA-seq** — FASTQ またはカウント行列 → QC → 定量（`--aligner` で Salmon/kallisto/STAR）→ **発現変動解析（differential expression、pydeseq2）** → エンリッチメント、PCA / ボルケーノ / ヒートマップつき。任意の段階から開始可能。 |

**メタボローム（代謝物）**

| スキル | 機能 |
|---|---|
| ⚛️ [metabolomics-analysis](metabolomics-analysis-ja) | メタボロミクスのアップストリーム — raw LC-MS/GC-MS → 特徴量検出（asari/XCMS · eRah/MS-DIAL）→ アライメント → QC（RSD、QC-RLSC ドリフト）→ アノテーション（matchms、MSI レベル）→ アノテーション済み feature table。microbiome-metabolome-analysis へ引き渡す。 |

</details>

<details>
<summary><b>可視化</b></summary>

| スキル | 機能 |
|---|---|
| 📊 [scientific-data-viz](scientific-data-viz-ja) | 実データから作る出版品質のジャーナル図 — コードで描画するため全ての値が正確。20 種のパレット、凡例は外側配置、オプションの統計（t / ANOVA / Mann–Whitney / Kruskal / 相関 / log-rank / **PERMANOVA**）、構造化された `images/` + `script/` 出力。 |
| 🧫 [scientific-workflow-viz](scientific-workflow-viz-ja) | BioRender スタイルの高品質な **コンセプト図**（ワークフロー / メカニズム / 比較）を [VectorCraft](https://getartcraft.com/apps/vectorcraft) デスクトップアプリ（**インストール必須**）で**直接描画**し、**PDF・SVG・PNG** の 3 ファイルで納品。テキストラベルは正確です。 |

</details>

<details>
<summary><b>ツール構築</b></summary>

| スキル | 機能 |
|---|---|
| 🛠️ [bioinfo-tool-builder](bioinfo-tool-builder-ja) | 研究目標から**新しいバイオインフォマティクスツールを自律的に構築** — 論文/ツールの徹底調査 → アルゴリズム設計 → 実現可能性 → **実在する競合ツールとの誠実なベンチマーク**（真値により近く）、conda 分離、二視点レビュー、低摩擦の CLI。報告は 4 つのゲートのみ。 |

</details>

## 🚀 クイックスタート

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

詳しいセットアップは [Installation](Installation-ja) ページを参照。

## 🔬 設計思想

- **近似ではなく正確に** — データ図はコードで描画され、値が捏造されることはない。
- **誠実な統計** — 使用した検定は正式名称で明示し、補正を適用し、何も捏造しない。
- **再現可能** — 実行ごとにスクリプトと編集可能なベクター出力を生成。
- **組み合わせ可能** — スキルは互いに再利用し合う（amplicon-analysis は scientific-data-viz を通して描画）。

---

リポジトリ: [github.com/chanikyu/SciCo-Skills](https://github.com/chanikyu/SciCo-Skills) ·
README は English / 한국어 / 日本語 / 中文 / Español で提供 · MIT ライセンス。
