---
layout: default
title: Portolan
category: data
updated: 2026-12-02
---

# Portolan

Portolanは、地理空間データを人とAIエージェントの双方が発見・理解・直接利用できるようにする、オープンソースのカタログ仕様とツール群である。独自の地理ファイル形式や集中型プラットフォームではなく、既存のクラウドネイティブ形式、STACメタデータ、文書を組み合わせる。

## データ公開の構成

2026年9月2日の公式紹介では、ベクターにGeoParquetとPMTiles、ラスターにCOGを用い、ZarrとCOPCは今後の対応予定としている。対応範囲は採用する仕様バージョンで確認する。データはSTACの `catalog.json` または `collection.json` で記述し、人向けの `README.md` とAIエージェント向けの `AGENTS.md` を添える。

```text
catalog.json     機械が読む構造化メタデータ
README.md        人が読む説明
AGENTS.md        エージェントが読む利用上の手引き
collection/
  collection.json
  README.md
  AGENTS.md
  data.parquet
  data.pmtiles
```

`AGENTS.md` には、推奨するクエリ、座標参照系、既知の制限、ライセンスなど、データを正しく使うための文脈を記述できる。構造化メタデータだけでは表しにくい運用知識を利用者へ渡す役割がある。

## 公開品質としての要件

Portolanはファイルの種類だけでなく、ネットワーク越しに部分読み込みできる状態までを公開品質として扱う。

- GeoParquetは行を空間的に並べ、row groupごとの空間統計を持たせる。1つのrow groupは150,000行以下とする。
- PMTilesを表示用に提供する場合は、独立したMapLibre Style JSONもカタログへ登録する。
- COGは内部overviewと各バンドの最小、最大、平均、標準偏差をファイル内に持たせる。
- 配信サーバーはHTTP Range Requestを受け、`206 Partial Content`、`Accept-Ranges: bytes`、正確な `Content-Length` を返す。
- ブラウザから直接読めるよう、CORSで `GET`、`HEAD`、`Range` などを許可し、`Content-Range` や `ETag` など必要なレスポンスヘッダーを公開する。

仕様への準拠はメタデータ上の宣言だけでは確定せず、構造、メタデータ、データ本体、配信条件をバリデーターで検査して判断する。

## 分散した公開と発見

データは出版者が選んだS3互換ストレージに置き、QGIS、ArcGIS、Pythonなどの利用側ツールが直接読む。Portolan専用APIやサーバーは必要ない。保存場所、クラウド事業者、処理エンジンを分離でき、データ自体は出版者の管理下に残る。

中央のPortolan Registryはデータ本体を集約せず、独立して公開されたカタログを検索可能にする。2026年9月1日の確認記録では20カタログが登録されていた。一部はボランティアが管理する非公式ミラーであり、収録数と公式性は個別に確認する。

## 仕様とツール

- `portolan-spec`: カタログ構造と要件を定める仕様
- `rashid`: 仕様への適合を検証するバリデーター
- `portolan-cli`: カタログの作成・確認・公開を支援するCLI
- `portolan-registry`: 公開カタログの索引
- `portolan-skills`: カタログを作成・利用するエージェント向けスキル

仕様は2026年9月時点で1.0未満であり、要件は変更され得る。カタログは特定のサービスが終了しても標準形式のファイルとして利用できるが、導入時には宣言されたPortolan仕様バージョンとバリデーターの結果を確認する。

## 作成から利用まで

公式紹介では、CLIが取り込み、形式変換、メタデータ管理、公開を担い、rashidが仕様への適合を検査する。エージェント向けスキルはこれらの工程を組み合わせる。

2026年9月14日のQiita記事は、架空の公園を使って変換・検証・Browserでの閲覧を試している。GeoParquetを分析用、PMTilesを表示用に分け、検索には名前・説明・キーワードなどの整備と利用側ツールが必要であると説明する。静的ファイルを置くだけで任意の日本語検索が完成するわけではない。

## QGISからカタログを作成する

Kohei Haraの「Portolan Catalog Builder for QGIS」は、QGISに読み込んだ2Dベクターレイヤーから静的カタログをGUIで作るプラグインである。GeoParquet、STACメタデータ、README、AGENTS.mdを出力し、PMTilesとMapLibreスタイルは任意で追加する。

