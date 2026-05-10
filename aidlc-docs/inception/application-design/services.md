# サービス定義 — 背徳飯デリバリーサービス

---

## サービス一覧

### OrderOrchestrationService
- **目的**: 注文フロー全体のオーケストレーション
- **責務**:
  - カート確定 → 在庫チェック → 配達エリア確認 → 決済セッション生成 → 注文作成 の一連フローを管理
  - 決済完了後のステータス更新とメール送信の連携
  - 注文キャンセル時のロールバック処理調整
- **連携コンポーネント**: OrderFunction, CatalogFunction, StoreFunction, PaymentFunction, SES（メール）

**注文フロー:**
```
顧客: カート確定
  → OrderFunction: 在庫・エリア確認リクエスト
  → CatalogFunction: 在庫確認
  → StoreFunction: 配達エリア確認
  → PaymentFunction: 決済セッション生成
  → [顧客: 決済実行]
  → PaymentFunction: Webhook受信 → 決済確認
  → OrderFunction: 注文ステータス「受付」に更新
  → SES: 注文確認メール送信
```

### StoreManagementService
- **目的**: 店舗・メニュー管理のオーケストレーション
- **責務**:
  - 店舗登録時の初期設定（Cognito グループ追加、デフォルト設定）
  - メニュー一括インポート・エクスポート
  - 店舗閉店時の関連データクリーンアップ
- **連携コンポーネント**: StoreFunction, CatalogFunction, AuthFunction

### AuthorizationService
- **目的**: ロールベースアクセス制御（RBAC）の管理
- **責務**:
  - ユーザーロール判定（Consumer / StoreOwner / Admin）
  - API Gateway Lambda Authorizer としての認証・認可
  - Cognito グループ管理（store-owners / admins）
- **連携コンポーネント**: AuthFunction, Cognito

### NotificationService
- **目的**: メール通知の管理
- **責務**:
  - 注文確認メール送信
  - 注文ステータス変更通知メール送信
  - パスワードリセットメール（Cognito 標準機能 + カスタムテンプレート）
- **連携コンポーネント**: SES, EventBridge

---

## サービス間インタラクション図

```
顧客リクエスト
      |
      v
API Gateway
      |
      +-- AuthorizationService（Lambda Authorizer）
      |         |
      |    [認可済みリクエスト]
      |
      +-- OrderOrchestrationService
      |         |
      |         +-- OrderFunction
      |         +-- CatalogFunction
      |         +-- StoreFunction
      |         +-- PaymentFunction
      |         +-- NotificationService
      |
      +-- StoreManagementService
                |
                +-- StoreFunction
                +-- CatalogFunction
                +-- AuthorizationService
```

### ConciergeService
- **目的**: AI推薦フローのオーケストレーション
- **責務**:
  - ユーザー入力受信 → 履歴ロード → Bedrockプロンプト構築 → ストリーミング呼び出し → 履歴保存 → 推薦商品リンク付与
  - Bedrockのレスポンスをパースして商品カテゴリ・キーワードを抽出し CatalogFunction へ検索リクエスト
  - ストリーミング応答とメニューリンクを合わせてフロントエンドへ返す
- **連携コンポーネント**: ConciergeFunciton, CatalogFunction, DynamoDB（concierge-history-table）, Amazon Bedrock

**コンシェルジュフロー:**
```
顧客: 疲弊度・我慢食・歩数を入力
  → ConciergeFunction: 履歴取得（concierge-history-table）
  → ConciergeFunction: Bedrockプロンプト構築（入力 + 過去履歴）
  → Amazon Bedrock: ストリーミング推薦テキスト生成
  → ConciergeFunction（並行）: Bedrockレスポンスをストリーミングでフロントへ送信
  → ConciergeFunction（並行）: CatalogFunctionで推薦商品を検索・リンク生成
  → ConciergeFunction: 入力履歴をDynamoDBへ保存
  → フロントエンド: 許可証テキスト + メニューリンクを表示
```

### PointsRankingService
- **目的**: ポイント算出・ランキング集計・クーポン配布フローのオーケストレーション
- **責務**:
  - 注文完了イベント受信 → ポイント計算 → 保存
  - 定期バッチ: ランキング集計 → スナップショット保存 → クーポン配布 → 通知
- **連携コンポーネント**: PointsFunction, RankingFunction, CouponFunction, NotificationService, EventBridge

**ポイント付与フロー:**
```
OrderFunction: 注文確定
  → EventBridge: ORDER_COMPLETED イベント発火
  → PointsFunction: イベント受信
  → PointsFunction: ポイント算出（時間帯係数×頻度係数×カロリー係数）
  → DynamoDB（points-table）: ポイント保存
```

**ランキング集計・クーポン配布フロー:**
```
EventBridge Scheduled Rule（週次/月次）
  → RankingFunction: ポイント集計 + ランキングスナップショット生成
  → DynamoDB（ranking-table）: スナップショット保存
  → CouponFunction: ランク帯別クーポン生成・配布
  → DynamoDB（coupons-table）: クーポン保存
  → NotificationService（SES）: クーポン獲得メール送信
```

---

## サービス間インタラクション図

```
顧客リクエスト
      |
      v
API Gateway
      |
      +-- AuthorizationService（Lambda Authorizer）
      |         |
      |    [認可済みリクエスト]
      |
      +-- OrderOrchestrationService
      |         |
      |         +-- OrderFunction → EventBridge（ORDER_COMPLETED）
      |         +-- CatalogFunction
      |         +-- StoreFunction
      |         +-- PaymentFunction
      |         +-- NotificationService
      |
      +-- ConciergeService
      |         |
      |         +-- ConciergeFunction（Lambda URL / Streaming）
      |         +-- Amazon Bedrock
      |         +-- CatalogFunction（商品リンク取得）
      |
      +-- StoreManagementService
      |         |
      |         +-- StoreFunction
      |         +-- CatalogFunction
      |         +-- AuthorizationService

EventBridge（ORDER_COMPLETED）
      |
      +-- PointsRankingService
                |
                +-- PointsFunction（ポイント算出・保存）

EventBridge（Scheduled: 週次/月次）
      |
      +-- PointsRankingService
                |
                +-- RankingFunction（集計・スナップショット）
                +-- CouponFunction（クーポン生成・配布）
                +-- NotificationService（クーポン獲得メール）
```

---

## 非同期処理パターン

| イベント | トリガー | ハンドラー |
|---------|---------|----------|
| 決済完了 | PaymentFunction Webhook | OrderFunction → NotificationService |
| 注文ステータス更新 | OrderFunction | NotificationService（メール） |
| 店舗登録 | StoreManagementService | AuthorizationService（Cognito グループ追加） |
| 注文完了（新規） | OrderFunction → EventBridge | PointsFunction（ポイント算出） |
| 週次ランキング集計（新規） | EventBridge Scheduled（月曜00:00 JST） | RankingFunction → CouponFunction |
| 月次ランキング集計（新規） | EventBridge Scheduled（毎月1日00:00 JST） | RankingFunction → CouponFunction |
| クーポン配布完了（新規） | CouponFunction | NotificationService（クーポン獲得メール） |
