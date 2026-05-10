# 実行計画書 — 背徳飯デリバリーサービス

---

## ━━ 新機能追加セクション（2026-05-10） ━━

### 追加機能
1. **AI背徳コンシェルジュ** — Amazon Bedrock + 入力履歴蓄積 + メニューリンク付き許可証
2. **背徳ポイント＆ランキング** — ポイント算出・週次/月次/累計ランキング・ランク帯別クーポン配布
3. **管理者向け新機能管理** — ログ確認・係数設定・クーポン管理

### 変更インパクト評価（新機能追加）

| 項目 | 評価 | 詳細 |
|------|------|------|
| **ユーザー向け変更** | Yes | 新規UI: コンシェルジュページ・ランキングページ（consumer-web/mobile-app） |
| **構造的変更** | Medium | 既存Lambdaアーキテクチャへの新Lambda追加 |
| **データモデル変更** | Yes | 新規テーブル: ConciergeHistory、Points、RankingSnapshot、Coupons |
| **API変更** | Yes | 新規エンドポイント: /concierge、/points、/rankings、/coupons |
| **NFRインパクト** | Yes | AI推論レイテンシ（Bedrock）・ランキング集計スケーラビリティ |

### リスク評価（新機能追加）

| 項目 | 評価 |
|------|------|
| **リスクレベル** | Medium |
| **ロールバック複雑度** | Easy（新Lambdaと新テーブルの追加のみ、既存機能を破壊しない） |
| **テスト複雑度** | Moderate（Bedrock統合テスト・EventBridgeバッチテストが必要） |
| **主なリスク** | Bedrockレスポンスタイム（2〜5秒）、ランキング集計のデータ量増加 |

### ステージ判定（新機能追加）

**INCEPTION PHASE（残り）:**

| ステージ | 判定 | 理由 |
|---------|------|------|
| User Stories | **SKIP** | 機能仕様明確・前回セッション踏襲 |
| Application Design | **EXECUTE** | 新コンポーネント（ConciergeFunction, PointsFunction, RankingFunction）とサービス層設計が必要 |
| Units Generation | **EXECUTE** | 2ユニットへ分解: concierge-feature / points-ranking-feature |

**CONSTRUCTION PHASE（各ユニット）:**

| ステージ | 判定 | 理由 |
|---------|------|------|
| Functional Design | **EXECUTE** | 新データモデル（ConciergeHistory, Points, RankingEntry, Coupon）・ポイント計算ロジック定義 |
| NFR Requirements | **EXECUTE** | Bedrockレイテンシ要件・ランキング集計パフォーマンス・結果整合性の方針決定 |
| NFR Design | **EXECUTE** | NFR Requirements に続いて実行 |
| Infrastructure Design | **EXECUTE** | Bedrock IAMロール・新DynamoDBテーブル・EventBridgeスケジュール・新Lambda設計 |
| Code Generation | **EXECUTE** | 常に実行 |
| Build and Test | **EXECUTE** | 常に実行 |

### 新機能ユニット構成

| # | ユニット名 | 内容 |
|---|---------|------|
| Unit A | **concierge-feature** | ConciergeLambda + Bedrock呼び出し + ConciergeHistory DynamoDB + consumer-web/mobile-app UI |
| Unit B | **points-ranking-feature** | PointsLambda + RankingLambda + EventBridge定期集計 + CouponDistribution + admin-web設定画面 |

### ワークフロー可視化（新機能追加）

