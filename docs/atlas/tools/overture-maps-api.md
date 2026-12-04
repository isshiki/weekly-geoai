---
layout: default
title: Overture Maps API
category: tools
updated: 2026-12-04
---

# Overture Maps API

Overture Maps APIは、ThatAPICompanyがOvertureのデータをREST APIで検索できるようにした第三者サービスである。Overture Maps Foundationの公式APIではない。大量ファイルのSQL検索に入る前に、周辺施設などをアプリから照会したい場合の選択肢になる。

## 検索できる内容

Placesでは位置と半径、国、カテゴリ、ブランド、名称、営業状態などを指定する。元データに存在する場合は連絡先も取得できる。APIキーが必要で、公開デモキーには利用場所・検索方法の制約がある。

営業状態で絞ると、不明値のレコードは結果から外れる。「営業中として取得できた件数」と「実際に営業中の全店舗数」は一致するとは限らない。

## データとサービスの条件を分ける

| 確認対象 | 確認すること |
| --- | --- |
| 元データ | Overtureの収録版、属性、ライセンスと出典表示 |
| ホスト版 | APIキー、利用上限、継続利用条件。概要は試用・探索向けと説明する |
| 自前運用 | 公開コードとGCP・BigQuery向けの配置手順、実行費用と保守 |

公開データであることは、第三者APIの無制限利用や継続提供を意味しない。2026年10月14日に資料を確認したもので、新規公開日を特定したニュースではない。API実行や課金条件の全件検証は行っていない。

## 店舗の営業時間を補完する

2026年11月27日の提供元発表では、All The Placesが企業サイトから収集するCC0データを使い、約180万件に`ext_opening_hours`を追加した。Overture公式配布データの新属性ではなく、この第三者APIによる拡張である。店舗レコードとGERS IDの対応を毎月更新し、OSMの`opening_hours`形式で返す。

46%という割合の分母は世界のブランド情報付きPOIで、全POIではない。国別表は営業中・confidence 0.5以上を対象とし、日本は84,940件、対象POIの3.0%と報告する。主にチェーン店をカバーし、個人店の多くは未収録である。

対応付けには元レコード、同じ場所の電話番号、近距離での名称一致などを使う。提供元は、ATMに銀行支店の営業時間を付ける誤りを避けるため、緩い名称照合を取りやめ、1レコードを複数施設に配らないと説明する。単に近い施設へ情報を足せばよいわけではない。[店舗データの名寄せ](../methods/poi-record-linkage.md)と同様、誤結合と未結合の両方を考える。

営業時間がない場合は「不明」であり、閉店ではない。祝日・臨時休業の網羅性や企業サイトの正確性は保証されず、現在営業中かの判定には現地時間も必要になる。発表時点で「今開いている店」だけを検索するAPIフィルターはなく、利用側で判定する。無料・デモを含む全プランで使えるが通常の利用上限は残る。`includes`で返す項目を絞る場合は、この拡張項目も指定する。

[提供元の営業時間追加記事](https://www.overturemapsapi.com/blog/2026/11/27/opening-hours-on-overture-places)を2026-12-01に確認。API呼び出し、照合精度、日本の個別店舗の営業時間は未検証。

## 別提供者のAPIを混同しない

API.marketのayatskovによる周辺施設APIもOvertureを使うが、このページのThatAPICompanyによるサービスやOverture公式配布とは別である。API名が似ていても、提供者・収録時点・追加属性・料金条件をそれぞれ確認する。

2026年11月30日のAPI.market記事は最大10kmの検索、カテゴリの部分一致、総件数と最大5,000件の取得上限を説明する。`cafe`と`coffee_shop`のような分類名の違いでも結果が変わる。無料試用は7日・200回という案内で、月次無料枠とは異なる。他社サービスの営業時間補完などがこのAPIにもあるとは推測しない。API呼び出しと現行料金画面は未検証。


## 次に読む

- [OpenPOI API](openpoi-api.md)：別の提供者によるPOI API。収録データと利用条件を区別する。
- [Overtureのデータスキーマ](../data/overture-schema.md)：元データの属性と版を確認する。

## 出典

- [提供者・ホスト版と自前運用の説明](https://www.overturemapsapi.com/docs/intro)（2026-10-14確認）

- [Overture Places API — Query POIs by Category, Brand, Country & Location](https://www.overturemapsapi.com/docs/api-endpoints/places)（2026-10-14確認）

- [API.marketの周辺施設API紹介](https://api.market/blog/ayatskov/apihub/nearby-places-api-overture-maps-lat-lon)（2026-12-04本文確認。操作・再現実験は未実施）
