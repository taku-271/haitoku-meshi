# コンポーネント定義 — 背徳飯デリバリーサービス

---

## バックエンド — Lambda Functions（ドメイン分割）

### AuthFunction
- **目的**: 認証・認可の管理
- **責務**:
  - Cognito User Pool トリガー処理（Pre SignUp / Post Confirmation）
  - JWTトークン検証ミドルウェア（API Gateway Authorizer として機能）
  - SNSログイン（Google / LINE）のフェデレーション連携
  - パスワードリセットフロー
- **API エンドポイント**: `/auth/*`

### UserFunction
- **目的**: ユーザープロフィール・住所管理
- **責務**:
  - ユーザープロフィールの取得・更新
  - 配達先住所の登録・編集・削除（複数住所対応）
  - デフォルト住所の設定
- **API エンドポイント**: `/users/*`

### CatalogFunction
- **目的**: メニュー・商品カタログ管理
- **責務**:
  - 商品（MenuItem）の CRUD
  - カテゴリ管理（深夜系・ジャンク系・ガッツリ系・その他）
  - 商品検索・フィルタリング（カテゴリ・キーワード・価格帯）
  - 商品の在庫状態管理（販売中 / 売り切れ）
  - 商品画像URLの管理（S3参照）
- **API エンドポイント**: `/catalog/*`

### StoreFunction
- **目的**: 店舗情報・配達エリア管理
- **責務**:
  - 店舗の CRUD（登録・情報更新・削除）
  - 営業時間・休業日の設定
  - 配達エリア（郵便番号リスト）の管理
  - 配達エリア確認（顧客住所との照合）
  - 店舗ステータス管理（営業中 / 準備中 / 休業）
- **API エンドポイント**: `/stores/*`

### OrderFunction
- **目的**: カート・注文ライフサイクル管理
- **責務**:
  - ショッピングカートの操作（商品追加・削除・数量変更）
  - 注文確定（カート → 注文変換）
  - 注文ステータス管理（受付 / 調理中 / 配達中 / 完了 / キャンセル）
  - 注文履歴の取得
  - リピート注文（過去注文から再注文）
  - 店舗側の注文受付・ステータス更新
- **API エンドポイント**: `/orders/*`, `/cart/*`

### PaymentFunction
- **目的**: 決済処理・Webhook管理
- **責務**:
  - 決済セッション作成（Stripe Payment Intent / PayPay API / LINE Pay API）
  - 決済完了の確認・OrderFunction への通知
  - 決済Webhook受信・処理（Stripe / PayPay / LINE Pay）
  - 返金処理
  - 決済履歴の管理
- **API エンドポイント**: `/payments/*`

### ConciergeFunction
- **目的**: AI背徳コンシェルジュ（パーソナライズ推薦）
- **責務**:
  - 疲弊度・我慢した食べ物・歩数の3入力を受け取る
  - ユーザーの過去入力履歴をDynamoDBから取得しプロンプトに組み込む
  - Amazon Bedrock（Claude）を呼び出して許可証テキストを生成
  - Lambda Response Streaming でフロントエンドへ逐次レスポンスを返す
  - 入力履歴をDynamoDB（concierge-history-table）へ保存
  - 推薦商品IDリストをCatalogFunctionから取得しリンクとして付与
- **API エンドポイント**: `/concierge/*`（Lambda URL / Streaming対応）

### PointsFunction
- **目的**: 背徳ポイントの計算・管理
- **責務**:
  - OrderFunctionが発火したEventBridgeイベント（ORDER_COMPLETED）を非同期受信
  - ポイント算出（時間帯係数 × 頻度係数 × カロリー係数）
  - 計算済みポイントをDynamoDB（points-table）へ保存
  - ユーザーのポイント残高・履歴の取得API
  - ポイント有効期限（90日）管理
- **API エンドポイント**: `/points/*`（残高・履歴取得）
- **EventBridgeトリガー**: `ORDER_COMPLETED` イベント

### RankingFunction
- **目的**: ランキング集計バッチ処理
- **責務**:
  - EventBridge Scheduled Rule により週次・月次で自動起動
  - points-tableからポイントデータを集計
  - 週次・月次・累計ランキングスナップショットをranking-tableへ保存
  - 集計完了後にCouponFunctionを呼び出してクーポン配布を開始
  - ランキングデータの取得API
- **API エンドポイント**: `/rankings/*`（ランキング閲覧）
- **EventBridgeトリガー**: Scheduled Rule（週次月曜00:00 / 月次1日00:00 JST）

