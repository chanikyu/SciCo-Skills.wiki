# 🏷️ strain-typing

[English](strain-typing) · [한국어](strain-typing-ko) · 🌐 **日本語** · [中文](strain-typing-zh) · [Español](strain-typing-es)

1 つまたは複数の**アセンブル済み細菌ゲノム**をタイピング — **MLST** シーケンスタイプ、オプションで
**血清型別（serotyping）**と **cgMLST**。入力はコンティグ FASTA またはそのフォルダ（バッチ）。設計は
他の SciCo スキルと同じ: conda 管理のツール、構造化された出力＋ログ、誠実な判定。

> 入力は**アセンブリ**です — リードしか無い場合は、まず
> [genome-analysis](genome-analysis-ja) でアセンブルしてからタイピングしてください。

## 🤖 Claude での使い方

> *"これらのアセンブリを MLST タイピングして。"*
>
> *"このゲノムのフォルダで strain-typing — MLST + SISTR 血清型別"*

## 実行内容（レベルを選択）

| レベル | ツール | 備考 |
|---|---|---|
| **MLST**（デフォルト） | `mlst` | ST ＋アレルプロファイル。スキーム同梱、DB ダウンロード不要 |
| **血清型別（serotyping）**（オプション） | SISTR / ECTyper | 生物種固有（Salmonella / E. coli / …） |
| **cgMLST**（オプション） | chewBBACA | ユーザー提供のスキームが必要。精密な疫学タイピング |

## ⚠️ 注意

- 血清型別は**生物種固有** — 一致するツールのみが実行され、スキルがどれかを明示します。
- 部分的 / 新規 / 欠損アレルは報告され、ST が無理に確定されることはありません。
- cgMLST には定義済みのスキームパスが必要です。

## 環境

conda 環境は 1 つ、**`scico-typing`**（`mlst`、`sistr_cmd`、`ectyper`、`chewbbaca`）— 初回
使用時に作成（事前に確認）。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
