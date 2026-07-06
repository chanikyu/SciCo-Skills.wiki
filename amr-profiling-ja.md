# 🛡️ amr-profiling

[English](amr-profiling) · [한국어](amr-profiling-ko) · 🌐 **日本語** · [中文](amr-profiling-zh) · [Español](amr-profiling-es)

1 つまたは複数の**アセンブル済み細菌ゲノム**を **AMR 遺伝子、病原性因子、
プラスミドレプリコン**についてスクリーニング — **AMRFinderPlus** と **abricate** を使用。入力はコンティグ FASTA または
そのフォルダ（バッチ）。設計は他の SciCo スキルと同じ: conda 管理のツール、構造化された
出力＋ログ、誠実な判定。

> 入力は**アセンブリ**です — リードしか無い場合は、まず
> [genome-analysis](genome-analysis-ja) でアセンブルしてからスクリーニングしてください。

## 🤖 Claude での使い方

> *"これらのアセンブリを AMR・病原性・プラスミドについてスクリーニングして。"*
>
> *"このゲノムで amr-profiling — AMRFinderPlus を --organism Escherichia で"*

## 実行内容

| 対象 | ツール | データベース |
|---|---|---|
| **AMR**（主） | AMRFinderPlus | NCBI AMR（`amrfinder -u` / `--amrfinder-db`） |
| **AMR**（副） | abricate | CARD / ResFinder（同梱） |
| **病原性** | abricate | VFDB（同梱） |
| **プラスミドレプリコン** | abricate | PlasmidFinder（同梱） |

バッチ実行では、データベースごとにゲノム横断の abricate **有無サマリー**が得られます。

## 出力例

12 分離株の画面例（シミュレーションのデモデータ）— **A** レジストーム: 抗菌薬クラスごとにグループ化・色分けした AMR 遺伝子の有無、**B** 病原性因子とプラスミドレプリコン。濃淡＝ヒットの同一性（% identity）。[scientific-data-viz](scientific-data-viz-ja) によって正確にコード描画。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amr-profiling-example.png" width="96%" alt="amr-profiling result: resistome heatmap by drug class, virulence and plasmid presence"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/amr-profiling")
import pipeline
pipeline.run(
    input_path="assembly.fasta",  # genome/contigs FASTA, or a directory of them
    out_dir="results",
    organism=None,                # e.g. "Escherichia"/"Salmonella" for organism-specific AMR calls
    amrfinder_db=None,            # prebuilt AMRFinderPlus DB path (else tool default)
    threads=4,
)
```

## ⚠️ 注意

- 遺伝子ヒットは**遺伝子型を予測するものであり、臨床的表現型ではありません** — レポートにその旨を記載します。
- データベース＋バージョンおよび同一性/カバレッジのしきい値は常に報告されます。
- AMRFinderPlus には DB が必要です（`amrfinder -u`、または `--amrfinder-db`）。無ければ注記つきでスキップ。

## 環境

conda 環境は 1 つ、**`scico-amr`**（`ncbi-amrfinderplus`、`abricate`）— 初回使用時に作成（事前に
確認）。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
