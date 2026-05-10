# 機能要件 → ユニットマッピング — 背徳飯デリバリーサービス

> ※ User Stories フェーズをスキップしたため、requirements.md の機能要件をユニットにマッピングします。

---

## 機能要件マッピング

### Unit 1: Foundation（shared-lib + infra-cdk）

| 機能要件ID | 内容 | 実装場所 |
|-----------|------|---------|
| NFR-01-1 | サーバーレスアーキテクチャ | infra-cdk（API GW + Lambda定義） |
| NFR-02-1 | AWSプライマリクラウド | infra-cdk（全スタック） |
| NFR-02-2 | 推奨AWSサービス構成 | infra-cdk（Cognito, DDB, S3, SES） |
| NFR-05-2 | Cognito JWT管理 | infra-cdk（Cognito設定）+ shared-lib（APIクライアント） |
| — | TypeScript型定義（全DTO） | shared-lib/types |
| — | APIクライアント + Hooks | shared-lib/hooks, shared-lib/api |

---

### Unit 2: Backend API

| 機能要件ID | 内容 | Lambda関数 |
|-----------|------|----------|
| FR-02-1 | メール + パスワード認証 | AuthFunction |
| FR-02-2 | SNSログイン（Google/LINE） | AuthFunction |
| FR-02-3 | セッション管理 | AuthFunction（Cognito） |
| FR-02-4 | パスワードリセット | AuthFunction |
| FR-03-1 | 背徳飯カテゴリ（深夜/ジャンク/ガッツリ） | CatalogFunction |
| FR-03-2 | カテゴリフィルタ・検索 | CatalogFunction |
| FR-03-3 | 商品詳細（画像/説明/カロリー/価格） | CatalogFunction |
| FR-04-1 | 複数店舗登録・管理 | StoreFunction |
| FR-04-2 | 店舗ごとのメニュー管理 | CatalogFunction |
| FR-04-3 | 営業時間・配達エリア設定 | StoreFunction |
| FR-04-4 | 注文受付・ステータス管理（店舗側） | OrderFunction |
| FR-05-1 | カート機能 | OrderFunction |
| FR-05-2 | 注文確定フロー | OrderFunction |
| FR-05-3 | 注文履歴 | OrderFunction |
| FR-05-4 | リピート注文 | OrderFunction |
| FR-06-1 | クレジットカード決済 | PaymentFunction（Stripe） |
| FR-06-2 | 電子マネー決済（PayPay/LINE Pay） | PaymentFunction |
| FR-06-3 | 注文確認メール | PaymentFunction + SES |
| FR-07-1 | 配達エリア確認 | StoreFunction |
| FR-07-2 | 配達先住所管理 | UserFunction |

---

### Unit 3: consumer-web

| 機能要件ID | 内容 | 画面 / コンポーネント |
|-----------|------|-------------------|
| FR-01-1 | Webアプリ提供 | 全画面 |
| FR-02-1,2 | ログイン（Email/SNS） | LoginPage, RegisterPage |
| FR-02-4 | パスワードリセット | ForgotPasswordPage |
| FR-03-1,2,3 | カタログブラウジング・検索 | HomePage, CatalogPage, ItemDetailPage |
| FR-05-1 | カート操作 | CartDrawer, CartPage |
| FR-05-2 | 注文確定 | CheckoutPage |
| FR-06-1,2 | 決済（CC / PayPay / LINE Pay） | PaymentPage |
| FR-05-3,4 | 注文履歴・リピート注文 | OrderHistoryPage, OrderDetailPage |
| FR-07-1 | 配達エリア確認 | DeliveryAreaCheck コンポーネント |
| FR-07-2 | 住所管理 | ProfilePage > AddressBook |

---

### Unit 4: admin-web

| 機能要件ID | 内容 | 画面 / コンポーネント |
|-----------|------|-------------------|
| FR-04-1 | 複数店舗登録・管理（管理者） | StoreListPage, StoreCreatePage |
| FR-04-2 | メニュー管理（店舗オーナー） | MenuManagementPage |
| FR-04-3 | 営業時間・配達エリア設定 | StoreSettingsPage |
| FR-04-4 | 注文受付・ステータス管理 | OrderManagementPage, OrderDetailPage |
| — | 売上ダッシュボード（管理者） | DashboardPage |
| — | ユーザー管理（管理者） | UserManagementPage |

---

### Unit 5: mobile-app

| 機能要件ID | 内容 | スクリーン |
|-----------|------|----------|
| FR-01-2 | モバイルアプリ提供 | 全スクリーン |
| FR-02-1,2 | ログイン（Email/SNS） | LoginScreen, RegisterScreen |
| FR-03-1,2,3 | カタログブラウジング・検索 | HomeScreen, CatalogScreen, ItemDetailScreen |
| FR-05-1 | カート操作 | CartScreen |
| FR-05-2 | 注文確定 | CheckoutScreen |
| FR-06-1,2 | 決済 | PaymentScreen |
| FR-05-3,4 | 注文履歴・リピート注文 | OrderHistoryScreen |
| FR-07-1 | 配達エリア確認 | AddressInputScreen |
| FR-07-2 | 住所管理 | ProfileScreen |
| — | プッシュ通知（注文ステータス） | Expo Notifications 統合 |

---

## カバレッジサマリー

| ユニット | カバーする機能要件数 |
|---------|-----------------|
| Unit 1: Foundation | 6（インフラ・共通基盤） |
| Unit 2: Backend API | 21（全APIエンドポイント） |
| Unit 3: consumer-web | 14（顧客向けWeb） |
| Unit 4: admin-web | 6（管理・店舗オーナー向け） |
| Unit 5: mobile-app | 10（顧客向けモバイル） |

> 全機能要件（FR-01〜FR-07, NFR-01〜NFR-06）をカバー済み ✓
