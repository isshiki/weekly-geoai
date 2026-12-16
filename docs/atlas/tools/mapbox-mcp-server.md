---
layout: default
title: Mapbox MCP Server
category: tools
updated: 2026-12-16
---

# Mapbox MCP Server

Mapbox MCP Serverは、AIエージェントから場所の検索や経路計算、図形の計算などを呼び出す接続口である。地図サービスの契約や認証の代わりではなく、会話で指示した作業をMapboxの機能へつなぐ。

## 使いどころと具体例

2026年12月3日の公式発表は、Notionのカスタムエージェントから利用する例を示した。会議場所の移動時間を予定と組み合わせたり、訪問先の一覧から配送の計画案を作ったりできる。公式記事の例は利用場面の説明であり、独立した導入効果の測定ではない。

住所が不足する行を勝手に補わず確認し、経路の提案とカレンダーなどへの書き込みを分けると、誤った予定を確定する前に点検できる。

[Claude向けコネクター](https://www.mapbox.com/blog/introducing-the-mapbox-connector-for-claude)では、複数店舗から車で20分以内に行ける範囲を地図で比べられる。これは移動条件から求めた範囲で、実際の来店客の居住地は別に調べる必要がある。ClaudeやClaude Codeから接続する際にMapboxアカウントでサインインする。無料アカウントを作成できるが、利用量に応じた料金は個別に確認する（2026-12-16公式記事確認、接続未検証）。

## 選ぶとき・使うときの確認点

| 機能 | 確認する条件 |
| --- | --- |
| 場所検索・ジオコーディング・経路・所要時間 | MapboxのAPIトークンが必要。利用量・料金・データ利用条件を確認する |
| 距離・バッファー・重心・面積などの純粋な図形計算 | 公式記事はトークン不要と説明。外部サービスを使う機能と分ける |
| Notion側での接続 | 利用できるエージェントと権限を確認する。本ページではプラン条件を未確認 |

MCPで利用できることは、誰でも無料で全機能を利用できることを意味しない。接続や経路の実行は未検証。地図表示だけでなく、住所・移動条件・入力データの時点も確認する。

## 次に読む

- [Mapbox CLI](mapbox-cli.md)：コマンドから開発・管理する道具。
- [CARTO MCP Server](carto-mcp-server.md)：分析基盤をAIから操作する別の構成。
- [AIに使ってもらう地理空間開発](../methods/ai-ready-geospatial-development.md)：知識を渡すSkillsと操作するツールの分担。

## 出典

- [Mapbox is now available for Notion agents](https://www.mapbox.com/blog/mapbox-is-now-available-for-notion-agents)（2026-12-03公開、2026-12-04本文確認）
