# ユニット分解計画 — 背徳飯デリバリーサービス

---

## ━━ 新機能追加 ユニット計画（2026-05-10） ━━

既存ユニット構成（Unit 1〜5）を踏まえ、新機能のユニット統合方針を確認します。

---

### Question 1
**新機能（ConciergeFunction / PointsFunction / RankingFunction / CouponFunction）のユニット統合方針はどうしますか？**

A) 既存ユニットへ統合（推奨）:
   - Unit 1（Foundation）: 新インフラリソース追加（Bedrock IAM / Lambda URL / 新DynamoDBテーブル / EventBridgeルール）
   - Unit 2（Backend API）: 新Lambda関数追加（`functions/concierge/` / `functions/points/` / `functions/ranking/` / `functions/coupon/`）
   - Unit 3（consumer-web）: 新ページ追加（コンシェルジュ / ランキング）
   - Unit 4（admin-web）: 新管理ページ追加（コンシェルジュログ / 係数設定 / クーポン管理）
   - Unit 5（mobile-app）: 新スクリーン追加（コンシェルジュ / ランキング）

B) 新規ユニット2本を追加:
   - Unit 6（concierge-feature）: ConciergeFunction + concierge-history-table + 全フロントエンドのコンシェルジュUI
   - Unit 7（points-ranking-feature）: PointsFunction / RankingFunction / CouponFunction + 全DB + 全フロントエンドのポイント/ランキングUI

C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## ━━ 実行チェックリスト（回答後に実行） ━━

- [x] Question 1 の回答を分析
- [x] unit-of-work.md を更新（Unit 1〜5 それぞれに新機能追記）
- [x] unit-of-work-dependency.md を更新（Bedrock / Lambda URL / EventBridge Scheduled 追加）
- [x] unit-of-work-story-map.md を更新（FR-09〜FR-11 を各ユニットにマッピング）

---

## ━━ 初回プロジェクト分解計画（2026-05-07、参照用） ━━

---

## 実行ステップ

- [x] Step 1: アプリケーション設計・要件の分析
- [x] Step 2: ユニット分解計画作成
- [x] Step 3: ユーザー回答収集（以下の質問）
- [x] Step 4: ユニットアーティファクト生成
  - [x] unit-of-work.md
  - [x] unit-of-work-dependency.md
  - [x] unit-of-work-story-map.md
- [ ] Step 5: レビュー・承認

---

## ユニット分解に関する質問

以下の質問にお答えください。

---

## Question 1
リポジトリの構成をどうしますか？

A) モノレポ（全コンポーネントを単一リポジトリで管理 — Turborepo / npm workspaces）
B) マルチレポ（コンポーネントごとに個別リポジトリ）
C) その他（[Answer]: タグの後に説明してください）

[Answer]: A

---

## Question 2
開発の優先順位・着手順序はどうしますか？

A) バックエンドAPI優先（API固めてからフロントエンド開発）
B) Web優先（consumer-web → admin-web → mobile-app の順）
C) 並行開発（shared-lib を先行して、残りを並列で開発）
D) その他（[Answer]: タグの後に説明してください）

[Answer]: A

---

**記入が完了したら「完了しました」と教えてください。**
