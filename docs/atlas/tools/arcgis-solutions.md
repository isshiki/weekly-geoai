---
layout: default
title: ArcGIS Solutions
category: tools
updated: 2026-12-06
---

# ArcGIS Solutions

ArcGIS Solutionsは、業種・業務の目的に合わせたArcGISの構成を提供する。個々の解析機能に加え、業務の入力・管理・共有までを組み合わせる。

## 2026年9月版の新規構成

9月29日の発表では次の5種類を追加した。

| 構成 | 目的 |
| --- | --- |
| Beach Analysis | 防衛機関向けの海岸特性分析と地理空間情報の共有 |
| Electric Joint Use Permitting | 電柱への設備取り付け申請・許可と状況管理 |
| Market Planning and Development | 顧客・競合・人口統計・市況による拠点分析 |
| Solar Panel Inspections | 太陽光パネル点検の範囲・担当・結果の管理 |
| Virtual Damage Reporting | 災害後の画像とGeoAIによる遠隔被害評価・推計の共有 |

通信網や犯罪分析などの既存構成にも改良を加えた。また、Electric Joint Useなど5構成はMature段階へ移行し、ヘルプはArchived helpで参照する。新しいElectric Joint Use Permittingと、Matureへ移ったElectric Joint Useを混同しない。利用環境・必要な製品構成と評価精度は個別に確認する。

## パネル単位で現場点検を共有する

Solar Panel Inspectionsは、太陽光施設の点検区域・担当・進捗を管理し、地図上で選んだパネルに状態、不具合、写真を結び付ける業務構成である。2026年10月8日の解説は、9月に発表済みの構成の使い方を詳しく紹介する。

似た設備が多数並ぶ現場では、指摘内容だけでなく「どの設備か」を共有することが重要になる。記録の蓄積を繰り返す問題の把握や保守の優先順位付けへつなぐ。この記事はAIによる故障の自動検出や発電量改善の実測を示すものではない。導入には必要なArcGIS製品・利用権限と設備データの準備を確認する。

## 設備台帳と過去画像を突き合わせる

Electric Joint Use Permittingは、電柱に通信線などを取り付ける共架の申請や設備台帳を扱う。Esriの2026年12月4日の解説では、Experience Builderの画像ビューアーにMapillaryの街路画像を加え、台帳と現地の見え方を同じ画面で確かめる方法を紹介した。

利用するLiving AtlasのMapillaryレイヤーはベータ版である。過去画像は、台帳にない設備がいつ頃から写っていたかを絞る手がかりになる。ただし、撮影日の間に起きたことや、写っていない側は分からない。画像の地域的な偏り・撮影日・遮蔽物を確認し、無許可設備の自動検出や設置日時の確定とは区別する。公式の構成例を確認したもので、実環境での操作は未検証。

## 出典

- [確認した原文](https://www.esri.com/arcgis-blog/products/arcgis-solutions/announcements/whats-new-in-arcgis-solutions-september-2026-release)（2026-09-30確認）

- [Solar Panel Inspectionsの現場点検](https://www.esri.com/arcgis-blog/products/arcgis-solutions/field-mobility/bring-field-discoveries-into-view-with-the-solar-panel-inspections-solution)（2026-10-09確認）

- [Gain better visibility into joint use with Electric Joint Use Permitting and Mapillary](https://www.esri.com/arcgis-blog/products/arcgis-solutions/electric-gas/extend-electric-joint-use-permitting-with-mapillary)（2026-12-07本文確認）