```mermaid
flowchart TD
    Start(["新機能追加"])

    subgraph INCEPTION2["INCEPTION PHASE (新機能)"]
        WD2["Workspace Detection<br/><b>COMPLETED</b>"]
        RA2["Requirements Analysis<br/><b>COMPLETED</b>"]
        US2["User Stories<br/><b>SKIPPED</b>"]
        WP2["Workflow Planning<br/><b>IN PROGRESS</b>"]
        AD2["Application Design<br/><b>EXECUTE</b>"]
        UG2["Units Generation<br/><b>EXECUTE</b>"]
    end

    subgraph CONSTRUCTION2["CONSTRUCTION PHASE"]
        FD2["Functional Design<br/><b>EXECUTE per-unit</b>"]
        NFRA2["NFR Requirements<br/><b>EXECUTE per-unit</b>"]
        NFRD2["NFR Design<br/><b>EXECUTE per-unit</b>"]
        ID2["Infrastructure Design<br/><b>EXECUTE per-unit</b>"]
        CG2["Code Generation<br/><b>EXECUTE per-unit</b>"]
        BT2["Build and Test<br/><b>EXECUTE</b>"]
    end

    subgraph OPERATIONS2["OPERATIONS PHASE"]
        OPS2["Operations<br/><b>PLACEHOLDER</b>"]
    end

    Start --> WD2
    WD2 --> RA2
    RA2 -.-> US2
    RA2 --> WP2
    WP2 --> AD2
    AD2 --> UG2
    UG2 --> FD2
    FD2 --> NFRA2
    NFRA2 --> NFRD2
    NFRD2 --> ID2
    ID2 --> CG2
    CG2 -.->|次のUnit| FD2
    CG2 --> BT2
    BT2 -.-> OPS2
    BT2 --> End2(["Complete"])

    style WD2 fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA2 fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP2 fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CG2 fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT2 fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US2 fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style OPS2 fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style AD2 fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style UG2 fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style FD2 fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRA2 fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRD2 fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style ID2 fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style INCEPTION2 fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION2 fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS2 fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End2 fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### テキスト表現（代替）

```
INCEPTION PHASE（新機能追加）:
  [x] Workspace Detection    — COMPLETED
  [x] Requirements Analysis  — COMPLETED（FR-09, FR-10, FR-11 追加）
  [-] User Stories           — SKIPPED
  [~] Workflow Planning      — IN PROGRESS
  [ ] Application Design     — EXECUTE（新コンポーネント設計）
  [ ] Units Generation       — EXECUTE（2ユニット: concierge / points-ranking）

CONSTRUCTION PHASE（各ユニット）:
  [ ] Functional Design      — EXECUTE（新データモデル・ポイントロジック）
  [ ] NFR Requirements       — EXECUTE（Bedrockレイテンシ・ランキング性能）
  [ ] NFR Design             — EXECUTE
  [ ] Infrastructure Design  — EXECUTE（Bedrock/EventBridge/DynamoDB追加）
  [ ] Code Generation        — EXECUTE（常に実行）
  [ ] Build and Test         — EXECUTE（常に実行）
