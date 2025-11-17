# Step 01: Supabase概要とアーキテクチャ

## ✅ 概要

### Supabaseとは

Supabaseは「オープンソースのFirebase代替」として開発されたBaaS(Backend as a Service)プラットフォームです。
フルスタックアプリケーションに必要なバックエンド機能を、簡単に構築・デプロイできる統合プラットフォームを提供します。

**主な特徴:**
- 完全オープンソース(Apache 2.0 / MIT)
- PostgreSQLベース(世界で最も先進的なオープンソースRDBMS)
- セルフホスティング可能
- リアルタイム機能標準搭載
- 自動生成されるREST API
- 強力な認証システム
- スケーラブルなファイルストレージ

### なぜSupabaseなのか?

**従来の課題:**
- バックエンド開発には時間とコストがかかる
- データベース、認証、API、ファイルストレージを個別に構築・管理する必要がある
- リアルタイム機能の実装が複雑
- スケーラビリティの確保が困難

**Supabaseの解決策:**
- PostgreSQLの強力な機能をそのまま活用
- 必要な機能がすべて統合されたプラットフォーム
- 数分でバックエンドを構築可能
- オープンソースでベンダーロックインを回避

## 🔧 技術的な原理

### アーキテクチャ全体像

Supabaseは以下のオープンソースツールを組み合わせた統合プラットフォームです:

```
┌─────────────────────────────────────────────────────────┐
│                     Supabase Platform                    │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Database   │  │     Auth     │  │   Storage    │  │
│  │ (PostgreSQL) │  │   (GoTrue)   │  │              │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  REST API    │  │   Realtime   │  │    Edge      │  │
│  │ (PostgREST)  │  │  (Phoenix)   │  │  Functions   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                           │
│  ┌──────────────────────────────────────────────────┐   │
│  │            Supabase Studio (Dashboard)            │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### 各コンポーネントの技術詳細

#### 1. **PostgreSQL (Database)**

**技術:** PostgreSQL 15以上

**役割:**
- メインデータストア
- ACID準拠のトランザクション処理
- 強力な型システムとExtensions

**技術的特徴:**
- 世界最先端のオープンソースRDBMS
- JSON/JSONB型でNoSQLライクな操作も可能
- PostGIS(地理空間)、pgvector(AI/ML)などの強力なExtensions
- Row Level Security(RLS)によるセキュリティ

**内部の仕組み:**
```
User Request
    ↓
PostgREST (REST API生成)
    ↓
PostgreSQL (SQLクエリ実行)
    ↓
Row Level Security (アクセス制御)
    ↓
Data Response
```

#### 2. **PostgREST (Auto-generated API)**

**技術:** PostgREST (Haskell製)

**役割:**
- PostgreSQLスキーマから自動的にREST APIを生成
- HTTP経由でデータベース操作

**技術的特徴:**
- データベーススキーマの変更が即座にAPIに反映
- OpenAPI仕様準拠
- 強力なクエリフィルタリングとページネーション

**内部の仕組み:**
```sql
-- テーブル作成
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email TEXT UNIQUE,
  name TEXT
);

-- 自動的に以下のAPIが生成される:
-- GET    /users        (全件取得)
-- GET    /users?id=eq.1 (ID=1を取得)
-- POST   /users        (新規作成)
-- PATCH  /users?id=eq.1 (更新)
-- DELETE /users?id=eq.1 (削除)
```

#### 3. **GoTrue (Authentication)**

**技術:** GoTrue (Go言語製)

**役割:**
- ユーザー認証・管理
- JWT トークン発行
- OAuth統合

**技術的特徴:**
- SWT(Secure Web Token)ベースの認証
- 複数の認証プロバイダー対応(Google, GitHub, etc.)
- メール確認、パスワードリセット等の機能標準搭載

**認証フロー:**
```
1. ユーザーがログイン
    ↓
2. GoTrueが認証情報を検証
    ↓
3. JWT トークンを生成して返却
    ↓
4. クライアントはトークンをリクエストに含める
    ↓
5. PostgRESTがJWTを検証
    ↓
6. PostgreSQL RLSがユーザー権限をチェック
    ↓
7. データアクセス許可
```

#### 4. **Realtime (リアルタイム機能)**

**技術:** Phoenix Framework (Elixir製)

**役割:**
- データベース変更のリアルタイム配信
- WebSocketベースの双方向通信
- Presence(オンライン状態管理)

**技術的特徴:**
- PostgreSQL の Replication Slots を使用
- WAL(Write-Ahead Log)を監視してデータ変更を検知
- WebSocketで効率的な双方向通信

**内部の仕組み:**
```
PostgreSQL
    ↓ (Logical Replication)
