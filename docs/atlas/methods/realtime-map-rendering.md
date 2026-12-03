---
title: 移動する地物のリアルタイム描画
category: methods
updated: 2026-12-03
---

# 移動する地物のリアルタイム描画

車両や船などの位置を地図上で更新するときは、データの到着頻度と画面の描画負荷を分けて考える。位置情報を受け取れる速さが、そのまま画面に表示できる速さとは限らない。

## 位置点を道路別の現在台数へ変える

移動体の位置を描くことと、道路ごとの現在台数を維持することは別の処理である。Esri Communityの実装例は、Velocityで道路上へ補正した位置をKafka経由でAWSのECS Fargateへ渡し、Pythonで移動体IDごとの現在道路と最終受信時刻を管理する。道路名別の集計結果をVelocityへ戻し、道路レイヤーと結合して地図へ配信する。

試作の検証には疑似GPSを使う。Pythonの辞書だけに状態を置くと再起動で失われるため、本番ではDynamoDBなどの外部保存を検討する。道路名による1対1結合には道路名ごとに1地物へ整理したレイヤーが必要であり、別の道路が同名の場合の集計単位にも注意する。GIS・AWSの利用環境と開発が必要な事例で、一般向け完成アプリや実交通量の測定ではない。

[VelocityとAWS連携・後編](https://community.esri.com/ja/discussion/1722481/)（2026-12-03本文確認、公開日未確認、構築未実施）。

## 更新ごとの仕事を減らす

EsriのArcGIS Maps SDK for Qtの検証は、次の工夫を示している。

| 工夫 | 減らす仕事 |
| --- | --- |
| 表示オブジェクトとレンダラーを再利用 | 更新のたびの作り直し |
| 固定IDで対象を直接探す | 全件を順に探す処理 |
| 表示側と座標系を合わせる | 更新のたびの座標変換 |
| 必要な位置・属性だけ更新 | 変化しない情報の再処理 |
| データ準備を別スレッドで行い、制御した単位で受け渡す | 画面操作の停止と処理待ちの蓄積 |

## ベンチマークの範囲

2026年10月15日の記事は、1万個の移動シンボルへ毎秒最大約80万回の位置更新を適用したと報告する。方向や描画に影響する属性は固定したピーク値であり、80万フレーム／秒という意味ではない。

環境はWindows 11、Core i7-14700、32GB RAM、NVIDIA T1000 8GB、Qt 6.10.0、ArcGIS Maps SDK for Qt 300.0。属性変更・シンボル・ハードウェアなどで負荷は変わる。他SDKや自分のアプリでの性能保証ではなく、本Atlasでも再計測していない。

Graphics Overlaysの検証であり、過去の観測や軌跡を扱うDynamic Entitiesとは目的に応じて選ぶ。実装にはSDKと対応する開発環境が必要である。

## 固定縮尺の地図ではラベル処理も測る

リアルタイム表示以外でも、処理を分けて測る考え方は使える。EsriのAcadia国立公園の印刷地図では、道路の間引きと登山道の簡略化で6秒未満から5秒未満へ、動的ラベルを地物に連動する注記へ変えて0.82秒へ短縮した。

固定縮尺の印刷用途に合わせた改善であり、ズームごとに配置を変える対話地図へそのまま当てはめない。Analyze Mapが示した索引・座標系の警告は、この事例では寄与が小さいとして対応を見送っている。警告をすべて消すことより、実際に重い工程を測って選ぶ例である。

## 現場端末では通信が切れた場合も設計する

ArcGIS Maps SDKs for Native Appsは、端末上で動く地図アプリを作るSDK群である。.NET・Swift・Kotlin・Qt・Flutterを使い、地図閲覧・編集・検索・経路案内をオフラインで扱い、通信復帰後に変更を同期する使い方を公式記事が紹介する。リアルタイム表示に加え、通信がない間の作業と復帰後の扱いも設計対象になる。

利用するSDKと開発環境、オフライン用コンテンツの準備が必要で、本番配布には要件に応じたArcGIS認証またはライセンス文字列によるライセンスが必要である。機能紹介を特定端末の性能保証とは扱わず、今回も動作確認はしていない。

## 現場の写真と屋内経路を扱うSDK

ArcGIS Maps SDK for .NET 300.2では、撮影位置・方向・画角を持つ画像から、地図上の地点を写す写真を探せる。解析条件を変更して再評価するAPIもあり、入力を変えるたびに解析全体を作り直す手間を減らす。

屋内の徒歩案内は階情報を考慮する。階段・エレベーターを含む接続を表したネットワークデータと屋内位置が必要で、SDKを入れるだけで建物内を案内できるわけではない。[.NET 300.2公式変更履歴](https://developers.arcgis.com/net/release-notes/release-notes-for-300-2/)（2026-12-03確認）。紹介ブログ本文は取得できず、他SDKとの機能差・実機動作は未検証。

## 次に読む

- [分析結果の検証と適用範囲](spatial-analysis-validation.md)：地図表示の確認と分析の正しさを分ける。

## 出典

- [Esri：Real-Time Graphics Overlays in ArcGIS Maps SDKs for Native Apps](https://www.esri.com/arcgis-blog/products/developers/developers/real-time-graphics-overlays-in-arcgis-maps-sdks-for-native-apps-benchmark-and-tips)（2026-10-16、ブラウザーで本文確認）

- [Esri：描画性能改善のケーススタディ](https://www.esri.com/arcgis-blog/products/arcgis-pro/mapping/analyze-map-pane-part-two)（2026-10-21本文確認）
- [Build Apps That Go Anywhere](https://www.esri.com/arcgis-blog/products/maps-sdk/3d-gis/build-apps-that-go-anywhere)（2026-10-23本文確認）
