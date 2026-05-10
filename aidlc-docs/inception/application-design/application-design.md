# アプリケーション設計（統合版）— 背徳飯デリバリーサービス

---

## 1. 設計概要

### アーキテクチャ方針

| 項目 | 決定内容 |
|------|---------|
| **バックエンド** | AWS Lambda（ドメインごとに分割） + API Gateway |
| **フロントエンド (Web顧客)** | Next.js 14（TypeScript、Tailwind CSS、shadcn/ui） |
| **フロントエンド (Web管理)** | Next.js 14（別プロジェクト） |
| **モバイル** | React Native + Expo（iOS / Android） |
| **状態管理** | Zustand（全フロントエンド共通） |
| **コード共有** | shared-lib（ロジック層のみ: Hooks, API Client, 型定義） |
| **データベース** | DynamoDB ハイブリッド（core-table: シングルテーブル / payments-table: 別テーブル） |
| **認証** | Amazon Cognito（Email + Google / LINE フェデレーション） |
| **決済** | Stripe + PayPay API + LINE Pay API |
| **インフラ** | AWS CDK（TypeScript） |

---

## 2. コンポーネント一覧

### バックエンド（Lambda Functions）

| コンポーネント | 役割 | エンドポイント |
|--------------|------|-------------|
| **AuthFunction** | 認証・認可（Cognito連携、JWT検証） | `/auth/*` |
| **UserFunction** | ユーザープロフィール・住所管理 | `/users/*` |
| **CatalogFunction** | 商品・カテゴリ管理、検索 | `/catalog/*` |
| **StoreFunction** | 店舗情報・配達エリア管理 | `/stores/*` |
| **OrderFunction** | カート・注文ライフサイクル管理 | `/orders/*`, `/cart/*` |
| **PaymentFunction** | 決済処理・Webhook管理 | `/payments/*` |

### フロントエンド

| コンポーネント | 役割 | 対象ユーザー |
|--------------|------|------------|
| **consumer-web** | 商品閲覧・注文・履歴管理 | 顧客（ブラウザ） |
| **admin-web** | 店舗・メニュー・注文管理 | 店舗オーナー・管理者 |
| **mobile-app** | 商品閲覧・注文・履歴管理 | 顧客（iOS/Android） |

### 共有・インフラ

| コンポーネント | 役割 |
|--------------|------|
| **shared-lib** | API Client, Hooks, 型定義（Web/Mobile共通） |
| **infra-cdk** | 全AWSリソース定義（CDK） |

---

## 3. サービス一覧

| サービス | 役割 |
|---------|------|
| **OrderOrchestrationService** | 注文フロー全体の調整（在庫確認 → 決済 → ステータス更新） |
| **StoreManagementService** | 店舗登録・メニュー管理の調整 |
| **AuthorizationService** | RBAC（Lambda Authorizer） |
| **NotificationService** | メール通知（SES） |

---

## 4. アーキテクチャ図

```
[顧客]                  [店舗オーナー / 管理者]
   |                              |
[consumer-web]  [mobile-app]  [admin-web]
        \           |           /
         \     [shared-lib]    /
          \    API Client     /
           \   Hooks / Types /
            \_______________/
                    |
              [API Gateway]
                    |
         [Lambda Authorizer]
         (AuthFunction - JWT検証)
                    |
    +---------------+---------------+
    |       |       |       |       |
[Auth] [User] [Catalog] [Store] [Order] [Payment]
  |      |       |         |       |       |
  +------+-------+---------+-------+-------+
                    |
            [Amazon Cognito]
            [DynamoDB core-table]
            [DynamoDB payments-table]
            [S3 + CloudFront]
            [Amazon SES]
            [Stripe / PayPay / LINE Pay]
```

---

## 5. 主要設計決定と根拠

| 決定 | 根拠 |
|------|------|
| Lambda ドメイン分割 | 独立したスケーリング、明確な責務分離、将来の個別デプロイ |
| DynamoDB ハイブリッド | コアデータはシングルテーブルで効率化、決済ログは別テーブルでコスト最適化 |
| shared-lib（ロジック層のみ） | UIは各プラットフォームに最適化、ビジネスロジック・API呼び出しを重複排除 |
| admin-web 別プロジェクト | セキュリティ境界の明確化、独立したデプロイ・スケール |
| Zustand | 軽量かつシンプル、React Native 対応、Redux より低ボイラープレート |

---

## 6. 参照ドキュメント

- [コンポーネント詳細](./components.md)
- [コンポーネントメソッド](./component-methods.md)
- [サービス定義](./services.md)
- [依存関係・データフロー](./component-dependency.md)
