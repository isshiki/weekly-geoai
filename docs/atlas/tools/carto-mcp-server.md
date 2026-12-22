---
layout: default
title: CARTO MCP Server
category: tools
updated: 2026-12-22
---

# CARTO MCP Server

CARTO MCP Serverは、Model Context Protocol（MCP）を通じてCARTOの地図、Workflows、空間分析、ジオコーディング、ルーティング、管理機能などをAIエージェントへ公開する接続層である。エージェントが自然言語の依頼からCARTO上の資産を操作し、結果を再利用できるWorkflowや地図として残す用途を想定している。

## 作った地図アプリを社内で共有する

CARTO Hosted Appsは、作成した地理空間WebアプリをCARTO内に配置し、組織の認証・閲覧権限で共有する機能である。App Studioでは、自然言語で作成を依頼し、接続済みの実データでプレビューを見ながら画面の修正を指示する。例えば出店候補地を見る画面を担当部署に渡すとき、受け手が元から閲覧できるデータだけを表示する仕組みを引き継げる。

MCPによるツール接続に加え、アプリの作成・配置・版の復元までを扱う。2026年11月5日の発表では、CARTO顧客向けの限定プレビューで、CloudとSelf-hostedに対応すると説明している。利用希望者は担当窓口への問い合わせが必要。Atlasでは実動作や権限制御の試験を行っていない。[CARTOの発表](https://carto.com/blog/generative-spatial-apps-hosted-in-carto/)（2026年11月7日確認）


## CARTOを開いたまま地図や分析手順を直す

管理者がAI設定で有効にすると、Builderでは地図の色分けを、Workflowsでは商圏の集計手順を言葉で指示できる。この使い方では外部のAIに接続するためのMCPサーバーやコマンドラインツールの導入は不要だ。変更は履歴から戻せる。候補地を比べるときは、変更前後で対象データや集計範囲まで変わっていないかを確認する。

## Claudeからの利用

ClaudeではCARTO MCP Serverをカスタムコネクタとして登録し、CARTOアカウントで認証する。CARTOの公式記事によると、この接続では別個のOAuthクライアントを作成せずに利用でき、MCP Appsに対応する地図は会話内へ表示される。

会話から次の処理を行える。

- 接続済みデータの探索とクエリ
- CARTO Builderの地図作成とレイヤー、分類、Popupなどの変更
- CARTO Workflowsの作成、実行、保存
- ジオコーディング、到達圏、ルーティングなどの空間処理
- 接続、ユーザー、資格情報など、許可された管理操作

## MCPで何につながるのかを確認する

「MCP対応」だけでは、できる仕事は決まらない。資料を調べる接続なら使い方の説明、地図APIへの接続なら検索や経路計算、組織のデータと分析手順への接続なら自社の問いに沿った集計というように、公開された道具と情報によって範囲が変わる。

CARTOの11月18日の解説は、この違いを資料・API・組織データの観点で整理する。これは提供企業の比較であり、排他的な分類や他製品の機能上限を確定するものではない。選ぶ際は、自分のデータを使えるか、どの処理を実行できるか、権限と実行結果を確かめられるかを確認する。[公式解説](https://carto.com/blog/gis-mcp-server-agent-data/)（2026-11-19本文確認。比較実験は再実行していない）。

## 外部へ接続できない組織で使う場合

2026年11月25日発表のCARTO Air-gappedは、AIモデル、認証、ライセンス確認なども組織内へ置き、外部通信なしでGISとAIエージェントを運用する構成である。通常のSelf-hostedには一部外部接続が残るため、データの保存場所だけで両者を同じと扱わない。

組織側にKubernetes、PostgreSQL、S3互換ストレージ、認証基盤、運用するLLMの接続先などが必要で、一部顧客への個別提供である。公開MCPサーバーへ接続すれば閉域になるという意味ではない。外部の地図やモデルに頼る既存処理は、閉域内で必要な資源を用意できるか確認する。[公式発表](https://carto.com/blog/introducing-carto-air-gapped/)（2026-11-26本文確認。導入・外部通信遮断の試験なし）。

## 実行権限と監査

各ツール呼び出しは認証したCARTOユーザーとして実行される。クエリは接続済みデータウェアハウス内で実行され、既存のIAM、ロール、行レベルセキュリティが適用される。操作はActivity Dataへ記録されるため、エージェントだから権限や監査の外側で動くわけではない。

接続後は、エージェントから見える接続、テーブル、利用可能なツールを先に確認する。書き込みや管理機能を含むため、最小権限のユーザーで開始し、生成されたWorkflowの入力、処理手順、出力をレビューする。

## Workflowとして残す意味

会話中に一度だけSQLを生成するのではなく、分析手順をCARTO Workflowとして保存すれば、処理を開いて確認し、再実行、複製、スケジュールできる。公式例ではDenverのLTE基地局から1km圏を作り、圏外の建物を用途別に抽出し、最寄り基地局までの距離を計算して地図化した。

AIは分析方法の提案と構築を支援するが、保存後のWorkflowは明示的な処理パイプラインとして実行される。継続的な業務では、会話ログだけを成果物にせず、再現可能な処理と地図を残すことが重要である。

## Snowflake CoWorkからの利用

CoWork自身の地図表示と、CARTOの外部ツールを呼ぶ連携は区別する。Snowflakeは2026年11月10日、会話の回答に緯度経度の点・H3・GEOGRAPHY／GEOMETRYを地図表示するプレビューを発表した。クエリ連動の地図は閲覧者の認証情報で再実行するため、共有する図だけでなく、閲覧者が元データを参照できるかも確認する。この発表だけでCARTOの分析ツールまで利用可能になったとは解釈しない。[Snowflake公式リリースノート](https://docs.snowflake.com/en/release-notes/2026/other/2026-11-10-cowork-maps-preview)（2026-11-16確認。実操作は未検証）。

2026年9月14日の公式記事は、CoWorkの外部MCPコネクターへCARTOを登録し、Builderの地図やWorkflowsを作成・修正する方法を示している。SQLはSnowflakeの元テーブルに対して実行され、利用者ごとのCARTO認証を通じてロール、行アクセスポリシー、マスキングが適用される。

設定にはSnowflakeのACCOUNTADMIN権限と、CARTOで作成するconfidential SPA OAuth clientが必要である。Claude向けの接続条件とは区別する。店舗を地域・業態で絞り、車の到達圏を計算して地図にするWorkflowを、再利用可能なMCPツールとして公開する例が示されている。

## Databricks Genie Codeからの利用

2026年9月17日の公式記事は、CARTO MCP ServerをDatabricks AI Gatewayへ登録し、Genie CodeでコネクターとAgent Skillsを有効化する手順を示している。

地図作成、ジオコーディング、到達圏、経路、Workflowを扱い、SQLは利用者のDatabricks環境でUnity Catalogのテーブルに対して実行する。WorkflowもネイティブなDatabricks workflowへ変換して実行すると説明している。

必要条件はModel Serving対応リージョンのUnity Catalog workspaceと、利用範囲に応じたCARTOの認証である。全ツールにはOAuthクライアント、閲覧・クエリにはAPI access tokenという違いがある。Snowflake CoWork向けの接続条件と混同しない。

## 初稿の速さと業務全体の速さ

CARTOの2026年10月7日の論考は、データの移動、専門家への作業集中、条件変更ごとの作り直しをGIS業務の遅さとして挙げる。AIが初稿を速く作っても、手法・鮮度・地図表現を確認する人の負担が残ると指摘している。

同社は分析を再利用できるWorkflowとして残し、日常のAIアシスタントから呼び出す方法を提案する。これは自社製品を含むベンダーの論考である。Atlasの運用上の確認点として、再利用時にも入力データの版、変更した条件、出力と凡例の整合を確かめる。手順を固定しただけで、更新された入力から常に同じ結果が出るわけではない。

記事にある導入企業の時間短縮は個別事例の報告であり、どの業務でも同じ削減率になるという保証ではない。

## 業務指標の意味も共有する

2026年10月14日のQ3更新は、テーブル・列・指標・空間構造を定義するセマンティックモデルを紹介している。「店舗当たり売上」がどの列・結合・集計を意味するかをAIへ伝えるための情報である。WorkflowをMCPツールとして公開する前の動作確認も案内する。

ツールを呼べることと、業務上正しい指標を作れることは別である。利用者の権限と監査に加え、指標の定義・対象時点・集計単位を明示する。Q3記事は複数の発表の総括で、MCP対応のすべてが10月14日に初公開されたという意味ではない。

## ChatGPTから地図と分析手順を残す

CARTOの2026年10月20日の記事は、ChatGPT内で地図を作成・編集し、分析手順をWorkflowとして残す例を紹介する。ハリケーンの経路を示す地図と、影響範囲の人口・病院を数える分析を分け、解析計画を確認してから構築する流れである。

接続に使う認証やプラン条件はクライアントごとに異なるため、導入時に公式の接続資料を確認する。クエリが自社DWH内で動くことと、検索結果や属性がAIへ渡らないことは同義ではない。利用者の権限、AIへ返す情報、保存されたWorkflowの条件をそれぞれ確認する。

## 製品機能と経営方針の発表を分ける

CARTOの2026年10月21日の発表は、創業者Javier de la Torreの11月1日付CEO就任と、Luis Sanzの取締役継続を案内する。Agentic GISを成長機会と位置付け、CARTO SDIとPortolanによるデータ・基盤の管理権も重視する方針を示す。

これは経営方針の発表で、MCPや既存の分析機能がすべて同日に初公開されたわけではない。AIに任せる業務の範囲と、権限・手順・結果を確認する仕組みは、個別の製品資料で確かめる。

## 自分の問いに答えてもらうための準備

CARTOの2026年11月3日の解説は、消防署から車で5分以内に到達できない地域と人口を調べる架空例を示す。施設の位置を見られるだけでは、その問いへの答えにはならない。AIが専門家の用意した分析手順を呼び、利用者の権限に応じたデータで答える構成を説明している。

自然言語で聞けることに加え、到達時間の条件、人口の時点、分析方法を確認できることが重要になる。専門家の役割は、依頼ごとに操作するだけでなく、再利用できる手順を設計・確認することにも広がる。これは提供者の考え方と機能説明であり、この架空例による導入効果の実証ではない。

## AIで作るアプリと継続運用の基盤

CARTOの2026年12月3日の解説は、AIで画面や操作を作ることに加え、データ倉庫のアクセス権、タイル配信、集計、地図とグラフの絞り込みの整合を運用基盤として扱う。例えば地図とグラフが別々の集計条件を使えば、見た目が完成しても数値は一致しない。Skills・CLI・MCPを使う場合も、データと権限の正本、処理した条件、結果の検証方法を保つ。新機能発表や性能比較ではなく、同社が示す構成上の考え方である。


## 業務で確認済みの処理を会話から呼ぶ

Werner Enterprisesの公式紹介では、トラックの位置や進行方向を基に、承認済みの給油地点を探す会話型分析を取り上げる。Workflowsで用意した処理をMCPツールとして公開し、Snowflakeのデータに接続する構成である。自由な質問を受ける部分と、業務で使う検索条件・処理を定義する部分を分ける例になる。

CARTOの「26の地図・アプリ」集には、出店、監視、リスクなどの実装例と地図・動画へのリンクがある。用途を考える参考になるが、各デモの提供範囲と契約条件は個別に確認する。企業による導入紹介とデモ集であり、本Atlasで運用効果や全アプリの動作を検証したものではない。

## 関連項目

- [Location AI](../concepts/location-ai.md)
- [AIが扱いやすい地理空間開発環境](../methods/ai-ready-geospatial-development.md)
- [知識グラフとLLMエージェントによる地理空間データ探索](../methods/intelligent-geospatial-data-discovery.md)
- [ロケーションインテリジェンス](../concepts/location-intelligence.md)

## 出典

- [CARTO公式解説](https://carto.com/blog/ai-assistants-carto-builder-workflows/)（2026-12-22、記事本文を確認）

- [Extend Databricks Genie Code with CARTO's Agentic GIS platform](https://carto.com/blog/extend-databricks-genie-code-with-cartos-agentic-gis-platform/)（2026-09-18確認）

- [Access advanced geospatial capabilities in Snowflake CoWork](https://carto.com/blog/access-advanced-geospatial-capabilities-in-snowflake-cowork/)（2026-09-14公開、2026-09-15確認）

- [Geospatial Analysis in Claude with the CARTO MCP Server](https://carto.com/blog/geospatial-analysis-claude-mcp-server/)（2026-09-09確認）
- [All of CARTO, in every agent](https://carto.com/blog/all-of-carto-in-every-agent/)（2026-09-09確認）
- [CARTO: Connect Claude](https://docs.carto.com/carto-for-agents/connect-your-platform/claude)（2026-09-09確認）

- [Why spatial work feels slow, and how AI in GIS is changing that](https://carto.com/blog/why-spatial-feels-slow/)（2026-10-08確認）

- [CARTO：What's new in CARTO - Q3 2026](https://carto.com/blog/whats-new-in-carto-q3-2026/)（2026-10-16確認）

- [CARTO：Agentic GIS in ChatGPT](https://carto.com/blog/agentic-gis-in-chatgpt/)（2026-10-21本文確認）

- [CARTO enters the Agentic GIS era with its founder as CEO](https://carto.com/blog/carto-enters-the-agentic-gis-era-with-its-founder-as-ceo/)（2026-10-22本文確認）

- [CARTO：What is self-service analytics, really?](https://carto.com/blog/what-is-self-service-analytics/)（2026-11-03公開、2026-11-04本文確認）

- [CARTO：Vibe code the app, not the plumbing](https://carto.com/blog/vibe-code-the-app-not-the-plumbing/)（2026-12-04本文確認。操作・再現実験は未実施）

- [Wernerの公式事例](https://carto.com/customer-stories/werner-enterprises-conversational-spatial-analytics/)（2026-12-10本文確認。実行・独立再現なし）

- [26の地図・アプリ](https://carto.com/blog/best-maps-apps-dataviz/)（2026-12-10本文確認。実行・独立再現なし）
