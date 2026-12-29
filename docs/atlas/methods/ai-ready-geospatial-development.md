---
layout: default
title: AIが扱いやすい地理空間開発環境
category: methods
updated: 2026-12-29
---

# AIが扱いやすい地理空間開発環境

AIエージェントが地図ライブラリや位置情報APIを正しく扱うには、コード例を増やすだけでは足りない。最新の機械可読文書、用途別の手順、入力スキーマ、実行結果の読み戻し、認証・コスト・利用規約のガードレールを一体として整える必要がある。

## 起きやすい問題と対策

| 問題 | 対策 |
| --- | --- |
| 学習済み知識が古い | 最新文書を取得し、Agent Skillsや `llms.txt` から正規の実装経路を示す |
| 複数の古い実装パターンが併存する | 環境ごとに推奨経路を一本化し、非推奨APIと代替を明示する |
| 存在しないレイヤーや式が黙って無視される | JSON Schema、変換レポート、厳格な検証を提供する |
| エージェントが地図の状態を確認できない | viewport、レイヤー、件数、選択対象、エラー、必要ならスクリーンショットを返す |
| APIキーや従量課金を誤って扱う | キー制限、最小権限、費用の注意、利用規約の確認を手順へ組み込む |
| AI生成コードが動くように見えて検証されない | 実ブラウザでレンダリングし、コンソール、表示、操作、アクセシビリティを確認する |

## deck.glで確認された課題

CARTOは2026年9月、7つのAIモデルへ地図作成課題を与え、生成物をヘッドレスブラウザでレンダリングして比較した。大半の地図は動作した一方、モデルが認識するdeck.glのバージョンは当時の最新版9.4.0より古く、v8系の公式例に引っ張られたコードも多かった。

同記事は、エージェント向けインターフェースとして `@deck.gl/json` v2を提案している。JSON Schema、変換時の警告ではなく構造化されたレポート、状態の読み戻し、複数ターン編集用の差分更新などを備え、エージェントが「生成した」だけでなく「正しく表示された」ことを確認できる構成である。

この検証はCARTOが設定した課題と評価方法による一例であり、モデルやライブラリ全般の順位付けではない。再利用すべきなのは、生成物を実行し、失敗を観測可能にした評価方法である。

## Agent Skillsの役割

Google Maps Platform Agent Skillsは、タスクに応じたサブスキルと最新資料を取得し、旧APIの回避、APIキー、費用、利用規約、典型的な実装失敗をチェックする手順を定義している。場所名、住所、評価、座標などをモデルの記憶から補わず、実際のAPIまたはGroundingから取得する規則も含む。

Agent SkillsはAPIそのものではない。エージェントが最新資料と制約に沿ってAPIを利用するための手順・ガバナンス層である。リポジトリはApache 2.0で公開されているが、READMEには公式サポート対象のGoogle製品ではないと明記されている。

### Mapboxの実装知識と操作機能の分担

Mapbox公式のAgent Skillsは、Web・iOS・Android・Flutterの実装、地図デザイン、検索・ナビ、店舗検索、移行、性能・トークン管理などを扱う。2026年10月19日の確認時点では20種類を案内している。数は確認時点の情報で、公開日を示すものではない。

| 要素 | 役割 |
| --- | --- |
| Agent Skills | 環境ごとの実装手順や使い方の知識を伝える |
| Mapbox MCP Server | Mapbox APIを呼び出す機能を提供する |
| DevKit MCP Server | スタイル管理の機能を提供する |

Skillsの導入だけでAPIの認証・利用条件が不要になったり、操作が自動的に正しくなるわけではない。公式はClaude Code、Cursor、GitHub Copilot対応のVS Codeなどへの導入を案内する。今回は資料確認のみで、導入やAPI呼び出しは行っていない。

### 依頼を受けたAIと計算した環境を記録する

