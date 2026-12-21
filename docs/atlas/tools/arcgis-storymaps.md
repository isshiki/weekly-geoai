---
layout: default
title: ArcGIS StoryMaps
category: tools
updated: 2026-12-21
---

# ArcGIS StoryMaps

ArcGIS StoryMapsは、地図と文章・画像などを組み合わせて場所に関する情報を伝えるツールである。

## 旅の写真を順番と場所で伝える

ESRIジャパンのドイツ旅行記は、スマートフォンの写真と旅の記憶を使う研修作品である。訪問順に写真・文章・地図を動かすマップツアーと、料理の写真から自由に選ぶグリッドを使い分けている。経路を追ってほしい部分と、関心に応じて選んでほしい部分で構成を変える例として読める。AI利用や自動的な旅程復元を実証した記事ではなく、Atlasでは作品の実操作はしていない。

写真から行き先を選ぶ読者には、写真と場所の対応が分かる見出しが役立つ。[ラーメン・つけ麺マップ](https://blog.esrij.com/archives/73422)では、写真の下に店名とメニュー名を載せ、気になる一杯の説明に直接移れるようにしている。

現地で通信できない場合に備えて資料を持ち出すなら、[Briefingsアプリのオフライン確認機能](https://www.esri.com/arcgis-blog/products/arcgis-storymaps/constituent-engagement/whats-new-in-the-arcgis-storymaps-briefings-app-december-2026)で、ダウンロード時に地図や埋め込みなどの各部分が表示できるかを確認する。これはプレゼンテーション用のBriefingsで使う機能である。

## Map tourのカスタム背景地図

ツアーブロックの背景地図選択で「Browse more maps」を使い、自分や組織などのWebマップを指定できる。2026年9月15日の記事は、この機能の活用方法を紹介している。

- Webマップの初期表示で有効な地物レイヤーを使い、境界や主題情報を補う。
- Sketchレイヤーで経路や注記、Mediaレイヤーで画像を重ねる。
- Vector Tile Style Editorで配色、ラベル、表示スケールを調整する。

ツアー内では地物ポップアップを利用できない。背景地図に置く情報は、ツアー本文や写真との関係を考えて選ぶ。

## AIアシスタントによるテーマ生成

2026年9月18日の解説は、文章・参考画像から配色やフォントの方向性を作り、テーマビルダーで調整する方法を示す。利用にはArcGIS Online管理者の設定が必要である。

1. Generate themeで説明文や参考画像を指定する。HEXカラーコードも手掛かりになる。
2. 生成後に配色・フォント・背景地図を編集する。
3. 文字の読みやすさとコントラストの警告を確認する。

生成結果は編集の出発点として扱える。文章と画像の併用を推奨しており、AIの自動選択フォントは29種、手動ではGoogle Fontsを追加できる。

## 読者に伝わる構成と公開範囲

2026年大会の応募ガイドは、想定読者を決め、地図・文章・写真を伝えたい内容に合わせて選ぶことを勧める。地図の数を増やすこと自体を目的にせず、配色や文字をそろえ、結論を裏付ける情報を置く。

作品を公開しても、埋め込んだ地図やレイヤーが非公開なら読者は閲覧できない。共有範囲を構成要素ごとに確認する。応募条件と締切は[10月14日の更新履歴](../../updates/2026-10-14.md)に記録した。

## 手掛かりを探しながら地図に慣れる

Esriの学習例は、謎解きに合わせて地図のレイヤーを重ね、読者自身が手掛かりを探す構成を紹介する。初めて地図を使う人にも、最初に機能名を覚えてもらうだけでなく、「どこにありそうか」という問いから操作を始めてもらえる。

これは教材の制作例であり、学習効果を比較実験した報告ではない。架空の物語と実際の地域情報を区別し、答えの根拠を地図から確認できる構成にする。この使い方に生成AIは必須ではない。

## 訪問写真を地域の歴史につなぐ

ESRIジャパンの山梨県廃線MAPは、大月～勝沼間の旧線跡を、訪問写真と位置情報でたどるマップツアーである。営業中の鉄道路線全体が廃止されたという話ではなく、トンネルやスイッチバックなど、使われなくなった部分と再利用の姿を伝えている。

旧トンネルがワイン熟成施設に変わった例のように、「どこにあるか」と「そこで何が変わったか」を組み合わせると、写真だけでは伝えにくい地域の文脈を示せる。紹介本文を確認し、埋め込み地図の操作や現地の立ち入り条件は未確認。経路案内として使う場合は現地の案内を別途確認する。

## 災害の記憶と浸水想定を重ねる

ESRIジャパンの「石碑を辿る旅」は、被災地の伝承館・震災遺構・自然災害伝承碑を訪ねた記録を、写真・語り・地図で結び付ける例である。紹介記事では3県の津波浸水想定を統合し、浸水深を6段階にそろえたと説明する。

ここで重ねたデータは将来に向けた浸水想定であり、2011年に実際に浸水した区域をそのまま示すものではない。訪問記録、地域の証言、想定データを区別して示すことが、地図による説明の信頼性につながる。[紹介記事](https://blog.esrij.com/archives/73105)（2026-12-03本文確認。作品の全操作・再分類データは未検証）。

## 発見の場所と学びに行く場所をつなぐ

日本の恐竜を扱う[公開作品](https://storymaps.arcgis.com/stories/6ead6edfd1dd4dffac4ce2123c5f4f51)は、発見地と写真・論文・展示施設を結び付ける例である。紹介記事の順序は学名の命名順で、発見順ではない。時系列が何を表すかを明示すると、地図を学習や博物館探しの入口にできる。紹介記事は確認したが、作品内の全操作や現在の展示内容は未検証。

## 地点を巡る地図と、話題に合わせた地図を使い分ける

ESRIジャパンの[オーストラリアの自然と動物たち](https://storymaps.arcgis.com/stories/77dc2275803947698e4fc3f7760e324a)は、自然観光地10カ所と固有種10種を紹介する研修作品である。地点を選ぶマップツアーで場所と生態系を結び付け、サイドカーでは海水温や山火事の話題に合わせて地図の種類・縮尺を切り替える。

「どこにあるか」を読者が探す部分と、「その場所で何が起きているか」を順に説明する部分を分けた制作例として参考になる。生成AIが必須の機能ではない。公式紹介本文と作品リンクを確認したが、作品内の全操作や学習効果、動物の保全状況の原典照合は未検証。

イタリアワインの例では、まず文章を読み進めると地図が主要産地の5州を順に示す。個々のワイナリーを知りたいときは写真を選ぶと住所や公式サイトが分かる。産地全体の位置関係を伝える場面と、読者が気になった一軒を調べる場面で、地図の縮尺と操作を変える使い方だ。

## 出典

- [ESRIジャパンのイタリアワイン紹介（2026-12-21）](https://blog.esrij.com/archives/72904)（2026-12-21本文確認）

- [Beef up your map tours with custom basemaps](https://www.esri.com/arcgis-blog/products/arcgis-storymaps/constituent-engagement/beef-up-your-map-tours-with-custom-basemaps)（2026-09-17確認）
- [Generate a theme with the ArcGIS StoryMaps assistant](https://www.esri.com/arcgis-blog/products/arcgis-storymaps/constituent-engagement/generate-a-theme-with-the-arcgis-storymaps-assistant)（2026-09-19確認）

- [Your guide to entering the 2026 ArcGIS StoryMaps competition](https://www.esri.com/arcgis-blog/products/story-maps/constituent-engagement/arcgis-storymaps-competition-criteria)（2026-10-14確認）

- [Esri：Gamifying GIS: Injecting fun into geographic learning](https://www.esri.com/arcgis-blog/products/arcgis-storymaps/constituent-engagement/gamifying-gis-injecting-fun-into-geographic-learning)（2026-11-02公開、2026-11-03本文確認）

- [ESRIジャパン：山梨県廃線MAP](https://blog.esrij.com/archives/73120)（2026-12-02本文確認）

- [ESRIジャパンの恐竜ストーリーマップ紹介](https://blog.esrij.com/archives/72894)（2026-12-04本文確認。操作・再現実験は未実施）

- [ストーリー マップ紹介: オーストラリアの自然と動物たち](https://blog.esrij.com/archives/73515)（2026-12-07本文確認）
- [ストーリーマップ紹介: ドイツ旅行記](https://blog.esrij.com/archives/73439)（2026-12-09確認。実行検証なし）