全地物、選択地物、指定範囲と交差する地物、範囲で切り抜いた地物を選べる。未保存の編集、フィルター、結合、計算属性も反映する。公開列と属性の説明を指定できるため、データと利用文脈を一緒に整える入口となる。

| 段階 | 確認範囲 |
| --- | --- |
| QGIS内の基本チェック | 出力件数、属性・形状とスナップショットの照合、JSON、ローカル参照先など |
| 別環境での詳細検証 | rashidによるPortolan適合性など。プラグイン内では未実施と表示 |
| 公開後の配信確認 | 公開URLのCORS・HTTP Rangeなど。ローカル検証では確認できない |

2026年9月27日確認時点でREADMEは0.2.0を案内するが、変更履歴ではUnreleased表記であり、正式な公開日は確認していない。公式QGISプラグインリポジトリでは未承認で、初期動作確認環境はWindows x64／QGIS 3.44.13である。GeoParquet対応GDALとPyArrowが必要で、Z/M・曲線・混在型・日付変更線を横断するデータなどは対象外。ラスターやクラウドへのアップロードも現段階の対象外である。

## 既存GISを使い続けながら配信を移す

CARTOのSourcesは、ArcGISのサービス、PostGIS、CKAN等からPortolanカタログへデータを同期する。SDI ServeはそのカタログをEsri GeoServices REST、OGC API、STAC APIで公開する。利用者が使うArcGISやQGISを一斉に変更せず、保存・配信の仕組みを段階的に移す構成である。

Portolanのオープンなカタログ仕様と、CARTOが提供する同期・配信サービスは別のもの。Portolan形式で置いたファイルだけで、これらのAPIが自動的に提供されるわけではない。

公式記事のフィンランド等高線の例は12.4GB・約520万本を対象とし、形状を返さない標高条件の問い合わせで標高列3.9MBを読んだ。初回9秒、キャッシュ後1秒未満という提供元の測定であり、全形状の転送や描画を同じ速度で行えるという意味ではない。Atlasでは再測定していない。

## 関連項目

- [geoparquet-io](../tools/geoparquet-io.md)
- [知識グラフとLLMエージェントによる地理空間データ探索](../methods/intelligent-geospatial-data-discovery.md)

## 出典

- [Introducing Portolan（CNG公式）](https://cloudnativegeo.org/blog/2026/09/introducing-portolan/)（2026-09-02公開、2026-09-15確認）
- [PortolanでAI-Readyな地理空間情報カタログを作ってみた](https://qiita.com/nokonoko_1203/items/614f699efd768cdaf3a6)（2026-09-14公開、2026-09-15確認）

- [Portolan公式サイト](https://www.portolan-sdi.org/)（2026-09-08確認）
- [Portolan specification](https://github.com/portolan-sdi/portolan-spec)（2026-09-08確認）
- [Portolan Specification — Core](https://github.com/portolan-sdi/portolan-spec/blob/main/specs/portolan/core.md)（2026-09-09確認）
- [Portolan Specification — Formats](https://github.com/portolan-sdi/portolan-spec/blob/main/specs/portolan/formats.md)（2026-09-09確認）
- [Portolan Registry](https://www.portolan-sdi.org/registry)（2026-09-08確認）
- [【GeoAI】第16回：「地図データを配る」時代の終わり—AIが直接読める空間インフラ「Portolan」とは](https://note.com/pacificspatial/n/nf8466fae24dd)（2026-09-08確認）
- [Portolanとは何か ― GeoParquet・PMTiles・COG・STACで考えるサーバーレスな地理空間データ基盤](https://qiita.com/rino_yume/items/9b0ff6dfa6d7ad5f3f83)（2026-09-09確認）

- [Portolan Catalog Builder README](https://github.com/hrko9gis/portolan-catalog-builder/blob/main/README.md)（2026-09-27確認）
- [日本語利用手順](https://github.com/hrko9gis/portolan-catalog-builder/blob/main/docs/user-guide-ja.md)（2026-09-27確認）
- [変更履歴](https://github.com/hrko9gis/portolan-catalog-builder/blob/main/CHANGELOG.md)（2026-09-27確認）

- [CARTO：Stop exporting. Start serving.](https://carto.com/blog/stop-exporting-start-serving/)（2026-12-02本文確認）
