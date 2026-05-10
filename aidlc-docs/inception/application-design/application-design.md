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
| **ConciergeFunction** 🆕 | AI推薦（Bedrock Streaming）・履歴管理 | Lambda URL（Streaming） |
| **PointsFunction** 🆕 | 背徳ポイント算出・残高管理 | `/points/*` + EventBridge |
| **RankingFunction** 🆕 | ランキング集計バッチ | `/rankings/*` + EventBridge Scheduled |
| **CouponFunction** 🆕 | クーポン生成・配布・管理 | `/coupons/*` |

### フロントエンド

| コンポーネント | 役割 | 対象ユーザー |
|--------------|------|------------|
| **consumer-web** | 商品閲覧・注文・AIコンシェルジュ・ランキング | 顧客（ブラウザ） |
| **admin-web** | 店舗・メニュー・注文管理・コンシェルジュログ・ポイント係数・クーポン管理 | 店舗オーナー・管理者 |
| **mobile-app** | 商品閲覧・注文・AIコンシェルジュ・ランキング | 顧客（iOS/Android） |

### 共有・インフラ

| コンポーネント | 役割 |
|--------------|------|
| **shared-lib** | API Client, Hooks（useConcierge/usePoints/useRanking/useCoupons追加）, 型定義 |
| **infra-cdk** | 全AWSリソース定義（Bedrock/Lambda URL/新DynamoDBテーブル/EventBridge追加） |

---

## 3. サービス一覧

| サービス | 役割 |
|---------|------|
| **OrderOrchestrationService** | 注文フロー全体の調整（在庫確認 → 決済 → ステータス更新 → ORDER_COMPLETEDイベント発火） |
| **StoreManagementService** | 店舗登録・メニュー管理の調整 |
| **AuthorizationService** | RBAC（Lambda Authorizer） |
| **NotificationService** | メール通知（SES） |
| **ConciergeService** 🆕 | 履歴ロード → Bedrock呼び出し → Streaming → 商品リンク付与 → 履歴保存 |
| **PointsRankingService** 🆕 | ポイント算出 / ランキング集計 / クーポン配布のオーケストレーション |

---

## 4. アーキテクチャ図

```
[顧客]                          [店舗オーナー / 管理者]
   |                                      |
[consumer-web]  [mobile-app]          [admin-web]
        \           |                    /
         \     [shared-lib]             /
          \  API Client / Hooks / Types /
           \_____________________________/
                    |                  |
              [API Gateway]     [Lambda URL（Streaming）]
                    |                  |
         [Lambda Authorizer]   [ConciergeFunction]
         (AuthFunction)               |
                    |          [Amazon Bedrock]
    +---------------+---------+
    |       |       |    |    |    |    |    |
[Auth][User][Cat][Store][Order][Pay][Points][Ranking][Coupon]
                              |         |      |        |
                         EventBridge PointsDB RankingDB CouponsDB
                              |
                         [PointsFunction]

EventBridge Scheduled ──→ [RankingFunction] ──→ [CouponFunction]
                                                       |
                                                [NotificationService/SES]
```

---

## 5. 主要設計決定と根拠

| 決定 | 根拠 |
|------|------|
| Lambda ドメイン分割 | 独立したスケーリング、明確な責務分離、将来の個別デプロイ |
| DynamoDB ハイブリッド | コアデータはシングルテーブルで効率化、各新機能は専用テーブルで独立管理 |
| shared-lib（ロジック層のみ） | UIは各プラットフォームに最適化、ビジネスロジック・API呼び出しを重複排除 |
| admin-web 別プロジェクト | セキュリティ境界の明確化、独立したデプロイ・スケール |
| Zustand | 軽量かつシンプル、React Native 対応、Redux より低ボイラープレート |
| Lambda Response Streaming（コンシェルジュ） | Bedrockの2〜5秒レイテンシをUX劣化なしに解消。逐次表示で"許可証が書かれていく"演出効果 |
| EventBridgeでのポイント非同期計算 | 注文完了レスポンスに遅延を与えない。ポイント計算の失敗が注文フローに影響しない |
| RankingFunction→CouponFunction Lambda直接呼び出し | 集計完了を確実にトリガー条件とするため。EventBridgeより実行順序保証が明確 |

---

## 6. 参照ドキュメント

- [コンポーネント詳細](./components.md)
- [コンポーネントメソッド](./component-methods.md)
- [サービス定義](./services.md)
- [依存関係・データフロー](./component-dependency.md)