### CouponFunction
- **目的**: クーポン生成・配布・管理
- **責務**:
  - RankingFunctionからの呼び出しでランク帯別クーポンを生成
  - 対象ユーザーへクーポンを配布（coupons-tableへ保存）
  - NotificationServiceと連携してクーポン獲得メールを送信
  - クーポンの利用処理（注文フローでの適用確認）
  - 管理者向けクーポン設定・一覧API
- **API エンドポイント**: `/coupons/*`（ユーザー閲覧・管理者設定）

---

## フロントエンド — Webアプリケーション

### consumer-web（Next.js）
- **目的**: 顧客向けWebアプリケーション
- **責務**:
  - ホーム・カタログブラウジング・商品詳細表示
  - ショッピングカート操作
  - 配達エリア確認・住所選択
  - 注文フロー（確認 → 決済 → 完了）
  - 注文履歴・リピート注文
  - ユーザー登録・ログイン（Email / SNS）
  - プロフィール・住所管理
  - **[新規] AI背徳コンシェルジュページ**（疲弊度入力 → ストリーミング許可証表示 → メニューリンク）
  - **[新規] 背徳ポイント・ランキングページ**（ポイント残高・履歴・週次/月次/累計ランキング）
- **技術**: Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Zustand

### admin-web（Next.js — 別プロジェクト）
- **目的**: 店舗オーナー・管理者向けWebアプリケーション
- **責務**:
  - 店舗オーナー: 店舗情報管理・メニュー管理・注文受付・在庫管理
  - 管理者（Admin）: 全店舗管理・ユーザー管理・売上ダッシュボード
  - **[新規] コンシェルジュ利用ログ確認**（ユーザー別リクエスト・AI応答履歴）
  - **[新規] ポイント係数設定**（時間帯係数・頻度係数・カロリー係数の管理画面）
  - **[新規] クーポン管理**（ランク帯別割引率設定・発行済みクーポン一覧）
- **技術**: Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Zustand

---

## フロントエンド — モバイルアプリケーション

### mobile-app（React Native / Expo）
- **目的**: 顧客向けモバイルアプリ（iOS / Android）
- **責務**:
  - consumer-web と同等の顧客向け機能
  - プッシュ通知（注文ステータス更新）
  - 生体認証ログイン（将来対応）
  - **[新規] AI背徳コンシェルジュ画面**（consumer-webと同等機能）
  - **[新規] 背徳ポイント・ランキング画面**（consumer-webと同等機能）
- **技術**: React Native, Expo, TypeScript, React Native Paper, Zustand

---

## 共有ライブラリ

### shared-lib（npm パッケージ / モノレポ内共有）
- **目的**: consumer-web・admin-web・mobile-app 間のロジック共有
- **責務**:
  - APIクライアント（Axios ベース、認証ヘッダー自動付与）
  - 共通 TypeScript 型定義（DTO・エンティティ型）
  - カスタム React Hooks（useCart, useOrders, useAuth, useCatalog 等）
  - **[新規] Hooks**: useConcierge, usePoints, useRanking, useCoupons
  - **[新規] Streaming対応APIクライアント**（ConciergeFunction用Server-Sent Events対応）
  - バリデーションユーティリティ
  - 定数・列挙型（OrderStatus, PaymentMethod, PointsCoefficient 等）

---

## インフラストラクチャ

### infra-cdk（AWS CDK — TypeScript）
- **目的**: 全AWSリソースの Infrastructure as Code 定義
- **責務**:
  - API Gateway + Lambda 関数のデプロイ定義
  - Amazon Cognito User Pool / Identity Pool 設定
  - DynamoDB テーブル定義（シングルテーブル + ログテーブル）
  - S3 バケット + CloudFront ディストリビューション
  - Amazon SES メール設定
  - IAM ロール・ポリシー定義
  - EventBridge ルール（非同期処理）
  - CDK Pipeline（CI/CD）
  - **[新規] Amazon Bedrock IAMロール・ポリシー**（ConciergeFunction用モデルアクセス権限）
  - **[新規] ConciergeFunction Lambda URL**（RESPONSE_STREAM モード・CORS設定）
  - **[新規] DynamoDB テーブル追加**: concierge-history-table / points-table / ranking-table / coupons-table
  - **[新規] EventBridge Scheduled Rules**: 週次ランキング集計（月曜00:00 JST）/ 月次ランキング集計（毎月1日00:00 JST）
