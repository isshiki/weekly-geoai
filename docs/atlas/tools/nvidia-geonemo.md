---
title: NVIDIA GeoNeMo
category: tools
updated: 2026-12-02
---

# NVIDIA GeoNeMo

GeoNeMoは、衛星画像や地図データを扱うAIエージェントを開発するためのツールキットである。完成した一般向け地図アプリではなく、データの検索、モデルによる解析、結果の保存を組み合わせる開発基盤として読む。

## 観測画像から、根拠を残した回答へ

港の画像から船に似た画像を探す公式チュートリアルでは、参照画像を指定し、複数日の画像の特徴を検索する。エージェントは見つけた画像を根拠としてGeospatial Knowledge Base（GKB）に保存する。これは公式の例であり、あらゆる港での検出精度を保証する評価ではない。

| 要素 | 役割 |
| --- | --- |
| Skills | 解析ツールを使う手順をMCP経由で渡す |
| Knowledge | 場所・時刻・画像の特徴で検索し、根拠付きの発見を共有する |
| Tools | GPUを使う重い処理をジョブとして実行する |
| Agent designs | エージェントや結果確認用コンソールの参照実装を用意する |

### 観測と地図上の対象を結び付ける

Overtureは43億件の地物データをGeoNeMoで利用できるようにすると発表した。GERS IDは観測結果を同じ建物・道路・施設へ結び付ける手掛かりになる。ただし、外部データを最初に正しく対応付ける工程は必要である。

山火事の範囲と住宅・病院を重ねる説明は想定例。道路形状だけから現在の通行可否は分からず、通行止めや被害情報は別途必要になる。IDと出典があることを、現況の完全性や分析精度の保証としない。

## 導入条件と確認範囲

2026年12月2日確認のREADMEでは、入門チュートリアルにNVIDIA GPU、CUDA 13ドライバー、DockerとNVIDIA Container Toolkit、cuGeoリポジトリへの読み取り権限を求める。MCP、Pythonクライアント、REST APIを利用できるが、接続するだけで環境構築が不要になるわけではない。

リポジトリはApache 2.0。別途組み込むモデル・データ・第三者資材の条件も確認する。Atlasでは発表とREADMEを確認した段階で、導入・実行・GPU性能比較は行っていない。各社が利用を検討しているという発表を、実運用済みの成果と混同しない。

## 次に読む

- [GeoAIの全体像](../concepts/geoai-overview.md)：モデルによる認識と、エージェントによる操作を分ける。
- [地理空間エージェントの評価](../methods/geospatial-agent-evaluation.md)：回答だけでなくデータ・処理・成果物を確かめる。
- [Overture Mapsのスキーマ](../data/overture-schema.md)：地物IDと属性の構造を調べる。

## 出典

- [NVIDIA公式発表](https://blogs.nvidia.com/blog/geonemo-open-toolkit/)（2026-12-01公開、2026-12-02確認）
- [公式README](https://github.com/NVIDIA/GeoNeMo)（2026-12-02確認）
- [Overture公式発表](https://overturemaps.org/announcements/2026/overture-maps-foundation-brings-planetary-scale-trusted-geospatial-data-to-new-nvidia-geonemo-agentic-ai-toolkit/)（2026-12-01公開、2026-12-02確認）
