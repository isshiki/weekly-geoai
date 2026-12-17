---
title: anymap-ts
category: tools
updated: 2026-12-17
---

# anymap-ts

anymap-tsは、anywidgetを通じてPythonとJavaScriptを連携し、Jupyterなどで対話型の地図を扱うパッケージである。TypeScriptを使った表示側とPython側をつなぎ、MapLibre・Mapboxなどの描画エンジンを利用する。Python環境が必要で、独立したデスクトップGISではない。

## 同じデータを別の地図で見せる

[1.0.0の公式発表](https://github.com/opengeos/anymap-ts/releases/tag/v1.0.0)では、Google Maps、ArcGIS、GeoLibreなど8種類を追加し、描画先は計16種類になった。Pythonから追加したレイヤーを後で操作するための共通の仕組みがあり、地図を切り替えてもレイヤーの削除などを同じ手順で書ける。背景地図の認証や使える機能は描画先ごとに確かめる。

ブラウザー内でデータを集計するDuckDB-WasmのSQL画面と、AIから操作を呼び出すMCPサーバーも加わった（2026-12-16 UTC公開、翌日公式本文確認、実行未検証）。

## 描画エンジンと配布方法を分ける

2026年10月31日UTC公開のv0.17.3は、Mapbox GL JSを同梱せず、MapboxのCDNから必要時に読み込む方式へ変更した。配布するmapbox.jsは約2MB小さくなるが、Mapbox利用時はローカルスタイルでもapi.mapbox.comへの接続が必要になる。他の描画エンジンはこのMapboxコードを読み込まない。

MapLibreとMapboxの内部プロパティの競合による白紙地図を修正し、ビルド互換性のためmaplibre-glの依存範囲を^5.14.0に制限した。これはanymap-tsの対応条件であり、MapLibre v6全体が利用不能という意味ではない。

## COGをブラウザー側で描く

標高や衛星画像の地図をノートブックやHTMLで配りたい場合、MapLibreMapではWasmでCOG・GeoTIFFを読み、ブラウザー内で描画できる。v0.18.0で追加され、JupyterLite/Pyodideや単独HTMLへの出力にも対応する。専用のタイル生成サーバーを用意しない構成を選べる。

リモートファイルにはCORSとHTTP Rangeなどの配信条件があり、ファイルの大きさや端末性能にも左右される。「専用タイルサーバー不要」は、データ配信や通信まで不要という意味ではない。ローカルファイル・バイト列の入力、配色の変更、地点の画素値の取得も公式例にある。

[v0.18.0公式リリース](https://github.com/opengeos/anymap-ts/releases/tag/v0.18.0)（12月10日UTC公開、2026-12-13本文確認。描画・性能の試験は未実施）。

## 利用時の確認

公式リリースはMapbox GL JS v2以降が独自ライセンスであることを説明する。包むパッケージと各エンジンの利用条件・ネットワーク要件を別々に確認する。小さな版番号でも配布と起動の条件が変わる例として保存した。実行・オフライン利用の試験は行っていない。

## 次に読む

- [MapLibre GL JS](maplibre-gl-js.md)：描画エンジン側の更新。
- [GeoJSON](../data/geojson.md)：地図へ渡す形と属性。

## 出典

- [anymap-ts README](https://github.com/opengeos/anymap-ts)（2026-11-01確認）
- [v0.17.3](https://github.com/opengeos/anymap-ts/releases/tag/v0.17.3)（2026-11-01 GitHub公式APIで本文・公開日時確認）
