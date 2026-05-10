# コンポーネント依存関係 — 背徳飯デリバリーサービス

---

## 依存関係マトリクス

| コンポーネント | 依存先 |
|--------------|--------|
| consumer-web | shared-lib, API Gateway, ConciergeFunction Lambda URL（Streaming） |
| admin-web | shared-lib, API Gateway |
| mobile-app | shared-lib, API Gateway, ConciergeFunction Lambda URL（Streaming） |
| shared-lib | API Gateway (HTTP), ConciergeFunction Lambda URL (Streaming SSE) |
| API Gateway | AuthFunction, UserFunction, CatalogFunction, StoreFunction, OrderFunction, PaymentFunction, PointsFunction, RankingFunction, CouponFunction |
| AuthFunction | Amazon Cognito |
| UserFunction | DynamoDB (core table), AuthFunction (認可) |
| CatalogFunction | DynamoDB (core table), S3 (images), AuthFunction (認可) |
| StoreFunction | DynamoDB (core table), AuthFunction (認可) |
| OrderFunction | DynamoDB (core table), CatalogFunction, StoreFunction, PaymentFunction, SES, EventBridge（ORDER_COMPLETED発火） |
| PaymentFunction | DynamoDB (payments table), Stripe API, PayPay API, LINE Pay API, OrderFunction (callback) |
| ConciergeFunction | DynamoDB (concierge-history-table), Amazon Bedrock, CatalogFunction（商品検索） |
| PointsFunction | DynamoDB (points-table), EventBridge（ORDER_COMPLETEDサブスクライブ） |
| RankingFunction | DynamoDB (points-table, ranking-table), EventBridge（Scheduledトリガー）, CouponFunction |
| CouponFunction | DynamoDB (coupons-table, ranking-table), NotificationService（SES） |
| infra-cdk | 全AWSリソース（Lambda, API GW, Cognito, DynamoDB, S3, CF, SES, Bedrock, EventBridge, Lambda URL） |

---

## データフロー図

### 顧客注文フロー

```
[consumer-web / mobile-app]
    |  shared-lib (useCart, useOrders, usePayment)
    v
[API Gateway]
    |-- GET /catalog/*     --> [CatalogFunction] --> DynamoDB (core)
    |-- GET /stores/*      --> [StoreFunction]   --> DynamoDB (core)
    |-- POST /cart/*       --> [OrderFunction]   --> DynamoDB (core)
    |-- POST /orders       --> [OrderFunction]   --> DynamoDB (core)
    |                                             --> [PaymentFunction]
    |                                             --> EventBridge（ORDER_COMPLETED）
    |-- POST /payments/*   --> [PaymentFunction] --> Stripe/PayPay/LINE
    v
[OrderFunction] <-- Webhook -- [PaymentFunction]
    |
    v
[SES] --> メール送信

EventBridge（ORDER_COMPLETED）
    v
[PointsFunction] --> DynamoDB (points-table)
```

### AIコンシェルジュフロー（新規）

```
[consumer-web / mobile-app]
    |  shared-lib (useConcierge → Streaming SSE)
    v
[ConciergeFunction Lambda URL（RESPONSE_STREAM）]
    |-- DynamoDB (concierge-history-table) → 過去履歴取得
    |-- Amazon Bedrock（Claude）          → ストリーミング推薦生成
    |-- CatalogFunction                   → 推薦商品リンク取得
    v
[フロントエンド] ← Streaming response（許可証テキスト + メニューリンク）
```

### ランキング集計・クーポン配布フロー（新規）

```
EventBridge Scheduled（週次/月次）
    v
[RankingFunction]
    |-- DynamoDB (points-table)   --> ポイント集計
    |-- DynamoDB (ranking-table)  --> スナップショット保存
    v
[CouponFunction]
    |-- DynamoDB (coupons-table)  --> クーポン保存
    |-- [NotificationService/SES] --> クーポン獲得メール
```

### 店舗管理フロー

```
[admin-web]
    |  shared-lib (API client)
    v
[API Gateway]
    |-- POST /stores       --> [StoreFunction]   --> DynamoDB (core)
    |-- POST /catalog/*    --> [CatalogFunction] --> DynamoDB (core)
    |                                             --> S3 (image upload)
    |-- GET /orders (店舗) --> [OrderFunction]   --> DynamoDB (core)
    |-- PUT /orders/status --> [OrderFunction]   --> DynamoDB (core)
    |                                             --> [SES] メール通知
    |-- GET /concierge/logs--> [ConciergeFunction]--> DynamoDB (concierge-history)
    |-- PUT /points/settings->[PointsFunction]   --> DynamoDB (points-table)
    |-- GET/PUT /coupons/* --> [CouponFunction]  --> DynamoDB (coupons-table)
```