WAL (Write-Ahead Log)
    ↓
Realtime Server (Phoenix)
    ↓ (WebSocket)
Connected Clients
```

#### 5. **Storage (ファイルストレージ)**

**技術:** S3互換オブジェクトストレージ

**役割:**
- ファイル・画像の保存と配信
- アクセス制御
- 画像変換(リサイズ、最適化)

**技術的特徴:**
- バケット単位でのアクセス制御
- RLSと統合したセキュリティ
- CDN統合で高速配信
- on-the-fly画像変換

#### 6. **Edge Functions**

**技術:** Deno (V8 JavaScript/TypeScriptランタイム)

**役割:**
- サーバーレス関数の実行
- カスタムビジネスロジック
- サードパーティAPI統合

**技術的特徴:**
- Deno runtimeで高速・セキュア
- TypeScriptネイティブサポート
- グローバルエッジネットワークで低レイテンシ
- npm互換性

**実行フロー:**
```
HTTP Request
    ↓
Global Edge Network (最寄りのエッジロケーション)
    ↓
Deno Runtime
    ↓
Function Code Execution
    ↓
Response
```

### データフロー全体

```
┌──────────┐
│  Client  │
└────┬─────┘
     │
     ├─────→ [Supabase Client SDK]
     │
     ├─────→ [REST API] → PostgREST → PostgreSQL
     │
     ├─────→ [Realtime] → Phoenix → PostgreSQL WAL
     │
     ├─────→ [Auth] → GoTrue → PostgreSQL (auth schema)
     │
     ├─────→ [Storage] → Storage Server → S3
     │
     └─────→ [Edge Functions] → Deno Runtime
