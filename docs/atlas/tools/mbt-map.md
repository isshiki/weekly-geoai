---
title: mbt-map
category: tools
updated: 2026-12-08
---

# mbt-map

mbt-mapは、ブラウザー上の地図表示・ファイル読み込み・空間解析・3D表示を組み合わせるWebGISライブラリである。MoonBitからWebAssemblyへ変換した処理とJavaScript側のAPIを使う。完成した一般向け地図アプリではなく、Web開発者が自分の画面へ組み込む道具で、Apache-2.0ライセンスで公開されている。

## 使いどころと具体例

例えば、地域のデータを読み込み、範囲を指定して分析し、その場で地図へ表示するWebアプリを作るときの候補になる。以下はライブラリの機能整理であり、Atlasで動作検証した結果ではない。

| 役割 | 公開記事・READMEの対応例 |
| --- | --- |
| 地図表示 | ベクター・ラスター、GeoJSON、PMTiles、地形、地球表示 |
| データ読み込み | CSV、Shapefile、FlatGeobuf、GeoParquet、GeoTIFF |
| 解析・3D | バッファ、経路、可視領域、3D Tiles・I3Sなど |

重い処理をワーカーへ分け、機能ごとのモジュールを必要になったときに読み込む設計である。ズームや計測などの操作部品は、見た目をアプリ側で設計する。サーバーのタイル配信・データベース・認証などをすべて置き換えるものではない。

## 選ぶとき・使うときの確認点

- MapLibre GL JSに近いAPIとスタイル記述を使うが、すべてのスタイル仕様に対応しているわけではない。対応表を確認する。
- WebAssembly GC対応ブラウザーが必要。記事の案内はChrome・Edge 119以降、Firefox 120以降、Safari 18.2以降である。
- 記事時点のv0.2.0はAPIが変更され得る段階。gzip約247KBは基本表示用のコードについての値で、追加モジュールや地図データを含むアプリ全体の容量ではない。
- 速度比較は著者のデータ・端末・通信条件に限る。自分の対象データと端末で、初回表示・操作・追加機能の読み込みを確かめる。

## 次に読む

- [MapLibre GL JS](maplibre-gl-js.md)：既存のWeb地図とスタイルの前提を確認する。
- [Cesium](cesium.md)：大規模3Dデータの配信・可視化を考える。

## 出典

- [mbt-map：MoonBit製の軽量・多機能なWebGISライブラリ](https://qiita.com/t-ujiie/items/35b063a90f76e808fe28)（2026-11-22初公開、2026-12-08の本文をQiita APIで確認。計測は著者によるもの）
- [公式GitHub・README](https://github.com/t-ujiie-g/mbt-map)（2026-12-08確認。利用・性能の独立検証なし）
- [公式ドキュメントとサンプル](https://t-ujiie-g.github.io/mbt-map/)（導入時の参照先）
