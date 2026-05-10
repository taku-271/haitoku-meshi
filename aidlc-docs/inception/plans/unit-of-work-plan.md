# ユニット分解計画 — 背徳飯デリバリーサービス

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
