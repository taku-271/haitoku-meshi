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

---

## 非同期処理パターン

| イベント | トリガー | ハンドラー |
|---------|---------|----------|
| 決済完了 | PaymentFunction Webhook | OrderFunction → NotificationService |
| 注文ステータス更新 | OrderFunction | NotificationService（メール） |
| 店舗登録 | StoreManagementService | AuthorizationService（Cognito グループ追加） |