```

## ⚖️ メリット・デメリット

### メリット

#### 1. **PostgreSQLの全機能を活用できる**
- 世界最先進のRDBMSの強力な機能
- SQL標準準拠で他システムへの移行が容易
- 豊富なExtensionsエコシステム

#### 2. **オープンソース**
- ベンダーロックインのリスクなし
- セルフホスティング可能
- コミュニティ駆動の開発
- コードの透明性とセキュリティ監査が可能

#### 3. **統合プラットフォーム**
- データベース、認証、ストレージ、APIが一体
- 別々のサービスを統合する手間が不要
- 一貫した開発体験

#### 4. **開発速度の向上**
- 自動生成API
- すぐに使える認証システム
- リアルタイム機能が標準搭載
- プロトタイプから本番まで迅速に

#### 5. **強力なセキュリティ**
- Row Level Security (RLS)
- PostgreSQLレベルでのアクセス制御
- JWT ベースの認証

#### 6. **スケーラビリティ**
- 小規模から大規模まで対応
- 必要に応じてスケールアップ/アウト
- マネージドサービスで運用負荷軽減

### デメリット

#### 1. **PostgreSQLへの依存**
- NoSQLが必要なユースケースには不向き
  - ただしJSONB型である程度カバー可能
- 超大規模分散システムには制約がある

#### 2. **学習曲線**
- PostgreSQL、SQL、RLSの知識が必要
- 適切なセキュリティ設定にはPostgreSQLの深い理解が必要

#### 3. **リアルタイム機能の制約**
- WebSocket接続数に制限あり(プランによる)
- 大量の同時接続には追加コスト

#### 4. **カスタマイズの制約**
- マネージドサービスでは一部機能に制限
- 完全な自由度にはセルフホスティングが必要

#### 5. **コスト**
- 無料枠を超えると従量課金
- データベースサイズ、API呼び出し、ストレージで料金増加
- 大規模になるとコスト管理が重要

## 💡 ユースケース

### 適しているケース

#### 1. **SaaSアプリケーション**
- マルチテナント対応(RLSで簡単に実装)
- ユーザー認証必須
- リアルタイムコラボレーション機能
- 例: プロジェクト管理ツール、CRMシステム

#### 2. **モバイルアプリバックエンド**
- iOS/Android アプリのバックエンド
- オフライン同期
- プッシュ通知
- 例: チャットアプリ、タスク管理アプリ

#### 3. **リアルタイムアプリケーション**
- ライブダッシュボード
- チャット・メッセージング
- コラボレーションツール
- 例: Slack風チャット、リアルタイムアナリティクス

#### 4. **AI/MLアプリケーション**
- pgvectorでベクトル検索
- Embeddingsの保存と類似検索
- RAG(Retrieval-Augmented Generation)システム
- 例: セマンティック検索、AIチャットボット

#### 5. **eコマース**
- 商品カタログ管理
- ユーザー認証と注文管理
- 在庫管理
- 例: オンラインストア、マーケットプレイス

### 適していないケース

#### 1. **超大規模分散システム**
- 数十億レコード、数千万同時接続
- グローバル分散が必須
- → NoSQL(Cassandra, DynamoDB等)が適切

#### 2. **リレーショナルでないデータ**
- グラフデータベースが必要
- ドキュメント指向が中心
- → Neo4j、Mongoなどが適切

#### 3. **極めて複雑なビジネスロジック**
- マイクロサービスアーキテクチャが必要
- 複雑な独自バックエンドロジック
- → カスタムバックエンド構築が適切

## 🏗️ Supabase vs 他のサービス

### Supabase vs Firebase

| 項目 | Supabase | Firebase |
|------|----------|----------|
| データベース | PostgreSQL (SQL) | Firestore (NoSQL) |
| オープンソース | ✅ 完全オープンソース | ❌ プロプライエタリ |
| セルフホスト | ✅ 可能 | ❌ 不可 |
| SQL | ✅ フルサポート | ❌ 限定的 |
| リアルタイム | ✅ 標準搭載 | ✅ 標準搭載 |
| 複雑なクエリ | ✅ SQL で自由自在 | ⚠️ 制限あり |
| ベンダーロックイン | ✅ 回避可能 | ❌ あり |

### Supabase vs AWS Amplify

| 項目 | Supabase | AWS Amplify |
|------|----------|-------------|
| 学習曲線 | 緩やか | 急(AWS知識必要) |
| 統合性 | 高い(一体型) | AWSサービス組み合わせ |
| コスト | シンプル | 複雑(複数サービス) |
| データベース | PostgreSQL | DynamoDB/RDS |
| オープンソース | ✅ | ❌ |

### Supabase vs Hasura

| 項目 | Supabase | Hasura |
|------|----------|--------|
| API タイプ | REST (PostgREST) | GraphQL |
| 統合機能 | フルスタック | GraphQL特化 |
| 認証 | 標準搭載 | 別途必要 |
| ストレージ | 標準搭載 | 別途必要 |
| Realtime | 標準搭載 | Subscriptions |

## 🎯 理解すべき重要概念

### 1. **BaaS (Backend as a Service)**
バックエンドインフラとサービスを提供するプラットフォーム。開発者はフロントエンドに集中できる。

### 2. **PostgreSQL**
最も先進的なオープンソースリレーショナルデータベース。ACID準拠、豊富な機能。

### 3. **PostgREST**
PostgreSQLスキーマから自動的にREST APIを生成するツール。データベーステーブル = APIエンドポイント。

### 4. **Row Level Security (RLS)**
PostgreSQLの機能。行レベルでアクセス制御。各ユーザーが見れるデータを制限。

### 5. **JWT (JSON Web Token)**
認証情報を含むトークン。クライアントが保持し、各リクエストで送信。

### 6. **Realtime Subscription**
データベースの変更をリアルタイムで受信。WebSocketベースの双方向通信。

### 7. **Edge Functions**
ユーザーに近いエッジロケーションで実行されるサーバーレス関数。低レイテンシ。

## 📚 次のステップ

この概要でSupabaseの全体像を理解できました。次は実際にプロジェクトをセットアップして、手を動かして学びましょう!

**次へ:** [Step 02: プロジェクトセットアップとCLI](./step02-setup-cli.md)

## 🔗 参考リンク

- [Supabase公式サイト](https://supabase.com/)
- [Supabase GitHub](https://github.com/supabase/supabase)
- [PostgreSQL公式ドキュメント](https://www.postgresql.org/docs/)
- [PostgREST公式ドキュメント](https://postgrest.org/)
- [Supabase Architecture](https://supabase.com/docs/guides/getting-started/architecture)

---

**完了チェックリスト:**
- [ ] Supabaseが何かを説明できる
- [ ] 主要な6つのコンポーネントを理解した
- [ ] PostgreSQL、PostgREST、GoTrueの役割を理解した
- [ ] メリット・デメリットを把握した
- [ ] 自分のユースケースがSupabaseに適しているか判断できる
- [ ] RLSとJWTの基本概念を理解した
