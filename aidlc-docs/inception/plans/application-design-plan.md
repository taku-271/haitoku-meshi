# アプリケーション設計計画 — 背徳飯デリバリーサービス

---

## 実行ステップ

- [x] Step 1: 要件書・コンテキスト分析
- [x] Step 2: 設計計画作成
- [ ] Step 3: ユーザー回答収集（以下の質問）
- [x] Step 4: 設計アーティファクト生成
  - [x] components.md
  - [x] component-methods.md
  - [x] services.md
  - [x] component-dependency.md
  - [x] application-design.md（統合版）
- [ ] Step 5: レビュー・承認

---

## 設計判断に関する質問

以下の質問にお答えください。各 `[Answer]:` タグの後に選択肢を記入してください。

---

## Question 1
バックエンドAPIのLambda構成をどうしますか？

A) ドメインごとに別々のLambda関数（Auth Lambda / Catalog Lambda / Order Lambda / Store Lambda / Payment Lambda）
B) 単一のLambda関数 + 内部ルーティング（モノリシックLambda）
C) A を基本としつつ、関連機能はグループ化（例: Catalog+Store を同一Lambda）
D) その他（[Answer]: タグの後に説明してください）

[Answer]: A

---

## Question 2
フロントエンド（Web/Mobile）のグローバル状態管理ライブラリをどうしますか？

A) Zustand（軽量・シンプル）
B) Redux Toolkit（構造化・大規模向け）
C) React Context + useReducer（依存ゼロ）
D) その他（[Answer]: タグの後に説明してください）

[Answer]: A

---

## Question 3
WebアプリとモバイルアプリでUIコンポーネントを共有しますか？

A) 共有しない（Web: shadcn/ui など、Mobile: React Native Paper など、独立して開発）
B) ロジック層のみ共有（カスタムhooks・APIクライアントを共通ライブラリとして切り出す）
C) できるだけ共有（Tamagui 等のクロスプラットフォームUIライブラリを使用）
D) その他（[Answer]: タグの後に説明してください）

[Answer]: B

---

## Question 4
DynamoDBのテーブル設計アプローチをどうしますか？

A) シングルテーブル設計（全エンティティを1テーブルに集約、GSIで検索）
B) マルチテーブル設計（エンティティごとにテーブルを分割）
C) ハイブリッド（コアデータはシングルテーブル、大容量ログ系は別テーブル）
D) RDS Aurora Serverless v2（リレーショナルDBを希望）
E) その他（[Answer]: タグの後に説明してください）

[Answer]: C

---

## Question 5
店舗オーナー・管理者向けの管理画面はどこに配置しますか？

A) Webアプリ内に統合（同一Next.jsプロジェクト内のルートで分ける）
B) 別個のWebアプリ（管理者用Next.jsプロジェクトを分離）
C) モバイルアプリにも管理機能を含める（Web+Mobile 両方に管理UI）
D) その他（[Answer]: タグの後に説明してください）

[Answer]: B

---

**記入が完了したら「完了しました」と教えてください。**
