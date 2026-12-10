---
layout: default
title: ブラックフライデーの小売来訪分析
category: cases
updated: 2026-12-10
---

# ブラックフライデーの小売来訪分析

Foursquareが2025年の米国ブラックフライデーを対象に、店舗来訪の地域差を分析した事例である。総小売来訪量で上位25のDMA（市場エリア）を選び、通常の金曜日からの増加率で比較している。

## 比較方法

対象日は2025年11月28日で、比較基準は直前4回の金曜日（10月31日、11月7日・14日・21日）の平均来訪量である。

増加率は「対象日の来訪量 ÷ 比較基準の平均来訪量 − 1」を百分率で表したものとして読む。市場を選ぶ基準の総量と、順位に使う増加率を区別する。

| DMA | 基準の金曜日平均からの増加率 |
| --- | --- |
| Chicago | +57.77％ |
| Orlando | +55.56％ |
| Seattle-Tacoma | +12.51％ |

この比較は来訪動向を示すものであり、購入額や広告の因果効果を直接測ったものではない。発行元の市場分類ではHoustonが複数区分に登場し、区分の閾値と掲載市場にも整合しない箇所があるため、分類をそのまま再利用せず、数値表と比較方法を参照する。

Placer.aiの分析では、2025年の家電店は第4四半期の来訪の4.4％がブラックフライデー当日に集中した。一方、量販店や低価格店で最も来訪が多かったのは感謝祭前日の水曜。販促日を比較する際は業態と集計期間をそろえたい。 [What’s Ahead for Black Friday 2026?](https://www.placer.ai/anchor/articles/whats-ahead-for-black-friday-2026)（2026年11月5日確認）

## 通常日比・前年比・週末合計を分ける

2026年のPlacer.ai分析では、比較する期間によって増減の読み方が変わる。

| 対象 | 比較の基準 | 推計来訪の変化 |
| --- | --- | --- |
| 小売全体・11月27日 | 2026年1〜9月の日平均 | +35.3％ |
| 百貨店・11月27日 | 前年のブラックフライデー | −7.2％ |
| 百貨店・翌土曜 | 前年の対応する土曜 | +4.4％ |
| 百貨店・金〜日の3日間 | 前年の対応する週末 | −4.1％ |

土曜だけの回復を週末全体の成長と読み替えない。発行元は前年の中西部の大雪も比較に影響したと解釈しており、販促だけの因果効果を測った結果ではない。

Retail TouchPointsの11月30日記事では、当日の前年比をPassByは2.2％減、RetailNextは2.9％減、Sensormaticは4.2％減と報告する。これは調査会社別の推計で、2.2〜4.2％という単一調査の誤差幅ではない。対象店舗・計測方法をそろえずPlacer.aiと混ぜない。店舗への来訪、オンラインへのアクセス、売上も別の指標である。各社の元データは独立に検証していない。

## 月全体と特売週末で結論が変わる例

Placer.aiの2026年11月指数は、米国の屋外型・屋内型・アウトレット各100施設を対象にする。月間来訪の前年比は順に1.6％増、1.2％減、3.3％減だったが、ブラックフライデーの金〜日曜は5.4％増、4.2％増、2.5％増だった。

アウトレットの週末来訪は、同年1〜9月の通常週末平均と比べると107.9％増になる。「前年比2.5％増」と矛盾せず、比較の基準が違う。月間には前年より土曜が1日少ない影響もある。対象施設・曜日構成・比較期間をそろえ、来訪の増加を購入額の増加へ読み替えない。

## 関連項目

- [人流データの時間処理と集計定義](../methods/human-flow-time-processing.md)
- [人流データによるオフィス訪問指数](office-visitation-index.md)

## 出典

- [Foursquare：Top 25 DMAs for Black Friday Shopping: Matching Retail Strategy to Market Surges](https://foursquare.com/resources/blog/ad-tech/top-25-dmas-for-black-friday-shopping-matching-retail-strategy-to-market-surges/)（2026-09-15公開、2026-09-16確認）

- [What Black Friday Reveals About the 2026 Holiday Shopper](https://www.placer.ai/anchor/articles/what-black-friday-reveals-about-the-2026-holiday-shopper)（2026-12-07本文確認）

- [Black Friday 2026 Store Traffic Falls as Shoppers Chase Deeper Discounts, AI Shopping Grows](https://www.retailtouchpoints.com/news/black-friday-2026-store-traffic-falls-as-shoppers-chase-deeper-discounts-ai-shopping-grows/622267/)（2026-12-07本文確認）

- [2026年11月Mall Index](https://www.placer.ai/anchor/articles/placer-ai-november-2026-mall-index-a-mixed-month-with-a-black-friday-weekend-boost)（2026-12-10本文確認。実行・独立再現なし）