```

---

## ━━ 初回プロジェクトセクション（2026-05-07、参照用） ━━

---

## 1. 詳細分析サマリー

### 変更インパクト評価

| 項目 | 評価 | 詳細 |
|------|------|------|
| **ユーザー向け変更** | Yes | 新規サービス — 顧客・店舗オーナー・管理者の全ユーザーに影響 |
| **構造的変更** | Yes | 新規システム — マルチプラットフォーム・サーバーレス構成 |
| **データモデル変更** | Yes | 新規スキーマ — ユーザー・店舗・商品・注文・決済 |
| **API変更** | Yes | 新規REST API — 全エンドポイント新設 |
| **NFRインパクト** | Yes | パフォーマンス・スケーラビリティ設計が必要 |

### リスク評価

| 項目 | 評価 |
|------|------|
| **リスクレベル** | Medium |
| **ロールバック複雑度** | Easy（新規システムのためロールバックリスク低） |
| **テスト複雑度** | Moderate（マルチプラットフォーム・決済統合テストが必要） |
| **主なリスク** | 決済API統合（PayPay/LINE Pay）、Cognito認証フロー、モバイル/Web共通APIの設計 |

---

## 2. ワークフロー可視化

```mermaid
flowchart TD
    Start(["背徳飯デリバリーサービス"])

    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection<br/><b>COMPLETED</b>"]
        RE["Reverse Engineering<br/><b>SKIPPED</b>"]
        RA["Requirements Analysis<br/><b>COMPLETED</b>"]
        US["User Stories<br/><b>SKIPPED</b>"]
        WP["Workflow Planning<br/><b>COMPLETED</b>"]
        AD["Application Design<br/><b>EXECUTE</b>"]
        UG["Units Generation<br/><b>EXECUTE</b>"]
    end

    subgraph CONSTRUCTION["CONSTRUCTION PHASE"]
        FD["Functional Design<br/><b>EXECUTE per-unit</b>"]
        NFRA["NFR Requirements<br/><b>EXECUTE per-unit</b>"]
        NFRD["NFR Design<br/><b>EXECUTE per-unit</b>"]
        ID["Infrastructure Design<br/><b>EXECUTE per-unit</b>"]
        CG["Code Generation<br/><b>EXECUTE per-unit</b>"]
        BT["Build and Test<br/><b>EXECUTE</b>"]
    end

    subgraph OPERATIONS["OPERATIONS PHASE"]
        OPS["Operations<br/><b>PLACEHOLDER</b>"]
    end

    Start --> WD
    WD -.-> RE
    WD --> RA
    RA -.-> US
    RA --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> ID
    ID --> CG
    CG -.->|次のUnit| FD
    CG --> BT
    BT -.-> OPS
    BT --> End(["Complete"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RE fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style US fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### テキスト表現（代替）

```
INCEPTION PHASE:
  [x] Workspace Detection    — COMPLETED
  [-] Reverse Engineering    — SKIPPED（Greenfield）
  [x] Requirements Analysis  — COMPLETED
  [-] User Stories           — SKIPPED（ユーザーが省略を選択）
  [x] Workflow Planning      — COMPLETED
  [ ] Application Design     — EXECUTE（新規コンポーネント設計が必要）
  [ ] Units Generation       — EXECUTE（4ユニットへの分解）

CONSTRUCTION PHASE（各ユニットに対してループ）:
  [ ] Functional Design      — EXECUTE（新規データモデル・ビジネスロジック）
  [ ] NFR Requirements       — EXECUTE（パフォーマンス・スケーラビリティ）
  [ ] NFR Design             — EXECUTE（NFRパターン組み込み）
  [ ] Infrastructure Design  — EXECUTE（AWSリソースマッピング）
  [ ] Code Generation        — EXECUTE（常に実行）
  [ ] Build and Test         — EXECUTE（常に実行）

OPERATIONS PHASE:
  [ ] Operations             — PLACEHOLDER（将来拡張）
```

---

## 3. 実行フェーズ一覧

### INCEPTION PHASE（残りステージ）

| ステージ | 判定 | 理由 |
|---------|------|------|
| Application Design | **EXECUTE** | 新規コンポーネント（Web/Mobile/API/Auth/Payment/Store）の設計が必要。サービス層・コンポーネント依存関係の定義が必要 |
| Units Generation | **EXECUTE** | システムを4ユニットに分解：Backend API、Web Frontend、Mobile App、Infrastructure |

### CONSTRUCTION PHASE（各ユニットに対して）

| ステージ | 判定 | 理由 |
|---------|------|------|
| Functional Design | **EXECUTE** | 新規データモデル（User/Store/Menu/Order/Payment）と複雑なビジネスロジックが存在 |
| NFR Requirements | **EXECUTE** | パフォーマンス要件（500ms API）・スケーラビリティ・可用性の設計が必要 |
| NFR Design | **EXECUTE** | NFRパターン（キャッシュ・レート制限・エラーハンドリング等）の組み込み |
| Infrastructure Design | **EXECUTE** | AWSリソース（Lambda/API GW/Cognito/DynamoDB/S3/SES）のマッピングが必要 |
| Code Generation | **EXECUTE** | 常に実行（全ユニット） |
| Build and Test | **EXECUTE** | 常に実行 |

---

## 4. ユニット構成（予定）

Units Generation で詳細化しますが、以下の4ユニットを想定:

| # | ユニット名 | 内容 |
|---|---------|------|
| Unit 1 | **Backend API** | AWS Lambda + Node.js/TypeScript。Auth・Catalog・Order・Store・Payment APIを含む |
| Unit 2 | **Web Frontend** | Next.js（TypeScript）。顧客向けUI・店舗オーナーダッシュボード・管理画面 |
| Unit 3 | **Mobile App** | React Native + Expo。iOS/Android 顧客向けアプリ |
| Unit 4 | **Infrastructure** | AWS CDK（TypeScript）。全AWSリソース定義・デプロイ構成 |

---

## 5. 成功基準

- 顧客が商品検索 → カート → 決済まで一連の注文フローを完了できる
- 複数店舗がメニュー・注文を管理できる
- PayPay・LINE Pay を含む決済が機能する
- Web・モバイル両方で動作する
- ビルド・テスト手順書が揃っている
