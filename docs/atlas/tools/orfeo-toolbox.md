---
layout: default
title: Orfeo ToolBox（OTB）
category: tools
updated: 2026-12-04
---

# Orfeo ToolBox（OTB）

Orfeo ToolBoxは、衛星画像などを処理するオープンソースのツール集である。画像をGISで表示するだけでなく、解析へ渡す前の処理にも使う。画像処理にはAIを使わない方法もあり、OTBを導入すること自体がAI分析の実施を意味するわけではない。

## 使いどころと具体例

広域の衛星画像を分析する際、画像形式と処理環境をそろえてから、必要な処理を実行する基盤になる。OTB 9.0以降、公式GUIにはQGISが位置付けられている。10.0で初めてQGISと連携したわけではない。

## 選ぶとき・使うときの確認点

2026年12月3日の10.0.0公式告知では、NISAR・PNEO、LERC・ZSTDへの対応などを紹介する。Windows・Ubuntu・Red Hat向けの配布や、Python 3.10／3.12のDockerイメージを案内している。使うOSと画像データに対応する配布物を選ぶ。

C++20、ITK5などへの移行は、独自にビルドする環境や拡張に影響する。旧版の手順をそのまま使わず、対応する依存関係を確認する。Monteverdi・Maplaは今回の配布対象ではない。インストールや各画像形式の入出力は未検証。

## 次に読む

- [画像からGISデータを作る](../methods/imagery-to-gis.md)：処理の成功と分析結果の妥当性を分けて考える。
- [TorchGeo](torchgeo.md)：地理空間データを使う機械学習の道具。
- [QGIS](qgis.md)：画像と他の地域データを地図上で確認する入口。

## 出典

- [OTB 10.0.0公式告知](https://discourse.osgeo.org/t/osgeo-announce-we-are-pleased-to-announce-that-otb-version-10-0-0-is-out/156265)（2026-12-03公開、2026-12-04本文確認）
