---
layout: default
title: 知識マップ
updated: 2026-11-13
---

# GeoAIアトラス 知識マップ

やりたいことから読む順序を選ぶか、分類から個別の項目を探せる。初めて読む場合は[初めてのGeoAI](guides/getting-started.md)から始める。

## 目的から探す { #by-purpose }

| 知りたいこと | 最初に読むページ |
| --- | --- |
| 次の店を開くなら、駅前と住宅街のどちらを詳しく調べるか | [二つの候補地を同じ条件で比べる](cases/retail-site-selection.md#first-comparison) |
| 引っ越し先からスーパーや公園へ歩いて行けるか | [出発点を変えて徒歩時間を見比べる](tools/kokokara-nanpun.md) |
| 配送の遅れや、点検が必要な施設を地図で把握したい | [仕事の困りごとからGISを使う](guides/gis-for-work.md) |
| 地図の集計をAIに頼んだら、答えのどこを確かめればよいか | [データ・手順・結果を順に確認する](methods/geospatial-agent-evaluation.md) |

基礎から順に学ぶ場合は、[初めてのGeoAIの学習ルート](guides/getting-started.md#learning-routes)へ。使いたい道具が決まっている場合は、[ライブラリの更新履歴](#library-history)や[分類別の一覧](#by-category)から直接探せる。

[住所を整えて地図に載せる](guides/address-to-map.md)：住所正規化・座標付与・結果確認を順に進める。
[統計を地図で伝える](guides/statistical-maps.md)：総数・密度・移動に合う地図を選び、色分けの読み違いを防ぐ。

### 用途を決めて調べる

| 目的 | 読む順序 |
| --- | --- |
| 保存形式と配信方法を選ぶ | [CNGの形式比較](concepts/cloud-native-geospatial.md#choose-format) → [部分取得の条件](concepts/cloud-native-geospatial.md#partial-reads) → [Web配信例](methods/national-grid-web-delivery.md) |
| 集計や予測の結果を確かめる | [空間結合](methods/spatial-join-and-aggregation.md) → [予測・説明・因果](concepts/geographic-model-reasoning.md) → [検証と適用範囲](methods/spatial-analysis-validation.md) |
| 店舗・施設のデータを分析する | [POIの案内](guides/poi-workflow.md) → [データ比較](data/poi-open-data-comparison.md) → [取得の網羅性](methods/poi-retrieval-coverage.md) |
| 人の動きを分析する | [種類](data/human-flow-data-types.md) → [品質](data/human-flow-data-quality.md) → [集計](methods/human-flow-time-processing.md) → [プライバシー](methods/location-data-privacy.md) |
| 地図を作り、公開する | [座標系](concepts/coordinate-reference-systems.md) → [Felt](tools/felt.md)／[MapLibre](tools/maplibre-gl-js.md)／[OpenLayers](tools/openlayers.md) → [Web配信](methods/national-grid-web-delivery.md) |
| 防災・地形データを使う | [再利用条件](data/hazard-data-reuse.md) → [メッシュ集計](methods/polygon-mesh-aggregation.md) → [地形のスケール](methods/terrain-scale.md) |

類似地域検索と予測の違いは[埋め込みの具体例](methods/spatial-embeddings.md#search-vs-prediction)、AI手法の選択は[入力・出力の比較表](concepts/geoai-overview.md#choose-method)を参照する。

## ライブラリ・ツールの更新を追う { #library-history }

「今できること」と「どの版で変わったか」を各ページで確認できる。重要な変更の選集であり、全リリースを網羅するものではない。未調査の期間と確認日は各ページに示す。

| 対象 | 更新履歴と主な役割 |
| --- | --- |
| DuckDB | [SQL・Spatial拡張の変化](tools/duckdb.md#release-history) |
| Polars | [Python版のデータ入出力の変化](tools/polars.md#release-history) |
| MapLibre GL JS | [Web地図描画の変化](tools/maplibre-gl-js.md#release-history) |
| GeoLibre | [GISアプリ・分析操作の変化](tools/geolibre.md#release-history) |
| GeoPandas | [属性と図形を使う分析基盤の変化](tools/geopandas.md#release-history) |
| Shapely | [図形演算・境界検証の変化](tools/shapely.md#release-history) |
| PostGIS | [データベースの空間処理の変化](tools/postgis.md#release-history) |

## 分類から探す { #by-category }

[概念](#concepts) / [手法](#methods) / [データ](#data) / [ツール](#tools) / [事例](#cases)

ツールには、画面で操作するサービスと、コードに組み込むライブラリがある。小分類は主な使い道で整理している。個別ページで必要な準備と利用条件を確認する。

## 概念 { #concepts }

### 位置情報の活用とAI

- [GeoAIの全体像](concepts/geoai-overview.md)
- [ロケーションインテリジェンス](concepts/location-intelligence.md)
- [Location AI](concepts/location-ai.md)
- [地理空間モデルの予測と地理的理解](concepts/geographic-model-reasoning.md)

- [メッシュと地域の区切り方](concepts/spatial-grids.md)
- [MAUP：集計範囲で結果が変わる問題](concepts/maup.md)
- [UGCoP：実際に関わる場所と時間を捉える](concepts/ugcop.md)

### 座標参照系と地図投影法

- [選び方と分類](concepts/map-projections.md)
- [座標参照系（CRS）との関係](concepts/coordinate-reference-systems.md)
- [メルカトル図法](concepts/mercator-projection.md)
- [イコールアース図法](concepts/equal-earth-projection.md)

### データ基盤と3D空間

- [ベクターとラスター：データの表し方](concepts/vector-raster-data.md)

- [GeoAIの標準化と実務での採用](concepts/geoai-standards-and-adoption.md)
- [Cloud Native Geospatial](concepts/cloud-native-geospatial.md)
- [リアリティーマッピングとデジタルツイン](concepts/reality-mapping-and-digital-twins.md)

## 手法 { #methods }

### 分析の基礎と検証

- [空間結合と集計の基本](methods/spatial-join-and-aggregation.md)
- [分析結果の検証と適用範囲](methods/spatial-analysis-validation.md)
- [地理空間AIエージェントの評価](methods/geospatial-agent-evaluation.md)

### AIによる分析と位置推定

- [地図探索エージェントの記憶と空間推論](methods/map-agent-memory.md)
- [次の訪問地点予測：空間特徴・時系列・LLM](methods/spatial-agent-mobility-prediction.md)
- [空間分析への埋め込みの組み込み](methods/spatial-embeddings.md)
- [店舗画像によるPOIローカライゼーション](methods/storefront-poi-localization.md)

### データの検索・取得とサービス選定

- [空間索引の選択と評価条件](methods/spatial-index-selection.md)
- [POI検索の取得効率と網羅性](methods/poi-retrieval-coverage.md)
- [位置情報PaaSの選び方と相互運用性](methods/location-paas-selection.md)

### AI向けのデータ探索と開発

- [知識グラフとLLMエージェントによる地理空間データ探索](methods/intelligent-geospatial-data-discovery.md)
- [GISデータセットカタログ](methods/gis-dataset-catalog-for-agents.md)
- [AIが扱いやすい地理空間開発環境](methods/ai-ready-geospatial-development.md)

### 人流の集計とプライバシー

- [人流データの時間処理と集計定義](methods/human-flow-time-processing.md)
- [位置情報とアンケートを組み合わせる](methods/location-linked-surveys.md)
- [位置情報データのプライバシー保護](methods/location-data-privacy.md)

### 空間集計・地形と主題図

- [ポリゴンのメッシュ集計と被覆率](methods/polygon-mesh-aggregation.md)
- [標高タイルによる地形指標と測定スケール](methods/terrain-scale.md)
- [地域別最多カテゴリ地図の読み方](methods/regional-winner-maps.md)

### データ作成・変換と現地調査

- [画像からGIS情報を作る解析と検証](methods/imagery-to-gis.md)
- [店舗データの名寄せ](methods/poi-record-linkage.md)
- [CADからGeoPackageへの変換と検証](methods/cad-to-geopackage.md)
- [街歩きによるバリア情報マッピング](methods/barrier-information-mapping.md)
- [手描き地図の座標校正と表示](methods/illustrated-map-coordinates.md)

### モニタリングと継続運用

- [農業統計・圃場・衛星データを統合する米作モニタリング](methods/california-rice-monitoring.md)
- [全国メッシュデータのWeb配信](methods/national-grid-web-delivery.md)
- [外部地図サービスの廃止と依存関係の点検](methods/map-service-lifecycle.md)
- [移動する地物のリアルタイム描画](methods/realtime-map-rendering.md)

## データ { #data }

### 人流データ

- [種類と加工段階](data/human-flow-data-types.md)
- [計測誤差と推計誤差](data/human-flow-data-quality.md)
- [日本で使えるデータ](data/human-flow-data-sources-japan.md)

### 地理空間データとPOI

- [地図の提供日と現況の時点](data/map-update-dates.md)
- [オープンな基盤地図データと共同整備](data/open-foundational-map-data.md)
- [POIオープンデータの比較と地域特徴量](data/poi-open-data-comparison.md)
- [ハザードデータの再利用条件](data/hazard-data-reuse.md)
- [国土数値情報](data/national-land-numerical-information.md)
- [HPMS：米国の道路属性データ](data/hpms.md)
- [Foursquare Placesへのパートナーデータ取り込み](data/foursquare-partner-places.md)

### 形式・スキーマ・カタログ

- [地理空間データの来歴とレコード単位のメタデータ](data/geospatial-record-provenance.md)
- [Overtureのデータスキーマ](data/overture-schema.md)
- [GeoJSON：位置と形を交換する形式](data/geojson.md)
- [日本の郵便番号エリアの推定境界と人口](data/jp-postal-polygons.md)
- [Portolan](data/portolan.md)
- [Cloud Optimized GeoParquet（COGP）](data/cloud-optimized-geoparquet.md)
- [ParquetのALP浮動小数点符号化](data/parquet-alp.md)

## ツール { #tools }

### ブラウザーで地図を探索する

- [Kumoy](tools/kumoy.md)
- [Geospect](tools/geospect.md)
- [OH3（Open Hinata 3）](tools/open-hinata3.md)
- [ShadeMapと建物データの更新](tools/shademap.md)
- [OH3 今昔マップビューア](tools/oh3-konjaku.md)
- [鳥瞰路線図](tools/chokan-rail-map.md)
- [Maparium](tools/maparium.md)
- [Local Wikipedia](tools/local-wikipedia.md)
- [THE MAPとDiground](tools/the-map.md)
- [ここから何分？](tools/kokokara-nanpun.md)
- [にぎわいの地形図と駅Tier表](tools/poi-density-terrain.md)
- [Kodawari](tools/kodawari.md)

### 地図を作成・共有する

- [QGIS](tools/qgis.md)
- [GeoLibre](tools/geolibre.md)
- [RustGIS](tools/rustgis.md)
- [Felt](tools/felt.md)
- [JupyterGIS](tools/jupytergis.md)
- [GIS CloudのAIによる現場調査支援](tools/gis-cloud.md)
- [Vespucci：AndroidでOSMを編集](tools/vespucci.md)
- [ArcGIS Experience Builder](tools/arcgis-experience-builder.md)
- [ArcGIS StoryMaps](tools/arcgis-storymaps.md)
- [ArcGIS Vector Tile Style Editor](tools/arcgis-vector-tile-style-editor.md)

### Web地図をコードで作る

- [MapLibre GL JS](tools/maplibre-gl-js.md)
- [MapLibre Native](tools/maplibre-native.md)
- [MachGL](tools/machgl.md)
- [mbt-map](tools/mbt-map.md)
- [Early Layers](tools/early-layers.md)
- [OpenLayers](tools/openlayers.md)
- [anymap-ts](tools/anymap-ts.md)
- [Cesium](tools/cesium.md)
- [Navara](tools/navara.md)
- [Mapbox Standard](tools/mapbox-standard.md)
- [Google Maps Platformの3D地図・場所UI・スタイル](tools/google-maps-platform-visualization.md)
- [maplibre-gl-streetview](tools/maplibre-gl-streetview.md)

### 分析・変換をコードで行う

- [GeoTools](tools/geotools.md)
- [pandas](tools/pandas.md)
- [DuckDBとSpatial拡張](tools/duckdb.md)
- [Polars](tools/polars.md)
- [GeoPandas](tools/geopandas.md)
- [Shapely](tools/shapely.md)
- [Spatial Polars](tools/spatial-polars.md)
- [空間SQLエンジンの選び方](tools/spatial-sql-engines.md)
- [PostGIS](tools/postgis.md)
- [MovingPandas](tools/movingpandas.md)
- [H3](tools/h3.md)
- [geoparquet-io](tools/geoparquet-io.md)
- [ArcGIS API for Python](tools/arcgis-api-python.md)

### 画像解析・機械学習

- [NVIDIA GeoNeMo](tools/nvidia-geonemo.md)
- [TorchGeo](tools/torchgeo.md)
- [Orfeo ToolBox（OTB）](tools/orfeo-toolbox.md)
- [geo-eval-harness](tools/geo-eval-harness.md)
- [SateAIs](tools/sateais.md)
- [GeoAI（geoai-py）](tools/geoai-py.md)

### データ連携・配信と業務GIS

- [FME](tools/fme.md)
- [GeoServer](tools/geoserver.md)
- [MapStore](tools/mapstore.md)
- [Amazon Quick Sightの地図](tools/amazon-quick-sight.md)
- [GeoNode](tools/geonode.md)
- [ArcFM](tools/arcfm.md)
- [ArcGIS Solutions](tools/arcgis-solutions.md)
- [ArcGIS for ExcelとPython in Excel](tools/arcgis-for-excel.md)
- [海しるAPI](tools/umishiru-api.md)

### 住所・施設を検索する

- [ArcGIS Geocoding Service](tools/arcgis-geocoding.md)
- [LocateXT：文書から位置を抽出する](tools/locatext.md)
- [Nominatim](tools/nominatim.md)
- [OpenPOI API](tools/openpoi-api.md)
- [Outscraper：事業者情報の補完](tools/outscraper.md)
- [Overture Maps API](tools/overture-maps-api.md)
- [Mapbox Search Box API](tools/mapbox-search-box.md)
- [Genba：売場・棚の配置情報](tools/genba.md)

### 経路・交通データを使う

- [Valhalla](tools/valhalla.md)
- [NextBillion.ai](tools/nextbillion-ai.md)
- [TomTom Orbis APIs](tools/tomtom-orbis.md)
- [Mapbox Traffic](tools/mapbox-traffic.md)

### 会話やアプリで移動を調べる

- [Google MapsのAsk MapsとImmersive Navigation](tools/google-maps-gemini.md)
- [Galuchat](tools/galuchat.md)
- [高徳地図（AMAP）](tools/amap.md)
- [ゼンリン地図ナビ](tools/zenrin-map-navigation.md)

### AI・MCP連携

- [GIS Data Agent](tools/gis-data-agent.md)
- [HIFLD Next Explorerとブラウザー内GeoAI](tools/hifld-next-explorer.md)
- [Wherobots Waldo](tools/wherobots-waldo.md)
- [Mapsuke](tools/mapsuke.md)
- [GeoAgentとOpenGeoAgent](tools/geoagent.md)
- [Google Maps Agentic UI Toolkit](tools/google-maps-agentic-ui.md)
- [Google Maps Experience agent tools](tools/google-maps-experience-agent-tools.md)
- [Mapbox MCP Server](tools/mapbox-mcp-server.md)
- [Mapbox Strata](tools/mapbox-strata.md)
- [Mapbox Interlaken](tools/mapbox-interlaken.md)
- [Maproom](tools/maproom.md)
- [Mapbox CLI](tools/mapbox-cli.md)
- [Mapbox WebMCPによるWeb地図のAI操作](tools/mapbox-webmcp.md)
- [Mapbox Figma MCP Server](tools/mapbox-figma-mcp.md)
- [MCP for ArcGIS Location Services](tools/arcgis-location-services-mcp.md)
- [CARTO MCP Server](tools/carto-mcp-server.md)
- [ArcGIS for Teamsの対話検索](tools/arcgis-for-teams.md)
- [ArcGIS Instant Apps](tools/arcgis-instant-apps.md)
- [Planet AI app](tools/planet-ai-app.md)
- [鉄道駅LOD MCPサーバー](tools/railway-lod-mcp.md)
- [BigGeo AI](tools/biggeo-ai.md)

### 人流・商圏・不動産分析

- [ゼンリン まっちず](tools/zenrin-matchz.md)
- [GEOSPACE 地番地図とちばんAPIワイド](tools/geospace-chiban.md)
- [LAPと人流アナリティクス](tools/location-ai-platform.md)
- [IPinfo Places](tools/ipinfo-places.md)
- [エリアブースト](tools/area-boost.md)
- [STLOCAL](tools/stlocal.md)
- [日本のロケーションインテリジェンス製品・サービス](tools/location-intelligence-products-japan.md)
- [コンプレノ](tools/kompreno.md)
- [PASSER-MARKETING](tools/passer-marketing.md)
- [Google Places Insights](tools/google-places-insights.md)
- [DOCOYAフード&ビバレッジ](tools/docoya-food-beverage.md)
- [LightBox](tools/lightbox.md)

### 学習・キャリア

- [GIS Career Hub](tools/gis-career-hub.md)
- [yuiseki の GeoAI 研究所](tools/yuiseki-geoai-lab.md)

## 事例 { #cases }

### 小売・出店・価格比較

- [小売出店候補地のロケーションインテリジェンス](cases/retail-site-selection.md)
- [ブラックフライデーの小売来訪分析](cases/black-friday-retail-visitation.md)
- [pricemap](cases/pricemap.md)

### 位置情報を使う広告

- [来店検知を使う位置連動リテールメディア](cases/location-triggered-retail-media.md)
- [来訪傾向を使う音声広告セグメント](cases/behavior-affinity-audio-ads.md)

### 都市・観光と働き方

- [渋谷の街区別年代構成と人流の読み方](cases/shibuya-age-distribution.md)
- [富士山閉山期の人流分析](cases/mount-fuji-offseason-human-flow.md)
- [伊方町：人流と観光地の認知](cases/ikata-tourism-awareness.md)
- [人流データによるオフィス訪問指数](cases/office-visitation-index.md)

### 交通・物流

- [交通予測・空間分析・対話を組み合わせるNYUの研究](cases/nyu-traffic-geoai.md)
- [歩行距離で見る最寄り駅と鉄道空白地帯](cases/railway-walk-accessibility.md)
- [運転支援と地図の継続更新](cases/streaming-maps-driver-assistance.md)
- [旅客船のAIS位置情報の可視化](cases/ais-passenger-vessels.md)
- [配送経路の最適化と現場フィードバック](cases/here-fleet-route-intelligence.md)
- [オフライン徒歩経路と施設入口](cases/offline-walking-routes.md)

### 気候・季節の変化

- [紅葉時期の変化と空間補間](cases/maple-phenology.md)

### 防災・地形

- [SlopeScout：住所から地形リスクを確認する](cases/slopescout-terrain-risk.md)
- [SAWA：沢沿いの土地の調査候補を絞る](cases/sawa-terrain-land-screening.md)
