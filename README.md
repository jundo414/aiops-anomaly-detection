# aiops-anomaly-detection

書籍『Pythonで作りながら学ぶAIOps異常検知基盤』のサンプルコード（Jupyter Notebook）です。

各ノートブックには実行結果（出力と図）が入っています。自分で入力したコードの結果と見比べる用途にも使えます。

## ダウンロード

- **ZIP**：このページ上部の「Code」→「Download ZIP」
- **Git**：`git clone https://github.com/jundo414/aiops-anomaly-detection.git`

初版の出版時点のコードは [Releases](https://github.com/jundo414/aiops-anomaly-detection/releases) の `v1.0` から取得できます。`main` ブランチには、その後の不具合修正が入ります。

## 実行環境の準備

Python 3.12 以上を前提とします（本書は Python 3.14 と `requirements.txt` の版で検証しています）。

```bash
python -m venv .venv
source .venv/bin/activate        # Windows は .venv\Scripts\activate
pip install -r requirements.txt
cd notebooks
jupyter lab
```

グラフの日本語表示には、日本語フォント（Noto Sans CJK JP、IPAex ゴシック、ヒラギノ角ゴシック、游ゴシック、メイリオのいずれか）が必要です。

## Google Colab で実行する

下の表の「Open in Colab」から、各章のノートブックを Google Colab で開けます。

1. ノートブックの先頭にある「Colab 準備」のセルを実行します。ライブラリと日本語フォントを入れ終わると、ランタイムが自動で再起動します（数分かかります）。
2. 再起動したら、もう一度「Colab 準備」のセルから順に実行します。練習用データがなければ、ここで第 2 章を実行して作ります。

- 「Colab 準備」のセルは本文には載っていません。手元の Jupyter で実行したときは何もしません。
- Colab のランタイムは一定時間で消えます。消えた後は、1 からやり直してください。
- Colab の Python の版によっては、`requirements.txt` の版が入らないことや、数値が本文と細かくずれることがあります。本文と同じ結果を確かめたいときは、手元の環境で実行してください。

## フォルダの構成

```text
notebooks/
├── ch01_evaluation/ … ch19_backtest/   第 1 章〜第 19 章
├── sup1_ts_models/ … sup4_reliability_or/   補章 1〜4
├── final_production/   終章
├── appD_connectors/    付録 D
├── data/               第 2 章が作る練習用データ（telemetry.pkl）
└── fig/                図の画像
```

- 章ごとのフォルダに、フォルダと同じ名前のノートブックが 1 つ入っています。
- **最初に `ch02_simulator` を実行してください。** 練習用データ `data/telemetry.pkl` が作られます（リポジトリには含めていません）。
- その後は、どの章から実行しても動きます。各ノートブックは、必要な前の章を最初のセルの `%run ../chNN_xxx/chNN_xxx.ipynb` で読み込みます。
- ノートブックは、自分のフォルダを作業フォルダとして実行します（Jupyter で開けばそうなります）。フォルダの名前や位置を変えると `%run` が失敗します。

## 章とノートブックの対応（本の掲載順）

| 章 | ノートブック | 追加で使うライブラリ | Colab |
| --- | --- | --- | --- |
| 第 1 章　問題の定式化と評価指標 | [ch01_evaluation](notebooks/ch01_evaluation/ch01_evaluation.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch01_evaluation/ch01_evaluation.ipynb) |
| 第 2 章　合成テレメトリ・シミュレータ | [ch02_simulator](notebooks/ch02_simulator/ch02_simulator.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch02_simulator/ch02_simulator.ipynb) |
| 第 3 章　疎結合アーキテクチャ | [ch03_architecture](notebooks/ch03_architecture/ch03_architecture.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch03_architecture/ch03_architecture.ipynb) |
| 第 4 章　ルールベース検知 | [ch04_rules](notebooks/ch04_rules/ch04_rules.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch04_rules/ch04_rules.ipynb) |
| 第 5 章　分布ベースの統計検知 | [ch05_distribution](notebooks/ch05_distribution/ch05_distribution.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch05_distribution/ch05_distribution.ipynb) |
| 第 6 章　変化検知 | [ch06_change](notebooks/ch06_change/ch06_change.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch06_change/ch06_change.ipynb) |
| 第 7 章　季節性とトレンド | [ch07_seasonal_trend](notebooks/ch07_seasonal_trend/ch07_seasonal_trend.ipynb) | `statsmodels` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch07_seasonal_trend/ch07_seasonal_trend.ipynb) |
| 第 8 章　カウント・比率データ | [ch08_counts](notebooks/ch08_counts/ch08_counts.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch08_counts/ch08_counts.ipynb) |
| 第 9 章　リソース枯渇予測 | [ch09_forecast](notebooks/ch09_forecast/ch09_forecast.ipynb) | `statsmodels` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch09_forecast/ch09_forecast.ipynb) |
| 第 10 章　状態空間モデルとカルマンフィルタ | [ch10_kalman](notebooks/ch10_kalman/ch10_kalman.ipynb) | `statsmodels` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch10_kalman/ch10_kalman.ipynb) |
| 第 11 章　待ち行列理論 | [ch11_queueing](notebooks/ch11_queueing/ch11_queueing.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch11_queueing/ch11_queueing.ipynb) |
| 第 12 章　多変量・相関異常 | [ch12_multivariate](notebooks/ch12_multivariate/ch12_multivariate.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch12_multivariate/ch12_multivariate.ipynb) |
| 第 13 章　教師あり・半教師あり学習 | [ch13_supervised](notebooks/ch13_supervised/ch13_supervised.ipynb) | `lightgbm` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch13_supervised/ch13_supervised.ipynb) |
| 第 14 章　ディープラーニング | [ch14_deep](notebooks/ch14_deep/ch14_deep.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch14_deep/ch14_deep.ipynb) |
| 第 15 章　ログ異常検知 | [ch15_logs](notebooks/ch15_logs/ch15_logs.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch15_logs/ch15_logs.ipynb) |
| 補章 1　時系列モデル | [sup1_ts_models](notebooks/sup1_ts_models/sup1_ts_models.ipynb) | `statsmodels`、`prophet` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/sup1_ts_models/sup1_ts_models.ipynb) |
| 補章 2　機械学習・ディープラーニングの追加手法 | [sup2_ml_dl_extra](notebooks/sup2_ml_dl_extra/sup2_ml_dl_extra.ipynb) | `xgboost` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/sup2_ml_dl_extra/sup2_ml_dl_extra.ipynb) |
| 補章 3　系列とグラフのモデル | [sup3_seq_graph](notebooks/sup3_seq_graph/sup3_seq_graph.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/sup3_seq_graph/sup3_seq_graph.ipynb) |
| 補章 4　信頼性と数理モデル | [sup4_reliability_or](notebooks/sup4_reliability_or/sup4_reliability_or.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/sup4_reliability_or/sup4_reliability_or.ipynb) |
| 第 16 章　検知戦略レイヤー | [ch16_strategy](notebooks/ch16_strategy/ch16_strategy.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch16_strategy/ch16_strategy.ipynb) |
| 第 17 章　OR による閾値最適化 | [ch17_optimize](notebooks/ch17_optimize/ch17_optimize.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch17_optimize/ch17_optimize.ipynb) |
| 第 18 章　原因推定と影響範囲 | [ch18_rca](notebooks/ch18_rca/ch18_rca.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch18_rca/ch18_rca.ipynb) |
| 第 19 章　統合とバックテスト | [ch19_backtest](notebooks/ch19_backtest/ch19_backtest.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/ch19_backtest/ch19_backtest.ipynb) |
| 終章　本番への道 | [final_production](notebooks/final_production/final_production.ipynb) | | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/final_production/final_production.ipynb) |
| 付録 D　各監視コンポーネントとの接続 | [appD_connectors](notebooks/appD_connectors/appD_connectors.ipynb) | `requests`、`prometheus_client`、`kubernetes`、`pyyaml` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jundo414/aiops-anomaly-detection/blob/main/notebooks/appD_connectors/appD_connectors.ipynb) |

## 不具合の報告

コードの誤りや、本文と結果が一致しない点を見つけたら、[Issues](https://github.com/jundo414/aiops-anomaly-detection/issues) でお知らせください。

## ライセンス

[MIT License](LICENSE)
