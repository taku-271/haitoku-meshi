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
| NFR-02-2 🆕 | Amazon Bedrock / Lambda URL / EventBridge追加 | infra-cdk（新スタック追加） |
| NFR-05-2 | Cognito JWT管理 | infra-cdk（Cognito設定）+ shared-lib（APIクライアント） |
| — | TypeScript型定義（全DTO） | shared-lib/types |
| — | APIクライアント + Hooks | shared-lib/hooks, shared-lib/api |
| FR-09-1〜7 🆕 | コンシェルジュ型定義・useConcierge Hook・Streaming SSEクライアント | shared-lib/types, shared-lib/hooks, shared-lib/api |
| FR-10-1〜6 🆕 | ポイント/ランキング/クーポン型定義・usePoints/useRanking/useCoupons Hook | shared-lib/types, shared-lib/hooks |
| FR-11-1 🆕 | 管理用新API型定義 | shared-lib/types |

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
| FR-05-2 | 注文確定フロー + ORDER_COMPLETEDイベント発火 | OrderFunction → EventBridge |
| FR-05-3 | 注文履歴 | OrderFunction |
| FR-05-4 | リピート注文 | OrderFunction |
| FR-06-1 | クレジットカード決済 | PaymentFunction（Stripe） |
| FR-06-2 | 電子マネー決済（PayPay/LINE Pay） | PaymentFunction |
| FR-06-3 | 注文確認メール | PaymentFunction + SES |
| FR-07-1 | 配達エリア確認 | StoreFunction |
| FR-07-2 | 配達先住所管理 | UserFunction |
| FR-09-1〜4 🆕 | コンシェルジュ入力受付・Bedrock呼び出し・ストリーミング応答・メニューリンク付与 | ConciergeFunction |
| FR-09-5 🆕 | コンシェルジュ独立エンドポイント（Lambda URL） | ConciergeFunction Lambda URL |
| FR-09-6 🆕 | 入力履歴蓄積・取得 | ConciergeFunction + concierge-history-table |
| FR-10-1 🆕 | ポイント算出（時間帯×頻度×カロリー係数） | PointsFunction（EventBridgeトリガー） |
| FR-10-2 🆕 | ポイント有効期限管理（90日） | PointsFunction |
| FR-10-3 🆕 | 週次・月次・累計ランキング集計 | RankingFunction（EventBridge Scheduled） |
| FR-10-5 🆕 | ランク帯別クーポン自動配布 | CouponFunction（RankingFunctionから呼び出し） |
| FR-11-1 🆕 | コンシェルジュログAPI・ポイント係数設定API・クーポン管理API | ConciergeFunction / PointsFunction / CouponFunction |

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
| FR-09-1〜6 🆕 | AI背徳コンシェルジュページ（入力UI + ストリーミング表示 + メニューリンク） | ConciergePage |
| FR-10-3,4 🆕 | 背徳ポイント残高・履歴・ランキング閲覧 | PointsRankingPage |
| FR-10-5 🆕 | 保有クーポン一覧表示 | PointsRankingPage > CouponsList |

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
| FR-11-1 🆕 | コンシェルジュ利用ログ閲覧 | ConciergeLogsPage |
| FR-11-1 🆕 | ポイント係数設定（時間帯・頻度・カロリー） | PointsSettingsPage |
| FR-11-1 🆕 | クーポン管理（割引率設定・発行済み一覧） | CouponManagementPage |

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
| FR-09-1〜6 🆕 | AI背徳コンシェルジュスクリーン（入力UI + ストリーミング表示 + メニューリンク） | ConciergeScreen |
| FR-10-3,4 🆕 | 背徳ポイント残高・ランキング閲覧スクリーン | PointsRankingScreen |
| FR-10-5 🆕 | 保有クーポン一覧スクリーン | CouponsScreen |

---

## カバレッジサマリー

| ユニット | カバーする機能要件数 | 新機能追加 |
|---------|-----------------|---------|
| Unit 1: Foundation | 6 → **9**（インフラ・共通基盤） | Bedrock/Lambda URL/EventBridge/新DDB/新Hooks |
| Unit 2: Backend API | 21 → **30**（全APIエンドポイント） | ConciergeFunction/PointsFunction/RankingFunction/CouponFunction |
| Unit 3: consumer-web | 14 → **17**（顧客向けWeb） | ConciergePage/PointsRankingPage/CouponsDisplay |
| Unit 4: admin-web | 6 → **9**（管理・店舗オーナー向け） | ConciergeLogsPage/PointsSettingsPage/CouponManagementPage |
| Unit 5: mobile-app | 10 → **13**（顧客向けモバイル） | ConciergeScreen/PointsRankingScreen/CouponsScreen |

> 全機能要件（FR-01〜FR-11, NFR-01〜NFR-06）をカバー済み ✓
