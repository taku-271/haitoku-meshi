# ユニット・オブ・ワーク定義 — 背徳飯デリバリーサービス

---

## リポジトリ構成

**方針**: モノレポ（Turborepo + npm workspaces）
**理由**: shared-lib の共有が容易、統一されたCI/CD、型の一貫性確保

```
haitoku-delivery/                    # モノレポルート
├── apps/
│   ├── consumer-web/                # Unit 3: Next.js 顧客向けWebアプリ
│   ├── admin-web/                   # Unit 4: Next.js 管理者向けWebアプリ
│   └── mobile-app/                  # Unit 5: React Native モバイルアプリ
├── packages/
│   └── shared-lib/                  # Unit 1の一部: 共通ロジック
├── infra/                           # Unit 1の一部: AWS CDK
├── turbo.json
├── package.json
└── .github/
    └── workflows/
```

---

## 開発順序

**方針**: バックエンドAPI優先

```
Phase 1: Unit 1 — Foundation     (shared-lib + infra-cdk)
Phase 2: Unit 2 — Backend API    (Lambda functions)
Phase 3: Unit 3 — consumer-web   (顧客向けWebアプリ)
Phase 4: Unit 4 — admin-web      (管理者向けWebアプリ)
Phase 5: Unit 5 — mobile-app     (モバイルアプリ)
```

---

## ユニット定義

---

### Unit 1: Foundation
**目的**: 全ユニットが依存する共通基盤の確立

**スコープ**:
- `packages/shared-lib/` — 共通ロジック（APIクライアント・Hooks・型定義・定数）
- `infra/` — AWS CDK インフラ定義（全AWSリソース）

**主要成果物**:
- shared-lib: TypeScript型定義、APIクライアント、カスタムHooks、バリデーション、定数
- infra-cdk: DynamoDB tables, S3, CloudFront, Cognito, API Gateway, SES, IAM roles
- **[新規] shared-lib**: `useConcierge` / `usePoints` / `useRanking` / `useCoupons` Hooks、Streaming SSE対応APIクライアント、新DTO型定義（ConciergeInputDto, PointsBalance, RankingEntry, Coupon等）
- **[新規] infra-cdk**: Amazon Bedrock IAMロール・ポリシー（ConciergeFunction用）、ConciergeFunction Lambda URL（RESPONSE_STREAMモード）、新DynamoDBテーブル（concierge-history-table / points-table / ranking-table / coupons-table）、EventBridge Scheduled Rules（週次ランキング: 月曜00:00 JST / 月次ランキング: 毎月1日00:00 JST）

**完了条件**:
- shared-lib がパッケージとしてビルド可能
- CDK スタックが `cdk synth` 成功
- 全AWSリソースが定義されている（新規テーブル・Lambda URL・Bedrock IAM含む）

**技術スタック**:
- shared-lib: TypeScript, Axios, React, Zustand
- infra-cdk: AWS CDK v2（TypeScript）

---

### Unit 2: Backend API
**目的**: 全ビジネスドメインのAPIエンドポイント実装

**スコープ**:
- `functions/auth/` — AuthFunction（Cognito連携・JWT Authorizer）
- `functions/user/` — UserFunction（プロフィール・住所）
- `functions/catalog/` — CatalogFunction（商品・カテゴリ管理）
- `functions/store/` — StoreFunction（店舗・配達エリア）
- `functions/order/` — OrderFunction（カート・注文ライフサイクル）
- `functions/payment/` — PaymentFunction（Stripe・PayPay・LINE Pay）
- **[新規]** `functions/concierge/` — ConciergeFunction（Amazon Bedrock・Lambda Response Streaming・履歴管理）
- **[新規]** `functions/points/` — PointsFunction（ポイント算出・EventBridgeイベント受信）
- **[新規]** `functions/ranking/` — RankingFunction（ランキング集計バッチ・EventBridge Scheduled）
- **[新規]** `functions/coupon/` — CouponFunction（クーポン生成・配布・管理）

**主要成果物**:
- 各Lambda関数のハンドラー実装
- API Gatewayルーティング設定（CDKで定義）
- DynamoDB アクセス層（クエリ・更新パターン）
- 決済プロバイダー統合（Stripe SDK、PayPay API、LINE Pay API）
- **[新規]** Amazon Bedrock SDK統合（`@aws-sdk/client-bedrock-runtime`、ストリーミング対応）
- **[新規]** EventBridgeイベントスキーマ（ORDER_COMPLETED イベント定義）
- **[新規]** ConciergeFunction Lambda URL ハンドラー（RESPONSE_STREAM）
- ユニットテスト（各Lambda関数）

**完了条件**:
- 全APIエンドポイントが動作
- Postmanコレクションで全エンドポイントが疎通確認済み
- **[新規]** ConciergeFunction がBedrockからのストリーミングレスポンスを返す
- **[新規]** PointsFunction がORDER_COMPLETEDイベントを受信しポイントをDynamoDBへ保存する
- **[新規]** RankingFunctionがEventBridgeトリガーで集計を実行しCouponFunctionを呼び出す
- ユニットテストがパス

