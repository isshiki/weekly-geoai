---
layout: default
title: Google Places Insights
category: tools
updated: 2026-12-21
---

# Google Places Insights

Google Places Insightsは、Google Maps Platformの場所データを集計し、地域内の施設数や構成を分析するためのデータセットと関数群である。個別店舗の検索だけでなく、地域やH3セルを単位としたPOIの集計に使う。

## 2026年9月の更新

2026年9月2日のリリースでは、月次の履歴スナップショットが一般提供になった。2024年1月まで遡って分析でき、履歴テーブルには評価と評価件数も加わった。

`PLACES_COUNT_CHANGE` は、2つの月次スナップショットを1回のクエリで比較し、条件に合う施設数の変化を返す。開店・閉店を直接表す個別イベントではなく、指定した条件に一致する集計件数の差として読む必要がある。

既存の集計関数にも、次のようなフィルターが追加された。

- スナップショットの日付
- 通常営業時間
- EV充電器の台数、充電速度、コネクター種別

対象は `PLACES_COUNT_PER_H3`、`PLACES_COUNT_V2`、`PLACES_COUNT_PER_TYPE_V2` である。H3集計を使うと、行政区域に依存しない一定の空間単位で地域差や時系列変化を比較できる。

## サンプルと契約の範囲

BigQuery上で利用するデータセットで、東京を含む主要都市のサンプルがある。サンプルは都市自体が対象で、周辺都市圏を含まない。完全版は購入が必要で、国ごとに登録する。実際の検索範囲がサンプルに入るか確認し、オープンデータの自由な取得・再配布と同一視しない。

## 結果がないことと0件を分ける

| 方法 | 用途 | 結果を返す条件 |
| --- | --- | --- |
| 直接SQL | 自社データとの結合、平均・合計などの柔軟な集計 | 5件未満の集計結果は除外される |
| Places Count関数 | 件数とプレイスIDの取得 | 最小検索面積1,600㎡の条件を満たせば0件も返す |

直接SQLで行が返らなくても、その地域に施設がないとは判断できない。少数件・0件の確認には関数を使う。返されたプレイスIDはPlaces APIなどによる個別情報の取得に使える。ここでは公式仕様を確認し、サンプル取得やクエリの実行は行っていない。

## 利用時の注意

施設数の変化には、実世界の開店・閉店だけでなく、データの追加、修正、カテゴリー変更、検索条件の違いが含まれ得る。月ごとの増減を事業活動の変化と解釈する前に、対象カテゴリー、境界、フィルター、スナップショット日を固定する。

## 件数とプレイスIDの出力範囲

2026-10-30に概要文書を確認。PLACES_COUNT_PER_H3・PLACES_COUNT_V2・PLACES_COUNT_PER_TYPE_V2は、結果の1行につき最大250件のプレイスIDを返す。件数が250件を超える場合、このID配列を対象地域の全店舗一覧として扱わない。旧PLACES_COUNTは同じID出力の対象ではない。

直接SQLはプレイスIDを返さず、0〜4件の集計行も除外する。関数による正確な件数の取得と、全POIレコードの自由な抽出は別である。ここでの確認日は新機能の公開日を意味しない。

## 会話から集計条件を確かめる

GoogleのGeospatial Analytics Playgroundは、ロンドンのカフェが集中する場所をH3の区画ごとに探す例を紹介している。回答には実行用のBigQuery SQLが付く。対象地域、施設の条件、集計区画を読み、必要ならColab Enterpriseで条件を変えて結果を比べられる。 [Google公式の機能紹介](https://mapsplatform.google.com/resources/blog/meet-the-geospatial-analytics-playground-explore-maps-insights-with-ai/)（2026-11-12確認）。

### 「混んでいる」をどう測るか

配送担当者が「渋滞がひどい道はどこ？」と聞いたとする。空いているときの何倍かかるかを知りたい場合と、到着時刻を読みづらい道を知りたい場合では、調べる指標が変わる。前者は実際の所要時間と渋滞のないときの所要時間を比べる。後者では、例えば所要時間を短い順に並べたときの80パーセンタイル（全体の8割がこの時間以内に到着する値）を中央値で割る。

GoogleのPlaygroundでは、店舗・道路・街路画像を別々のAIエージェントが担当する。分野ごとに分析手順を `SKILL.md` に記し、検索する資料やSQL例も分けている。道路の担当は地名から範囲を定め、質問に合う指標を選ぶ。地図を読むときは、次のように色や印が何を表すかを確かめよう。

| 質問 | 地図上の表示 | 確かめること |
| --- | --- | --- |
| カフェが集まるのはどこ？ | 六角形の区画（H3）を色分け | 店の分類と区画の大きさ |
| 遅れが大きいのはどの道？ | 道路に沿って線を色分け | 対象時間帯と遅れの基準 |
| 傾いて見える電柱はどこ？ | 画像付きのピン | [判定の根拠となった街路画像](../methods/imagery-to-gis.md) |

## 関連項目

- [H3](h3.md)
- [Foursquare Placesへのパートナーデータ取り込み](../data/foursquare-partner-places.md)

## 出典

- [Google Cloud：BigQueryとADKを使ったPlaygroundの実装](https://cloud.google.com/blog/products/data-analytics/build-geospatial-ai-agents-with-adk-skills-on-google-cloud)（2026-12-15公開、12月21日本文確認。実行未検証）

- [Places Insights release notes](https://developers.google.com/maps/documentation/placesinsights/release-notes)（2026-09-07確認）

- [Google：データとクエリの仕様](https://developers.google.com/maps/documentation/placesinsights/about-data?hl=ja)（2026-10-17確認。ページ更新日2026-10-16 UTC）

- [Google：Places Insights概要](https://developers.google.com/maps/documentation/placesinsights/overview?hl=ja)（2026-10-30確認）
