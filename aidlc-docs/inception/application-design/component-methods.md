# コンポーネントメソッド定義 — 背徳飯デリバリーサービス

> **Note**: 詳細なビジネスルール・バリデーションロジックは CONSTRUCTION フェーズの Functional Design で定義します。

---

## AuthFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `preSignUpTrigger(event)` | Cognito Pre SignUp トリガー | CognitoPreSignUpEvent | CognitoPreSignUpEvent |
| `postConfirmationTrigger(event)` | メール確認後のユーザー初期化 | CognitoPostConfirmationEvent | void |
| `verifyToken(token: string)` | JWT トークン検証（Authorizer） | JWT string | AuthContext \| UnauthorizedError |
| `refreshToken(refreshToken: string)` | アクセストークン更新 | RefreshTokenRequest | TokenResponse |

---

## UserFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `getProfile(userId: string)` | ユーザープロフィール取得 | userId | UserProfile |
| `updateProfile(userId, data)` | プロフィール更新 | userId, UpdateProfileDto | UserProfile |
| `getAddresses(userId: string)` | 配達先住所一覧取得 | userId | Address[] |
| `addAddress(userId, address)` | 住所追加 | userId, CreateAddressDto | Address |
| `updateAddress(userId, addressId, data)` | 住所更新 | userId, addressId, UpdateAddressDto | Address |
| `deleteAddress(userId, addressId)` | 住所削除 | userId, addressId | void |
| `setDefaultAddress(userId, addressId)` | デフォルト住所設定 | userId, addressId | void |

---

## CatalogFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `listMenuItems(query)` | 商品一覧取得（フィルタ・ページング） | CatalogQueryDto | PaginatedResult\<MenuItem\> |
| `getMenuItem(itemId: string)` | 商品詳細取得 | itemId | MenuItem |
| `searchMenuItems(keyword, filters)` | 商品検索 | keyword, SearchFiltersDto | MenuItem[] |
| `createMenuItem(storeId, data)` | 商品作成（店舗オーナー） | storeId, CreateMenuItemDto | MenuItem |
| `updateMenuItem(itemId, data)` | 商品更新 | itemId, UpdateMenuItemDto | MenuItem |
| `deleteMenuItem(itemId)` | 商品削除 | itemId | void |
| `updateMenuItemStock(itemId, available)` | 在庫状態更新 | itemId, boolean | MenuItem |
| `listCategories()` | カテゴリ一覧取得 | — | Category[] |

---

## StoreFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `listStores(query)` | 店舗一覧取得 | StoreQueryDto | PaginatedResult\<Store\> |
| `getStore(storeId: string)` | 店舗詳細取得 | storeId | Store |
| `createStore(data)` | 店舗登録（管理者） | CreateStoreDto | Store |
| `updateStore(storeId, data)` | 店舗情報更新 | storeId, UpdateStoreDto | Store |
| `deleteStore(storeId)` | 店舗削除 | storeId | void |
| `checkDeliveryArea(storeId, postalCode)` | 配達エリア確認 | storeId, postalCode | DeliveryAreaResult |
| `updateDeliveryAreas(storeId, postalCodes)` | 配達エリア更新 | storeId, string[] | Store |
| `updateBusinessHours(storeId, hours)` | 営業時間更新 | storeId, BusinessHoursDto | Store |
| `updateStoreStatus(storeId, status)` | 店舗ステータス更新 | storeId, StoreStatus | Store |

---

## OrderFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `getCart(userId: string)` | カート取得 | userId | Cart |
| `addCartItem(userId, item)` | カートに商品追加 | userId, AddCartItemDto | Cart |
| `updateCartItem(userId, itemId, qty)` | カート商品数量更新 | userId, cartItemId, quantity | Cart |
| `removeCartItem(userId, itemId)` | カートから商品削除 | userId, cartItemId | Cart |
| `clearCart(userId: string)` | カートをクリア | userId | void |
| `placeOrder(userId, data)` | 注文確定（カート → 注文） | userId, PlaceOrderDto | Order |
| `getOrder(orderId: string)` | 注文詳細取得 | orderId | Order |
| `listOrders(userId, query)` | 注文履歴取得 | userId, OrderQueryDto | PaginatedResult\<Order\> |
| `reorder(userId, orderId)` | リピート注文 | userId, orderId | Cart |
| `updateOrderStatus(orderId, status)` | 注文ステータス更新（店舗側） | orderId, OrderStatus | Order |
| `listStoreOrders(storeId, query)` | 店舗の注文一覧取得 | storeId, OrderQueryDto | PaginatedResult\<Order\> |

---

## PaymentFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `createPaymentSession(orderId, method)` | 決済セッション作成 | orderId, PaymentMethod | PaymentSession |
| `confirmPayment(sessionId)` | 決済完了確認 | sessionId | PaymentResult |
| `handleStripeWebhook(event)` | Stripe Webhook 処理 | StripeWebhookEvent | void |
| `handlePayPayWebhook(event)` | PayPay Webhook 処理 | PayPayWebhookEvent | void |
| `handleLinePayWebhook(event)` | LINE Pay Webhook 処理 | LinePayWebhookEvent | void |
| `refundPayment(paymentId, amount?)` | 返金処理 | paymentId, amount? | RefundResult |
| `getPaymentHistory(userId)` | 決済履歴取得 | userId | Payment[] |

