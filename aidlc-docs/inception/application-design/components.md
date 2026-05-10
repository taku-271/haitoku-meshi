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
- **技術**: Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Zustand

### admin-web（Next.js — 別プロジェクト）
- **目的**: 店舗オーナー・管理者向けWebアプリケーション
- **責務**:
  - 店舗オーナー: 店舗情報管理・メニュー管理・注文受付・在庫管理
  - 管理者（Admin）: 全店舗管理・ユーザー管理・売上ダッシュボード
- **技術**: Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Zustand

---

## フロントエンド — モバイルアプリケーション

### mobile-app（React Native / Expo）
- **目的**: 顧客向けモバイルアプリ（iOS / Android）
- **責務**:
  - consumer-web と同等の顧客向け機能
  - プッシュ通知（注文ステータス更新）
  - 生体認証ログイン（将来対応）
- **技術**: React Native, Expo, TypeScript, React Native Paper, Zustand

---

## 共有ライブラリ

### shared-lib（npm パッケージ / モノレポ内共有）
- **目的**: consumer-web・admin-web・mobile-app 間のロジック共有
- **責務**:
  - APIクライアント（Axios ベース、認証ヘッダー自動付与）
  - 共通 TypeScript 型定義（DTO・エンティティ型）
  - カスタム React Hooks（useCart, useOrders, useAuth, useCatalog 等）
  - バリデーションユーティリティ
  - 定数・列挙型（OrderStatus, PaymentMethod 等）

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
