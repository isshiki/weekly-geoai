---
layout: default
title: Google Maps Experience agent tools
category: tools
updated: 2026-12-08
---

# Google Maps Experience agent tools

Maps Experience agent toolsは、AIアプリからGoogle Mapsの施設・経路・環境情報を取得するためのMCP／RESTサービスである。例えば旅行相談のAIに、ホテル周辺の薬局や営業時間を尋ねる機能を組み込める。完成済みの一般向け地図アプリとは異なり、アプリ側の接続設定が必要になる。

## 取得する情報と画面への表示を分ける

2026年12月3日の公式発表で一般提供となった。Essentialsは旧Maps Grounding Liteに相当する。回答を地図やカードとして見せる[Maps Agentic UI Toolkit](google-maps-agentic-ui.md)は別の役割で、同発表時点では実験版である。

| 階層 | 主な取得範囲 |
| --- | --- |
| Essentials | 最大5施設、基本的な経路、天気・大気質 |
| Pro | 最大10施設、レビュー由来の雰囲気や混雑、交通を反映した到着予測、経路沿いの施設、花粉予報 |

同じ接続先で、呼び出しごとに階層を選べる。情報を取得する機能と、回答を表示するUI、最終的に判断するAIを分けて考えると、必要な機能を選びやすい。

## 試す前に確認すること

試作用のMaps Demo Keyは、クレジットカードやGoogle Cloudプロジェクトの設定なしで取得できると案内される。これは試作の入口についての説明で、本番利用が無制限・無料になるという意味ではない。利用する階層、料金、表示・保存などの条件は導入時の公式資料で確認する。

発表はExpediaのホテル案内AIで、具体的な施設名・営業時間・徒歩や車での距離を返す例を紹介する。情報の取得に対応することと、任意の商圏分析や空間集計を実行できることは別である。本ページは公式発表の確認であり、APIの実行や地域ごとの提供範囲、料金の試算は未検証。

## 店舗情報をAIが参照する入口

SEOchatの続報は、Google Mapsの店舗情報が外部AIの回答にも使われる点に注目する。営業時間や施設情報を更新しておく意味が、地図アプリ内の検索だけでなくAIによる案内にも広がる、という見方である。掲載情報の更新がAIの推薦順位や集客を保証するわけではなく、記事はSEO媒体による解説として読む。一般提供の発表自体は12月3日の既報である。

## 出典

- [Google Maps Platform：Introducing Maps Experience agent tools](https://mapsplatform.google.com/resources/blog/introducing-maps-experience-agent-tools-build-ai-experiences-with-real-world-context/)（2026-12-03公開、2026-12-07本文確認）
- [Google Maps data now feeds other companies' AI agents](https://seochat.com/news/google-maps-agent-tools-business-data)（2026-12-08本文確認。新規追記の範囲のみ、実行検証なし）