---

## 通信パターン

| パターン | 使用箇所 |
|---------|---------|
| **同期 REST (HTTPS)** | フロントエンド → API Gateway → Lambda |
| **非同期 Webhook** | Stripe / PayPay / LINE Pay → PaymentFunction |
| **非同期 EventBridge（イベント駆動）** | OrderFunction → PointsFunction（ORDER_COMPLETED） |
| **非同期 EventBridge（スケジュール）** | 週次/月次 → RankingFunction → CouponFunction |
| **Cognito Trigger** | ユーザー登録・確認 → AuthFunction |
| **Lambda Response Streaming** | ConciergeFunction Lambda URL → フロントエンド（SSE） |
| **Lambda 直接呼び出し（SDK）** | RankingFunction → CouponFunction（集計完了後） |

---

## DynamoDB テーブル設計（概要）

### core-table（シングルテーブル設計）
エンティティ: User, Store, MenuItem, Order, CartSession, Address

| PK | SK | GSI1PK | GSI1SK | データ |
|----|-----|--------|--------|--------|
| USER#userId | PROFILE | — | — | ユーザープロフィール |
| USER#userId | ADDR#addressId | — | — | 住所 |
| STORE#storeId | INFO | STATUS#open | STORE#storeId | 店舗情報 |
| STORE#storeId | ITEM#itemId | CAT#category | ITEM#itemId | メニュー商品 |
| ORDER#orderId | INFO | USER#userId | TS#timestamp | 注文情報 |
| CART#userId | ITEM#cartItemId | — | — | カートアイテム |

### payments-table（別テーブル — 高頻度ログ）
エンティティ: Payment, PaymentLog, WebhookLog

| PK | SK | データ |
|----|-----|--------|
| PAY#paymentId | INFO | 決済情報 |
| PAY#paymentId | LOG#timestamp | 決済ログ |
| WEBHOOK#provider | TS#timestamp | Webhookログ |

### concierge-history-table（新規 — コンシェルジュ履歴）
エンティティ: ConciergeSession

| PK | SK | データ |
|----|-----|--------|
| USER#userId | HISTORY#timestamp | 入力値（疲弊度・我慢食・歩数）・AIレスポンス・推薦商品IDリスト |

### points-table（新規 — 背徳ポイント）
エンティティ: PointsEvent, PointsBalance

| PK | SK | GSI1PK | GSI1SK | データ |
|----|-----|--------|--------|--------|
| USER#userId | POINTS#timestamp | — | — | ポイントイベント（付与・失効）|
| USER#userId | BALANCE | — | — | ポイント残高サマリー |

### ranking-table（新規 — ランキングスナップショット）
エンティティ: RankingEntry

| PK | SK | データ |
|----|-----|--------|
| RANKING#weekly#2026-W20 | RANK#0001#userId | ポイント数・ランク |
| RANKING#monthly#2026-05 | RANK#0001#userId | ポイント数・ランク |
| RANKING#alltime | RANK#0001#userId | 累計ポイント・ランク |

### coupons-table（新規 — クーポン）
エンティティ: Coupon, CouponSettings

| PK | SK | データ |
|----|-----|--------|
| COUPON#couponId | INFO | クーポン詳細（ユーザー・割引率・有効期限・使用状況） |
| USER#userId | COUPON#couponId | ユーザー別クーポン参照 |
| SETTINGS#ranking | TIER#1 | ランク帯別割引率設定 |

---

## レイヤー構造

```
[Presentation Layer]
  consumer-web (Next.js)
  admin-web (Next.js)
  mobile-app (React Native)
          |
[Shared Logic Layer]
  shared-lib (Hooks, API Client, Types)
          |
[API Layer]
  API Gateway + Lambda Authorizer (AuthFunction)
          |
[Domain Layer — Lambda Functions]
  UserFunction | CatalogFunction | StoreFunction
  OrderFunction | PaymentFunction | AuthFunction
          |
[Data Layer]
  DynamoDB (core-table) | DynamoDB (payments-table)
  S3 (images) | Cognito (auth) | SES (email)
```
