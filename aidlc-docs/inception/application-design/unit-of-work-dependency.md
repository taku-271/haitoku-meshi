# ユニット依存関係 — 背徳飯デリバリーサービス

---

## 依存関係マトリクス

| ユニット | 依存先ユニット | 依存タイプ |
|---------|-------------|----------|
| Unit 1: Foundation | なし | — |
| Unit 2: Backend API | Unit 1（infra-cdk のリソースARN/エンドポイント） | ビルド時 |
| Unit 3: consumer-web | Unit 1（shared-lib）、Unit 2（APIエンドポイント） | ビルド時 + 実行時 |
| Unit 4: admin-web | Unit 1（shared-lib）、Unit 2（APIエンドポイント） | ビルド時 + 実行時 |
| Unit 5: mobile-app | Unit 1（shared-lib）、Unit 2（APIエンドポイント） | ビルド時 + 実行時 |

---

## ビルド順序

```
Unit 1 (Foundation)
    |
    +-- [shared-lib ビルド]
    +-- [infra-cdk デプロイ] → AWSリソース生成 → エンドポイントURL・ARN出力
    |
    v
Unit 2 (Backend API)
    [Lambda関数ビルド・デプロイ]
    [APIエンドポイント疎通確認]
    |
    +--------+--------+
    v        v        v
Unit 3   Unit 4   Unit 5
(consumer) (admin) (mobile)
[並行開発可能]
```

---

## インターフェース契約

### Unit 1 → Unit 2, 3, 4, 5
| 提供するもの | 内容 |
|------------|------|
| TypeScript 型定義 | DTO型（MenuItem, Order, Store, User 等） |
| APIクライアント | `createApiClient()` — 認証ヘッダー付きAxiosインスタンス |
| カスタムHooks | `useAuth()`, `useCart()`, `useOrders()` 等 |
| 定数・Enum | `OrderStatus`, `PaymentMethod`, `Category` 等 |
| CDK Outputs | API Gateway URL, Cognito Pool ID/Client ID |

### Unit 2 → Unit 3, 4, 5
| 提供するもの | 内容 |
|------------|------|
| REST API | OpenAPI仕様準拠のエンドポイント群 |
| 認証 | Cognito JWT トークン検証 |
| Webhookエンドポイント | 決済プロバイダー用（外部からのみアクセス） |

---

## 並行開発可能な組み合わせ

| フェーズ | 並行可能ユニット | 前提条件 |
|---------|--------------|---------|
| Phase 1 | Unit 1のみ | なし |
| Phase 2 | Unit 2のみ | Unit 1完了 |
| Phase 3 | Unit 3 + Unit 4 + Unit 5 | Unit 2のAPIスキーマ確定後 |

> **実際の開発では**: Unit 2の実装中に Unit 3/4/5 の開発を開始できます。
> APIのモックデータ（MSW等）を使えば、Unit 2完成前でもフロントエンド開発を進められます。

---

## 外部依存関係

| サービス | 使用ユニット | 用途 |
|---------|------------|------|
| Amazon Cognito | Unit 1 (設定), Unit 2 (認証) | ユーザー認証・管理 |
| DynamoDB | Unit 1 (定義), Unit 2 (利用) | データ永続化 |
| S3 + CloudFront | Unit 1 (定義), Unit 2/3/4 (利用) | 画像ストレージ・配信 |
| Amazon SES | Unit 1 (設定), Unit 2 (利用) | メール送信 |
| Stripe API | Unit 2 | クレジットカード決済 |
| PayPay API | Unit 2 | PayPay決済 |
| LINE Pay API | Unit 2 | LINE Pay決済 |
| Google OAuth | Unit 1 (Cognito設定) | SNSログイン |
| LINE Login | Unit 1 (Cognito設定) | SNSログイン |
| **Amazon Bedrock** 🆕 | Unit 1 (IAM定義), Unit 2 (ConciergeFunction利用) | AI推薦テキスト生成（Claude） |
| **EventBridge Scheduled** 🆕 | Unit 1 (ルール定義), Unit 2 (RankingFunctionトリガー) | 週次・月次ランキング集計バッチ |
| **Lambda URL** 🆕 | Unit 1 (設定), Unit 2/3/5 (利用) | ConciergeFunction Response Streaming |
