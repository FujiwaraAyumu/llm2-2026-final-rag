# LLM講座2 2026 最終課題：日本語 Wikipedia の複数記事 RAG（Qwen3.5-0.8B）

松尾・岩澤研究室「大規模言語モデル講座2（2026）」最終課題コンペの取り組みの記録です。配布された日本語 Wikipedia のチャンクから根拠を検索し、`Qwen/Qwen3.5-0.8B`（とその追加学習モデル）で短答と根拠の chunk_id を答えます。複数の記事をたどる問い（マルチホップ）が中心です。

- 公式スコアの最高：**0.71761**（exp032、216.0 / 301）。配布版の 0.0648 から
- 回答の生成は配布ノートブックの生成・保存のセルをそのまま使い、検索の部分と、使う回答モデルだけを変えています
- 運営の質問ファイル・提出ファイル・データ・モデルの重みは、このリポジトリに含みません

## 開発レポート

手法の全体像（使用モデル・処理の流れ・学習データの作り方・学習の設定・結果）は、[report/development_report.md](report/development_report.md) にまとめています（PDF 版：[report/development_report.pdf](report/development_report.pdf)）。

## 最終の構成（exp032）

1. **1 回目の検索**：BM25（SudachiPy）＋ Ruri v3 の埋め込みを RRF で統合し、上位 200 件を Ruri v3 リランカーで並べ替え
2. **次ホップ選択モデル chain-v1**：質問と上位 10 件から「次に調べる記事と、その記事で調べる問い」を JSON で出し、記事内を検索する（1 番手と、記事が 1 つのときの 2 番手）。資料の並べ方は M10b2x
3. **N（分解して取り直す）**：次ホップ選択の 1 番手が 1 記事の問いだけ、分解モデル plan-a1 が「まず調べる問い（first_query）」と「中間の対象を入れる次の問い（second_template）」を作る。first_query で全コーパスを検索し、回答モデル v4 が上位 6 件から中間の対象を抜き出す。second_template にそれを入れて全コーパスを検索し、橋渡しと答え側の原文で資料の一部を差し替える
4. **F1（別の抜き出し器）**：同じ上位 6 件を抜き出しモデル bridge-b1 にも読ませ、v4 と違う中間の対象のときは、その経路の原文を資料の後ろに最大 2 件足す
5. **最終回答**：回答モデル reader-f2-v1（sft-v4 に、人が作った 1 記事の読解 QA〔JSQuAD・JaQuAD〕を追加で SFT したもの）が 1 回だけ答える（配布版と同じプロンプト・JSON の形の制約・greedy）。N の中間の対象の抜き出しは sft-v4 のまま

T4（Colab）で約 126〜130 分。ノートブックは `notebooks/rag_exp032.ipynb`。

## スコアの推移（主なもの）

| 提出 | 変更 | 公式スコア |
|---|---|---|
| exp000 | 配布版 | 0.0648 |
| exp003 | BM25＋Ruri を RRF、リランカーあり | 0.2973 |
| exp012 | 回答モデルを SFT（sft-v1） | 0.4169 |
| exp017 | 回答モデル sft-v4（記事をつないだ問いを追加） | 0.4934 |
| exp020 | 次ホップ選択モデル chain-v1 で次の記事を検索 | 0.6611 |
| exp022 | 2 番手の記事も検索（M10b2x） | 0.6827 |
| exp028 | N（分解 A を学習した plan-a1） | 0.6993 |
| exp031 | F1（抜き出し B の別経路を追加） | 0.7060 |
| exp032 | 最終回答を reader-f2-v1（F2）に替える | **0.7176** |


## モデル（Hugging Face）

最終構成で使った 5 つは、コレクション [LLM講座2 2026 最終課題（複数記事 RAG）](https://huggingface.co/collections/FujiwaraAyumu/llm2-2026-rag-6b0e0974eeab631e6ba0f5a4) にまとめています。

| モデル | 役割 | 元のモデル |
|---|---|---|
| [FujiwaraAyumu/qwen3.5-0.8b-llm2026-sft-v4](https://huggingface.co/FujiwaraAyumu/qwen3.5-0.8b-llm2026-sft-v4) | 中間の対象の抜き出し（N）・ほかのモデルの元 | Qwen/Qwen3.5-0.8B |
| [FujiwaraAyumu/qwen3.5-0.8b-llm2026-chain-v1](https://huggingface.co/FujiwaraAyumu/qwen3.5-0.8b-llm2026-chain-v1) | 次ホップ選択モデル（次の記事と問い） | sft-v4 |
| [FujiwaraAyumu/qwen3.5-0.8b-llm2026-plan-a1](https://huggingface.co/FujiwaraAyumu/qwen3.5-0.8b-llm2026-plan-a1) | 分解 A | Qwen/Qwen3.5-0.8B |
| [FujiwaraAyumu/qwen3.5-0.8b-llm2026-bridge-b1](https://huggingface.co/FujiwaraAyumu/qwen3.5-0.8b-llm2026-bridge-b1) | 抜き出し B | sft-v4 |
| [FujiwaraAyumu/qwen3.5-0.8b-llm2026-reader-f2-v1](https://huggingface.co/FujiwaraAyumu/qwen3.5-0.8b-llm2026-reader-f2-v1) | 最終回答（exp032） | sft-v4 |

ほかに、途中の提出で使ったモデル（sft-v1・v2y・v3・v5a・v6・r1、dpo-v7-v4、chain-v2a、ruri-v3-reranker-310m-llm2026-v1）もあります。各モデルの README に学習データと出典を書いています。

## フォルダ

| フォルダ | 中身 |
|---|---|
| `notebooks/` | 提出用のノートブック（`rag_expNNN.ipynb`。Colab の T4 で実行。出力は空）。最終は `rag_exp032.ipynb` |
| `training/` | 学習データづくり・学習・手元の評価のノートブック（Colab で実行。出力は空） |
| `report/` | 開発レポート（Markdown・PDF・図） |

ノートブックは講座の配布ノートブックを元にしており、回答の生成・保存のセルは配布版のままです。配布ノートブックそのもの・データ・運営の質問ファイルは含めていません。

## 使ったデータと出典

学習データは公開データセットから機械的に作りました（このリポジトリには含めていません）。

- [JEMHopQA](https://github.com/aiishii/JEMHopQA)（CC BY-SA 4.0）
- [NIILC QA](https://github.com/mynlp/niilc-qa)（CC BY-SA 4.0）
- [JSQuAD / JGLUE](https://github.com/yahoojapan/JGLUE)（CC BY-SA 4.0）
- [JaQuAD](https://github.com/SkelterLabsInc/JaQuAD)（CC BY-SA 3.0）
- [cl-nagoya/auto-wiki-qa](https://huggingface.co/datasets/cl-nagoya/auto-wiki-qa)（CC BY-SA 4.0）
- 配布の日本語 Wikipedia のチャンク：CC BY-SA 4.0

検索・リランク：cl-nagoya/ruri-v3-310m、cl-nagoya/ruri-v3-reranker-310m（Apache-2.0）。生成：Qwen/Qwen3.5-0.8B（Apache-2.0）。