**技術スタック**:
- Node.js 20.x, TypeScript
- AWS SDK v3, DynamoDB DocumentClient
- Stripe SDK, PayPay API クライアント, LINE Pay API クライアント
- **[新規]** `@aws-sdk/client-bedrock-runtime`（Bedrock Streaming）
- Jest（テスト）

---

### Unit 3: consumer-web
**目的**: 顧客向けWebアプリケーション（ブラウザ）

**スコープ**:
- `apps/consumer-web/` — Next.js プロジェクト

**主要画面**:
- ホーム（おすすめ・カテゴリ一覧）
- カタログ・商品検索・商品詳細
- カート・チェックアウト・決済
- 注文完了・注文履歴・リピート注文
- ユーザー登録・ログイン（Email / SNS）
- プロフィール・住所管理
- **[新規]** AI背徳コンシェルジュページ（疲弊度スライダー + 我慢食入力 + 歩数入力 → ストリーミング許可証表示 → メニューリンク一覧）
- **[新規]** 背徳ポイント・ランキングページ（自分のポイント残高/履歴 + 週次/月次/累計全国ランキング + 保有クーポン一覧）

**主要成果物**:
- Next.js ページ・コンポーネント実装
- Zustand ストア（カート・認証・注文）
- shared-lib hooks 統合（useConcierge / usePoints / useRanking / useCoupons 含む）
- Tailwind CSS + shadcn/ui スタイリング
- **[新規]** Streaming SSEクライアント（ConciergeFunction Lambda URL向け）
- E2Eテスト（主要フロー）

**完了条件**:
- 注文フロー（検索 → カート → 決済 → 完了）が動作
- 認証フロー（登録・ログイン）が動作
- レスポンシブデザイン対応
- **[新規]** コンシェルジュページで許可証テキストがストリーミング表示され、推薦メニューリンクが表示される
- **[新規]** ランキングページで週次・月次・累計ランキングが切り替え表示される

**技術スタック**:
- Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Zustand

---

### Unit 4: admin-web
**目的**: 店舗オーナー・管理者向けWebアプリケーション

**スコープ**:
- `apps/admin-web/` — Next.js プロジェクト（別プロジェクト）

**主要画面**:
- 店舗オーナー: 店舗情報管理・メニュー管理・注文受付・在庫管理
- 管理者（Admin）: 全店舗管理・ユーザー管理・売上ダッシュボード
- **[新規]** コンシェルジュ利用ログページ（ユーザー別リクエスト履歴・AI応答履歴の閲覧）
- **[新規]** ポイント係数設定ページ（時間帯係数・頻度係数・カロリー係数の設定フォーム）
- **[新規]** クーポン管理ページ（ランク帯別割引率設定・発行済みクーポン一覧・有効期限確認）

**主要成果物**:
- Next.js ダッシュボードページ・コンポーネント実装
- Zustand ストア（店舗・注文管理）
- shared-lib hooks 統合
- 管理用テーブル・グラフコンポーネント
- **[新規]** 管理用フォーム（係数設定・クーポン割引率設定）

**完了条件**:
- 店舗オーナーが注文を受付・管理できる
- 管理者が全店舗を管理できる
- **[新規]** コンシェルジュ利用ログが閲覧できる
- **[新規]** ポイント係数・クーポン割引率が設定・保存できる

**技術スタック**:
- Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Zustand

---

### Unit 5: mobile-app
**目的**: 顧客向けモバイルアプリケーション（iOS / Android）

**スコープ**:
- `apps/mobile-app/` — React Native + Expo プロジェクト

**主要画面**:
- consumer-web と同等の顧客向け機能
- プッシュ通知（Expo Notifications — 注文ステータス更新）
- ネイティブUIコンポーネント
- **[新規]** AI背徳コンシェルジュスクリーン（consumer-webと同等機能、ネイティブUI）
- **[新規]** 背徳ポイント・ランキングスクリーン（consumer-webと同等機能、ネイティブUI）

**主要成果物**:
- React Native スクリーン実装
- Expo Router ナビゲーション設定
- React Native Paper UIコンポーネント
- Zustand ストア（consumer-web と shared-lib 共有）
- プッシュ通知統合（Expo Notifications）
- **[新規]** Streaming SSEクライアント（React Native向け fetch streaming対応）
- **[新規]** コンシェルジュ・ランキングスクリーン（shared-lib hooks共用）

**完了条件**:
- iOS / Android シミュレーターで注文フローが動作
- プッシュ通知が受信できる
- Expo Go または実機でテスト完了
- **[新規]** コンシェルジュスクリーンで許可証テキストがストリーミング表示される
- **[新規]** ランキングスクリーンで週次・月次・累計ランキングが表示される

**技術スタック**:
- React Native 0.74+, Expo SDK 51+, TypeScript
- Expo Router, React Native Paper, Zustand
- Expo Notifications
