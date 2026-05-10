# 機能追加 — 要件確認質問

既存の「背徳飯デリバリーサービス」に追加したい機能を確認します。
各質問の `[Answer]:` タグの後に回答の選択肢（アルファベット）を記入してください。
複数選択が必要な質問は「複数選択可」と明記しています。

---

## Question 1
追加したい機能はどれですか？（複数選択可 — 複数ある場合はカンマ区切りで記入）

A) レビュー・評価機能（商品・店舗への星評価とコメント）
B) クーポン・プロモーション機能（割引コード・期間限定セール）
C) お気に入り・ブックマーク機能（商品・店舗のお気に入り登録）
D) ポイント・会員プログラム（購入でポイント付与・特典交換）
E) リアルタイム注文ステータス通知（プッシュ通知・メール通知強化）
F) サブスクリプション・定期注文（週次・月次の自動注文）
G) 店舗チャット機能（顧客と店舗間のメッセージ）
H) リアルタイム配達追跡（地図上でのライブ配達員位置表示）
X) Other (please describe after [Answer]: tag below)

[Answer]: X
AI背徳レコメンド、背徳ポイント＆ランキング

---

## Question 2
追加機能の優先度はどのような順序ですか？

A) Question 1 で選択した順番通りに実装したい
B) ユーザー体験に直結するもの（レビュー・クーポン・お気に入り等）を先に実装したい
C) 売上向上に寄与するもの（ポイント・サブスクリプション・クーポン等）を先に実装したい
D) 技術的に独立しているものから順に実装したい
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 3
追加機能はどのプラットフォームに対応させますか？

A) Web・モバイル両方（既存と同じ全プラットフォーム）
B) Webのみ（consumer-web と admin-web）
C) モバイルのみ（mobile-app）
D) 顧客向けプラットフォームのみ（consumer-web + mobile-app、admin-web は除外）
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 4
既存の要件・設計に変更はありますか？

A) 変更なし（追加のみ）
B) 技術スタックの変更がある（詳細は [Answer]: の後に記載）
C) 既存機能の仕様変更がある（詳細は [Answer]: の後に記載）
D) スコープ外だった機能（配達員管理・リアルタイム追跡等）を今回のスコープに含めたい
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 5
追加機能のバックエンドデータストアについて、既存の設計（DynamoDB / RDS Aurora Serverless）で対応しますか？

A) 既存のデータストアのみで対応する
B) 新しいデータストアを追加したい（詳細は [Answer]: の後に記載。例：Redis for キャッシュ、ElasticSearch for 全文検索等）
C) まだ決めていない（AI に任せる）
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 6: Security Extensions（セキュリティ拡張）
このプロジェクトにセキュリティ拡張ルールを適用しますか？

A) Yes — すべてのセキュリティルールをブロッキング制約として適用する（本番グレードアプリに推奨）
B) No — セキュリティルールをスキップする（PoC・プロトタイプ・実験的プロジェクトに適している）
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 7: Property-Based Testing Extension（プロパティベーステスト拡張）
このプロジェクトにプロパティベーステスト（PBT）ルールを適用しますか？

A) Yes — すべてのPBTルールをブロッキング制約として適用する（ビジネスロジック・データ変換・シリアル化・ステートフルなコンポーネントを持つプロジェクトに推奨）
B) Partial — 純粋関数とシリアル化ラウンドトリップのみにPBTルールを適用する（アルゴリズム的複雑性が限定的なプロジェクトに適している）
C) No — すべてのPBTルールをスキップする（単純なCRUDアプリ・UIのみのプロジェクト・重要なビジネスロジックのない薄い統合レイヤーに適している）
X) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## ▼ 新機能詳細確認（AI背徳コンシェルジュ）

---

## Question 8
AIコンシェルジュが使用するAIサービス／モデルはどれを想定していますか？

A) Amazon Bedrock（Claude / Titan等）— 既存AWSスタックと統合しやすい
B) OpenAI API（GPT-4o等）— 高精度、実績豊富
C) Anthropic Claude API（直接呼び出し）
D) 独自ルールベースエンジン（AI不使用のスコアリングロジック）
E) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 9
「精神的疲弊度」の入力UI形式を教えてください。

A) 1〜10のスライダー／数値入力
B) 選択肢テキスト（例：「普通」「ちょっとしんどい」「死にそう」）
C) フリーテキスト入力（AIが解釈）
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 10
コンシェルジュのUI配置はどこにしますか？

A) 注文フロー内に統合（メニュー選択前にコンシェルジュ画面）
B) 独立したページ／タブ（ホーム画面からアクセス）
C) 両方（注文フロー内 + 単体ページ）
D) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 11
コンシェルジュへの入力データ（疲弊度・我慢した食べ物・歩数）の保存方針はどうしますか？

A) セッション内のみ保持（保存なし、毎回入力）
B) ユーザーアカウントに保存（前回入力を初期値として表示）
C) 履歴として蓄積（過去の入力を参照してAIが傾向を分析）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 12
推薦結果（許可証）の形式はどうしますか？

A) テキストメッセージのみ（「二郎系ラーメン＋替え玉の権利があります」）
B) テキスト + 実際のメニュー商品リンク（カタログ内商品に直結）
C) テキスト + カート直接追加ボタン
D) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## ▼ 新機能詳細確認（背徳ポイント＆ランキング）

---

## Question 13
ランキングの集計期間はどうしますか？

A) 週次ランキング（毎週リセット）
B) 月次ランキング（毎月リセット）
C) 累計（全期間通算）
D) 複数期間対応（週次・月次・累計を並列表示）
E) Other (please describe after [Answer]: tag below)

[Answer]: D

---

## Question 14
ランキングの公開範囲はどうしますか？

A) 全国ランキングのみ（全ユーザー一覧）
B) 都道府県別ランキング
C) 全国 + 都道府県別（両方）
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 15
ディスカウントクーポンの配布方法はどうしますか？

A) 上位N名に自動配布（例：上位10名）
B) 上位N%に自動配布（例：上位5%）
C) ランク帯別クーポン（1位、2〜10位、11〜50位で割引率が異なる）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 16
背徳ポイントの有効期限はありますか？

A) 無期限（ポイントは永続）
B) 有効期限あり（例：獲得から90日）
C) ランキング期間終了でリセット（ランキング専用ポイント）
D) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 17
これらの新機能に対して管理者向け機能は必要ですか？

A) 不要（バックエンドで直接設定管理）
B) 既存管理画面に追加（コンシェルジュログ確認・ポイント係数設定・クーポン管理）
C) Other (please describe after [Answer]: tag below)

[Answer]: B

---