---

## ConciergeFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `getRecommendation(userId, input)` | Bedrockを呼び出し許可証テキストをストリーミング生成 | userId, ConciergeInputDto | StreamingResponse |
| `getHistory(userId, limit?)` | ユーザーのコンシェルジュ利用履歴取得 | userId, limit? | ConciergeHistory[] |
| `saveHistory(userId, input, result)` | 入力・推薦結果を履歴として保存 | userId, input, result | void |
| `listLogs(query)` | 管理者向け全ユーザー利用ログ一覧（admin） | AdminLogQueryDto | PaginatedResult\<ConciergeLog\> |

---

## PointsFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `handleOrderCompleted(event)` | ORDER_COMPLETEDイベントを受信しポイント計算・保存 | EventBridgeEvent\<OrderCompleted\> | void |
| `calculatePoints(order, coefficients)` | ポイント算出（時間帯×頻度×カロリー係数） | Order, PointsCoefficients | number |
| `getUserPoints(userId)` | ユーザーのポイント残高取得 | userId | PointsBalance |
| `getPointsHistory(userId, query)` | ポイント獲得履歴取得 | userId, PointsQueryDto | PaginatedResult\<PointsEvent\> |
| `expirePoints(userId)` | 90日経過ポイントを失効処理 | userId | void |

---

## RankingFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `aggregateWeeklyRanking(event)` | 週次ランキング集計（EventBridgeトリガー） | EventBridgeScheduledEvent | void |
| `aggregateMonthlyRanking(event)` | 月次ランキング集計（EventBridgeトリガー） | EventBridgeScheduledEvent | void |
| `buildRankingSnapshot(period, type)` | ポイント集計 → ランキングスナップショット生成・保存 | RankingPeriod, RankingType | RankingSnapshot |
| `getRanking(type, period, limit?)` | ランキング取得（週次/月次/累計） | RankingType, RankingPeriod, limit? | RankingEntry[] |
| `triggerCouponDistribution(snapshot)` | 集計完了後にCouponFunctionを呼び出す | RankingSnapshot | void |

---

## CouponFunction

| メソッド | 説明 | 入力 | 出力 |
|---------|------|------|------|
| `distributeCoupons(snapshot, settings)` | ランク帯別クーポンを対象ユーザーへ配布 | RankingSnapshot, CouponSettings | void |
| `generateCoupon(userId, tier, discount)` | クーポンを生成してcoupons-tableへ保存 | userId, CouponTier, discountRate | Coupon |
| `getUserCoupons(userId)` | ユーザーの有効クーポン一覧取得 | userId | Coupon[] |
| `applyCoupon(couponId, orderId)` | 注文へクーポン適用（有効性検証・使用済みマーク） | couponId, orderId | CouponApplyResult |
| `getCouponSettings()` | 管理者: 現在のクーポン係数設定取得 | — | CouponSettings |
| `updateCouponSettings(settings)` | 管理者: クーポン係数設定更新 | UpdateCouponSettingsDto | CouponSettings |
| `listIssuedCoupons(query)` | 管理者: 発行済みクーポン一覧 | AdminCouponQueryDto | PaginatedResult\<Coupon\> |

---

## shared-lib — Hooks & API Client

### API クライアント

| 関数 | 説明 | 入力 | 出力 |
|-----|------|------|------|
| `createApiClient(config)` | 認証付きAPIクライアント生成 | ApiClientConfig | AxiosInstance |
| `apiGet<T>(url, params?)` | GET リクエスト | url, params | Promise\<T\> |
| `apiPost<T>(url, body)` | POST リクエスト | url, body | Promise\<T\> |
| `apiPut<T>(url, body)` | PUT リクエスト | url, body | Promise\<T\> |
| `apiDelete(url)` | DELETE リクエスト | url | Promise\<void\> |

### カスタム React Hooks

| Hook | 説明 | 戻り値 |
|------|------|--------|
| `useAuth()` | 認証状態・ログイン/ログアウト操作 | AuthState |
| `useCart()` | カート状態・操作 | CartState |
| `useOrders(userId)` | 注文履歴取得 | OrdersState |
| `useCatalog(filters?)` | 商品カタログ取得 | CatalogState |
| `useStore(storeId)` | 店舗情報取得 | StoreState |
| `useDeliveryArea(storeId, postalCode)` | 配達エリア確認 | DeliveryAreaState |
| `usePayment()` | 決済フロー管理 | PaymentState |
| `useConcierge(userId)` | コンシェルジュ推薦リクエスト（ストリーミング対応）・履歴取得 | ConciergeState |
| `usePoints(userId)` | ポイント残高・履歴取得 | PointsState |
| `useRanking(type, period)` | ランキング取得（週次/月次/累計） | RankingState |
| `useCoupons(userId)` | 有効クーポン一覧取得・クーポン適用 | CouponsState |
