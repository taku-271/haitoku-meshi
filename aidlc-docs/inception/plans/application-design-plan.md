# アプリケーション設計計画 — 背徳飯デリバリーサービス

---

## ━━ 新機能追加 設計判断質問（2026-05-10） ━━

既存アーキテクチャ（Lambda分割・DynamoDB・EventBridge）を踏まえ、  
新機能「AI背徳コンシェルジュ」「背徳ポイント＆ランキング」の設計判断を確認します。  
各質問の `[Answer]:` タグの後に回答を記入してください。

---

### Question 1
**新機能のLambda構成をどうしますか？**

A) ドメイン別3分割: `ConciergeFunciton`（AI推薦）/ `PointsFunction`（ポイント管理）/ `RankingFunction`（集計・クーポン配布）
B) コンシェルジュ独立 + ポイント/ランキング統合: `ConciergeFunction` / `PointsRankingFunction`
C) 全機能を既存Lambdaへ統合（例: OrderFunctionにポイント処理を追加）
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 2
**背徳ポイント算出のタイミングはどうしますか？**

A) 非同期（EventBridge）: OrderFunction が注文完了イベントを発火 → PointsFunction が非同期で受信しポイント計算（注文完了レスポンスに遅延なし）
B) 同期: OrderFunction の `placeOrder` 処理内で PointsFunction を直接呼び出す（注文確定と同時にポイント付与）
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 3
**AIコンシェルジュのBedrock呼び出し方式はどうしますか？**

A) 同期レスポンス（ブロッキング）: LambdaがBedrock APIをInvokeし、完全なレスポンスが返るまで待機してからフロントエンドに返す（最大3〜5秒）
B) ストリーミングレスポンス: Lambda Response Streamingを使用してBedrockの出力をリアルタイムでフロントエンドに流す（逐次表示でUX向上）
C) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 4
**ランキング集計・クーポン配布のLambdaトリガーはどうしますか？**

A) EventBridge Scheduled Rule のみ（週次・月次の自動バッチ）: RankingFunctionがポイント集計 + ランキング生成 + クーポン配布を一括実行
B) 集計と配布を分離: EventBridge → RankingFunction（集計のみ）→ 完了後に CouponFunction（配布のみ）を呼び出す
C) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## ━━ 実行チェックリスト（回答後に実行） ━━

- [x] Question 1〜4 の回答を分析・矛盾チェック
- [x] components.md を更新（新コンポーネント追加）
- [x] component-methods.md を更新（新メソッド追加）
- [x] services.md を更新（新サービス追加）
- [x] component-dependency.md を更新（新依存関係追加）
- [x] application-design.md を更新（統合サマリー更新）

---

## ━━ 初回プロジェクト設計計画（2026-05-07、参照用） ━━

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
