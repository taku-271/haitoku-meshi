# コンポーネント依存関係 — 背徳飯デリバリーサービス

---

## 依存関係マトリクス

| コンポーネント | 依存先 |
|--------------|--------|
| consumer-web | shared-lib, API Gateway |
| admin-web | shared-lib, API Gateway |
| mobile-app | shared-lib, API Gateway |
| shared-lib | API Gateway (HTTP) |
| API Gateway | AuthFunction, UserFunction, CatalogFunction, StoreFunction, OrderFunction, PaymentFunction |
| AuthFunction | Amazon Cognito |
| UserFunction | DynamoDB (users table), AuthFunction (認可) |
| CatalogFunction | DynamoDB (core table), S3 (images), AuthFunction (認可) |
| StoreFunction | DynamoDB (core table), AuthFunction (認可) |
| OrderFunction | DynamoDB (core table), CatalogFunction, StoreFunction, PaymentFunction, SES |
| PaymentFunction | DynamoDB (payments table), Stripe API, PayPay API, LINE Pay API, OrderFunction (callback) |
| infra-cdk | 全AWSリソース（Lambda, API GW, Cognito, DynamoDB, S3, CF, SES） |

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
    |-- POST /payments/*   --> [PaymentFunction] --> Stripe/PayPay/LINE
    v
[OrderFunction] <-- Webhook -- [PaymentFunction]
    |
    v
[SES] --> メール送信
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
```

---

## 通信パターン

| パターン | 使用箇所 |
|---------|---------|
| **同期 REST (HTTPS)** | フロントエンド → API Gateway → Lambda |
| **非同期 Webhook** | Stripe / PayPay / LINE Pay → PaymentFunction |
| **非同期 EventBridge** | OrderFunction → NotificationService（将来対応） |
| **Cognito Trigger** | ユーザー登録・確認 → AuthFunction |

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
