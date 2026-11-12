# 🔬 genome-analysis

[English](genome-analysis) · [한국어](genome-analysis-ko) · 🌐 **日本語** · [中文](genome-analysis-zh) · [Español](genome-analysis-es)

標準的な**細菌分離株**ゲノムの基盤 — リード QC → アセンブリ → アセンブリ QC →
アノテーション → 種同定 — を、生の FASTQ またはアセンブル済みコンティグ FASTA から実行。設計は
[shotgun-analysis](shotgun-analysis-ja) と同じ: 任意の段階から開始、conda 管理のツール、ユーザー提供の
データベース、構造化された出力＋ログ。

## 🤖 Claude での使い方

**分離株を Claude に説明するだけ** — conda 環境を構築し、各段階を実行し（ログを保存）、
出力の場所を案内します。例えば:

> *"この分離株のリードをアセンブル・アノテーションして、種を同定して。"*
>
> *"contigs.fasta で genome-analysis を実行 — QUAST + CheckM2 + Bakta + GTDB-Tk"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-workflow.png" width="92%" alt="genome-analysis pipeline: FASTQ → read QC → assembly → assembly QC, annotation and species identification → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ trimmed ─(assembler)→ contigs.fasta
  assembler — Illumina: SPAdes / Unicycler / Shovill / SKESA · long: Flye / Canu / Raven · hybrid: Unicycler(+long)
contigs.fasta ┬─(QUAST + CheckM2)→ assembly QC
              ├─(Bakta | Prokka)→ annotation
              └─(GTDB-Tk | fastANI)→ species identification
→ assembly/ qc/ annotation/ species/ logs/ report.md
```

任意の段階から開始: **FASTQ → フルパイプライン。コンティグ FASTA → アセンブリ QC 以降。**

## 出力例

実際の実行 — 実在するリファレンス（*M. genitalium*、580 kb）からのシミュレーションリードに対する
QC → SPAdes アセンブリ → QUAST → prodigal: **A** アセンブリの連続性（2 コンティグ、N50 410 kb、**ゲノムの 99.7%
を回収**）、**B** コンティグサイズ、**C** アセンブリ vs リファレンス（GC が一致）。
[scientific-data-viz](scientific-data-viz-ja) によって正確にコード描画。（GTDB-Tk と CheckM2 による種同定は大きなユーザー提供 DB を使うため — 非表示。）

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-example.png" width="96%" alt="genome-analysis result: assembly contiguity, contig sizes, assembly vs reference (matching GC)"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/genome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / contigs FASTA / genome (stage auto-detected)
    out_dir="results",
    assembler="spades",           # short-read assembler (long/hybrid also supported)
    long_reads=None,              # path to long reads to enable hybrid assembly
    annotator="bakta",            # or "prokka"
    speciesid="gtdbtk",           # or "fastani"
    threads=8,
)
```

## ⚠️ 実行前の注意

- **データベースは大きく、ユーザー提供です:** **GTDB-Tk ~100 GB**、Bakta ~30–70 GB、CheckM2
  （小）。DB が無ければその段階は注記つきでスキップされ、決して偽装されません。
- **アセンブリ QC（QUAST + CheckM2）はアノテーションの前に実行**され、アノテーションを信じる前に
  アセンブリが信頼できるかどうかを把握できます。
- **対象外（別スキル）:** MLST / 血清型別 → [strain-typing](strain-typing-ja)。
  AMR / 病原性 / プラスミド → [amr-profiling](amr-profiling-ja)。
- **前段はまだエンドツーエンドで検証されていません** — 標準的なツールコマンドです。自分のデータで確認してください。

## 環境

conda 環境は 1 つ、**`scico-genome`** — 初回使用時に作成（事前に確認）。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
