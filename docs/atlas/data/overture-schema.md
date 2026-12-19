---
layout: default
title: Overtureのデータスキーマ
category: data
updated: 2026-12-18
---

# Overtureのデータスキーマ

Overtureのスキーマは、地物の属性と制約を定義する。v2ではPythonのPydanticモデルを正本とし、データ検証と文書生成を共通の定義から行う。

## v2での構成

| 要素 | 役割 |
| --- | --- |
| `overture-schema` | 6テーマとツールをまとめて導入するパッケージ |
| Pydanticモデル | 型・制約の定義、属性の参照、データ検証 |
| 生成物 | JSON Schema、PySpark検証式、参照文書 |

GeoJSONとGeoParquetを扱うモデルであり、他形式への拡張可能性も説明されている。JSON Schema自体が廃止されるわけではない。

## 日本のデータとつなぐときに確認すること

[財団の加盟発表](https://overturemaps.org/announcements/2026/overture-maps-foundation-welcomes-new-members-introduces-new-model-for-industry-collaboration/)と[運営方針](https://overturemaps.org/blog/2026/four-years-in-building-overture-for-the-long-run/)では、地図データの無料公開を続け、共通ID（GERS）の拡張などに会員が協力する。日本からは青山学院大学、ジオテクノロジーズ、Pacific Spatial Solutionsが初めて参加した。

[ジオテクノロジーズ](https://geot.jp/info-20261215/)は日本地図との連携を検証する方針を示し、[Pacific Spatial Solutions](https://note.com/pacificspatial/n/nc4dcb221a576)は日本の住所や地名の扱いを論点に挙げた。手元の住所録との照合には、使う版の対象地域で住所表記とIDの対応を確かめる。加盟だけで各社のデータの収録状況は判断できない（2026-12-16各社と財団の本文確認）。

## 移行時の区別

2026年9月16日の記事は、約2週間前に公開したv2.0.0を説明している。記事公開日をリリース日として扱わない。YAML版の削除は2026年12月の予定で、追加フィールドを標準化するschema extensionsは次の目標である。

## データ・説明・検証の食い違いを減らす

データ本体、公開ポータル、別紙のデータ辞書をそれぞれ編集すると、列名や許容値の説明がずれる。2026年10月6日の公式解説は、型・許容値・説明・条件付き必須項目を共通モデルに置き、JSON Schema、Markdown文書、Python／CLI検証、PySparkの検査をそこから生成する設計を示す。

Pythonで実行できる独自の検証関数を書くだけでは、そのルールを文書や別の実行環境へ引き継げない。複数の出力で利用する制約は、生成側が読める形で定義する必要がある。共通化は定義の不一致を減らす方法であり、実世界でのデータの正確さまで保証するものではない。

## AIで仕様を移す場合の確認

同記事の著者は、AIに仕様を直接転記させると、許容値の脱落や根拠のない制約追加が起きたと報告する。固定した元資料を読み込んでモデルを生成する処理をAIに作らせ、再生成と差分比較で検査する方法を勧めている。生成処理自体の誤りも点検する。実装手順は出典へ案内し、ここでは仕様の正本と確認可能性を判断基準として扱う。

## 検証ライブラリの更新で確認すること

スキーマライブラリの版、月次データのリリース日、GeoParquetの形式バージョンは別々に管理する。2026年12月3日UTC公開の2.1.0では、PySparkのbboxの順序が`xmin, ymin, xmax, ymax`へ修正された。従来の順序を前提に位置番号で値を読むコードは見直す。

行政区のsubtypeに応じてadmin_levelを必須とする制約は、JSON Schemaに既にあったものをPydantic・CLIでも検査するようになった。新しい検証で失敗する場合は、実データの変更なのか、従来見逃していた制約違反なのかを切り分ける。

### 範囲検索のコードを別の配布版で使うとき

[2026年12月16日配布版](https://docs.overturemaps.org/blog/2026/12/16/release-notes/)から全テーマで、地物を囲む長方形の座標 `bbox` の順序が `xmin, xmax, ymin, ymax` から `xmin, ymin, xmax, ymax` に変わった。項目名と値は変わらない。例えば西端と東端を取り出すとき、先頭の2項目を使うと新版では西端と南端になる。`xmin` と `xmax` を名前で指定し、既知の地点が範囲内に残るか確認する。

## 出典

- [The Overture Schema Is a Library Now](https://docs.overturemaps.org/blog/2026/09/16/schema-v2/)（2026-09-17確認）

- [One Model to Generate Them All](https://docs.overturemaps.org/blog/2026/10/06/cng-workshop/)（2026-10-07確認）

- [Overture Schema v2.1.0公式リリース](https://github.com/OvertureMaps/schema/releases/tag/overture-schema-v2.1.0)（2026-12-04本文確認。操作・再現実験は未実施）