駅から徒歩10分の範囲を比べた試作では、Museが依頼を受け、別のWindows環境でClaude CodeがArcPyを動かした。同じ依頼を再現するなら、会話に加えて、どの道路データをどの設定で計算し、どの地図が返ったかを残す。資料の読み取り、地形解析、地図表示を別々のツールに任せるときも、途中の表や図形があると違いが生じた段階を追える。

## AIが選んだ場所に正しくピンを置く

周辺の観光スポットを薦めるアプリなら、候補の選択と地図への表示を分けられる。embabelを使った開発例では、言語モデルに渡すのは候補の識別子、名前、距離などで、緯度経度は含めない。返ってきた識別子のうち候補外のものを除き、残った分の座標を元データから取り出してピンを置く。

この方法で、モデルが作った座標にピンを置く失敗は避けられる。同名の別店舗を選んだ場合や、登録位置が古い場合は別途確認が必要だ。

## 実装・評価の順序

実装前に、[Location AIの依頼ひな形](../concepts/location-ai.md#request-template)で対象範囲・距離条件・操作権限・出力を明示する。[結果確認表](../concepts/location-ai.md#result-checks)は、件数や表示状態を返す仕組みの設計に使える。

1. 用途、対象環境、データ量、必要な地図操作を定義する。
2. 最新の公式文書と推奨APIを取得する。
3. 入出力スキーマ、認証、費用、データ利用条件を固定する。
4. 生成物を実際のブラウザまたは対象環境で実行する。
5. エラー、データ件数、地図状態、ユーザー操作を機械的に確認する。
6. 人が地図表現と分析上の妥当性をレビューする。

## QGISとMCPを使う取得・加工・表示の分担

ソフトバンク テックブログの2026年9月30日の記事は、Claude Codeから外部ツールを組み合わせる構成を紹介する。本文は同年6月時点の情報である。

| 段階 | 実装例 |
| --- | --- |
| 統合 | Claude CodeとClaude Sonnet 4.6 |
| 取得 | 第三者製のmlit-geospatial-mcpで国土交通省のAPIを呼び出す。一部の人流データは事前に用意する |
| 加工 | 動的に生成したPythonコードで集計する |
| 表示 | QGISとQGIS MCPでレイヤーを描画する |

港区の2019年・2020年を比べる例では、駅別乗降客数と1kmメッシュの昼夜の滞在人口差を重ねる。後者は人流データの換算人口値から算出し、国勢調査の昼間人口・夜間人口とは異なる。2年で同じ色階調と記号サイズの基準を使うことで、表示設定による差を避けている。

環境構築と一部のデータ準備は手動である。記事は検証時のコミットを示し、接続表示の確認だけで終えず、各MCPツールを一度呼んで応答を確かめる手順も紹介している。

## 再現可能なAI利用記録を成果物に含める

GeoapifyのOpen Geospatial Program第2期は、OpenAPI仕様を参照する開発と、MCP経由でAIエージェントが地理空間ツールを使う開発を対象にしている。2026年10月の募集では、アプリだけでなくスクリプト・実験・再現可能なワークフローも認める。

注目すべき成果物の条件は、公開コードと実行手順に加え、プロンプト、AIの設定、人の修正が必要だった点、既知の制約も記録することである。これは提供企業の募集要件であり、完成済み事例の性能評価ではない。日程は[日次の更新履歴](../../updates/2026-10-11.md)へ分けて記録する。

## 居住候補地を探すアプリの開発事例

NGSのCameron Panagrossoは、都市と近くに欲しい施設・サービスを指定し、候補地域を探すアプリをClaudeと開発した経験を2026年10月16日に公開した。当初の直線距離から、徒歩・自転車・車での到達時間を考慮する設計へ広げたと説明する。

計画を段階に分け、生成コードのレビューに加えて本人が画面操作を確かめた点が参考になる。作者はコードレビューだけでは見つけにくい画面の問題を報告している。AIとの開発過程の事例であり、地域の推薦精度や到達時間の正確さを検証した比較研究ではない。Atlasでのアプリ動作確認も行っていない。

## AIの操作支援と評価・提供段階を分ける

自然言語でGISを操作する仕組みでも、呼び出せる機能、評価の条件、提供段階は異なる。

| 例 | 対象 | 確認する点 |
| --- | --- | --- |
| Geoapify MCP | POI検索、経路・時間行列、交差・バッファー等 | APIを呼ぶ機能と、正しい条件を選ぶ判断を分ける |
| TerraLab AI Agent | QGIS内でデータ取得・空間分析・出典付きレイヤーを作成 | 自社評価の問題数・採点方法・比較した構成 |
| KKC Satellite Analyst | 日本語から衛星データ選定・解析計画・GIS操作・地図出力 | ユースケース提案と正式サービスを分ける |

GeoapifyのPOI・経路・幾何演算は2026年8月の拡張で、10月の新発表ではない。

TerraLabは公開ベンチマークの41問を各3回実行し、Low effortの総合得点43.8/100を報告する。事前に調べたテンプレート由来の9問を除き、比較は同社が試したモデルとQGIS MCP構成に限る。「最も強力」という記事タイトルをGIS全体の順位として受け取らない。10月21日の案内ではQGIS 3.28以降、無料枠はLow effort月5タスク。Atlasではプラグインの動作や点数を再検証していない。

国際航業はGeozén上のKKC Satellite Analystを10月20日に発表し、クマ出没履歴と衛星データを用いたデモを予定している。2027年度中のサービス化を目標とする開発段階であり、予測精度や時間短縮の実測値はこの発表から判断できない。

## 読ませる資料と、実行時に渡す情報

ArcGIS Maps SDK for JavaScript 5.2の紹介は、AIが読みやすいMarkdown資料・Agent Skillsと、実行中のエージェント間で資源を共有する機能を扱っている。前者はコードを書く際の参照知識、後者は、例えば選択した区域を別のエージェントの検索へ渡すための仕組みである。

資料を読めるだけでは、組織の地図やデータを操作する権限は得られない。AIコンポーネントはベータで、対応する組織設定や認証が必要。SDKの旧ウィジェット・ViewModelからの移行も別途確認する。ここでは公式説明を確認し、アプリへの組み込みは試していない。

## ArcGIS Pro拡張の開発ルールをAIへ渡す

Esriのarcgis-pro-sdk-copilotは、ArcGIS Pro SDK for .NET向けの指示・エージェント・スキルをまとめた公式リポジトリである。Pro 3.8向けに、SDK固有のスレッド・非同期処理や推奨APIをコード生成・レビューへ反映する。

既存の `.github` がある場合は指示を統合し、丸ごと置き換えない。プラグイン導入と指示ファイルの配置も区別されている。これは拡張機能を作る開発者向けの支援で、QGIS等を会話で操作するGISエージェントとは役割が異なる。READMEを確認し、生成コードのビルドや実行は未検証。

## 関連項目

- [Location AI](../concepts/location-ai.md)
- [MapLibre GL JS](../tools/maplibre-gl-js.md)
- [CARTO MCP Server](../tools/carto-mcp-server.md)
- [GISデータセットカタログ](gis-dataset-catalog-for-agents.md)

## 空間計算を専用エンジンへ渡すGeoSpark

GeoSpark（PyPI名geospark-ai）は、LLMから距離・包含・交差・座標変換などを呼び出すためのOSSである。Python・CLI・REST API・MCPを提供し、Shapelyやpyprojなどの計算エンジンを使う。地図データや経路などの外部サービスへの接続には、それぞれの利用条件がある。

現行説明は出典・単位・警告と、回答可能・部分回答・回答不能の状態を返す設計を重視する。Apache-2.0で公開されているが、公式ページのMCPツール数に17・追加3・15という不一致があるため、固定件数を導入条件にしない。旧要約の6ツール・距離正答率0％から70％は現行版の結果として再掲しない。開発者の性能報告を独立検証とは扱わず、本Atlasでもツールを実行していない。

## 地物の関係と変化履歴をAIへ渡す

ゼンリン・ゼンリンデータコム・Preferred Networksは2026年10月29日、業務資本提携を発表した。土地・建物・道路などの属性だけでなく、空間的な関係や時間的変化をAIが扱いやすく構造化し、モデルと業務サービスを共同開発する方針である。

公共、不動産、小売・流通を重点領域に、需要予測や出店適地選定などを検討している。これは実証・事業化を進める計画であり、完成サービスの利用開始や予測性能の実証とは異なる。AI向けの整備対象が、開発文書に加えて地物データの構造・意味・履歴にも及ぶ例として読む。


## 会話から店舗候補への行きやすさを比べる

候補地から車で15分の範囲を比べたいとき、MapboxのChatGPTプラグインでは、会話から地点を検索し、移動時間に基づく範囲を地図に表示できる。ツールは検索や経路計算を実行し、スキルはその使い方を案内する。利用にはMapboxアカウントの連携が必要。到達圏で分かるのは移動しやすさで、実際に来店した人数ではない。

参考：[Introducing the Mapbox plugin for ChatGPT](https://www.mapbox.com/blog/introducing-the-mapbox-plugin-for-chatgpt)（2026-11-11公開本文確認、実操作・追試なし）。

## 出典

- [MuseとArcPyの試作](https://zenn.dev/ryonakamae/articles/muse-gis-mcp)、[再エネ立地調査の投稿](https://x.com/cnpopeye/status/2137432507763339643)、[Spatial Thoughtsの実習教材](https://courses.spatialthoughts.com/agentic-coding-geospatial.html)。投稿は公開文のみ。実行環境の再現は未実施。（2026-12-29確認）
- [embabelを用いた地図アプリの実装](https://qiita.com/nakasho-dev/items/1d47bd1692e35fa0a8c1)（2026-12-27確認。作者の実装解説を確認。アプリの実行は未検証。）

- [Making deck.gl AI-Ready: What Seven Frontier Models Taught Us About Maps](https://carto.com/blog/making-deckgl-ai-ready/)（2026-09-10確認）
- [Google Maps Platform Agent Skills](https://github.com/googlemaps/agent-skills)（2026-09-10確認）
- [Google Maps Platform Main Skill](https://github.com/googlemaps/agent-skills/blob/main/skills/google-maps-platform/SKILL.md)（2026-09-10確認）
- [ソフトバンク：自然言語による地物情報の取得・可視化](https://zenn.dev/softbank/articles/a83d02f48e0e84)（2026-10-01確認）

- [Open Geospatial Program Batch #2: AI × Geospatial](https://www.geoapify.com/open-geospatial-program/)（2026-10-11確認）

- [Mapbox Agent Skills](https://docs.mapbox.com/location-ai/agent-skills/)（2026-10-19確認）

- [NGS：AI-Powered Development: Jumping in the Deep End](https://newmoyergeospatial.com/2026/10/ai-powered-development-jumping-in-the-deep-end)（2026-10-20本文確認）

- [Geoapify：更新一覧](https://www.geoapify.com/news-and-updates/)（2026-10-21本文確認）
- [TerraLab：QGIS AI Agent評価](https://terra-lab.ai/blog/ai-agent-qgis-plugin-geospatial-benchmark)（2026-10-21本文確認）
- [国際航業：KKC Satellite Analyst](https://prtimes.jp/main/html/rd/p/000000152.000086246.html)（2026-10-21本文確認）

- [GeoSpark（geospark-ai）](https://pypi.org/project/geospark-ai/)（2026-10-27確認）

- [PFN：ゼンリングループとの業務資本提携](https://www.preferred.jp/ja/news/pr20261029)（2026-10-30確認）
- [ESRIジャパン：ArcGIS Maps SDK for JavaScript 5.2](https://blog.esrij.com/archives/73077)（2026-11-27本文確認）

- [Esri公式リポジトリ](https://github.com/Esri/arcgis-pro-sdk-copilot)（2026-12-02確認）
