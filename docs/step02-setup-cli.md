# Step 02: プロジェクトセットアップとCLI

## ✅ 概要

このステップでは、Supabaseプロジェクトをセットアップし、Supabase CLIを使ったローカル開発環境を構築します。
Supabase CLIを使うことで、ローカルでSupabaseの全機能を開発・テストでき、マイグレーション管理も簡単になります。

**学習内容:**
- Supabaseプロジェクトの作成
- Supabase CLIのインストールと使い方
- ローカル開発環境のセットアップ
- プロジェクト構造の理解

## 🔧 技術的な原理

### Supabase CLIの仕組み

Supabase CLIは、ローカルマシンでSupabaseスタック全体をDocker Compose経由で起動します。

**アーキテクチャ:**
```
Supabase CLI
    ↓
Docker Compose
    ↓
┌─────────────────────────────────────┐
│ PostgreSQL Container                │
│ PostgREST Container (API)           │
│ GoTrue Container (Auth)             │
│ Realtime Container                  │
│ Storage Container                   │
│ Kong Gateway (API Gateway)          │
│ Supabase Studio (UI)                │
└─────────────────────────────────────┘
```

**主要コンポーネント:**

1. **PostgreSQL**: データベース本体
2. **Kong Gateway**: APIゲートウェイ、すべてのリクエストのルーティング
3. **PostgREST**: REST APIサーバー
4. **GoTrue**: 認証サーバー
5. **Realtime**: WebSocketサーバー
6. **Storage**: ファイルストレージサーバー
7. **Supabase Studio**: Web管理画面(localhost:54323)

### CLIとクラウドの関係

```
開発フロー:

1. ローカル開発 (Supabase CLI)
   ↓
   - ローカルでテスト
   - マイグレーション作成
   - Edge Functions開発

2. マイグレーション管理
   ↓
   - supabase db diff (変更検出)
   - supabase db push (クラウドへ反映)

3. 本番環境 (Supabase Cloud)
   ↓
   - マイグレーション適用
   - Edge Functionsデプロイ
```

## ⚖️ メリット・デメリット

### メリット

#### 1. **完全なローカル開発環境**
- インターネット接続不要で開発可能
- クラウド環境を消費せずにテスト
- 無料で無制限に利用可能

#### 2. **マイグレーション管理**
- データベース変更を追跡
- バージョン管理が容易
- チーム開発でのコンフリクト防止

#### 3. **本番環境との一貫性**
- 同じDockerイメージを使用
- ローカルと本番で動作が一致
- 環境差異によるバグを削減

#### 4. **高速な開発サイクル**
- 即座に変更を確認
- デプロイ待ち時間なし
- CI/CDパイプライン統合

#### 5. **オフライン開発**
- ネットワーク障害時も開発継続
- 飛行機の中でも作業可能

### デメリット

#### 1. **リソース消費**
- Docker実行にメモリ必要(推奨4GB以上)
- ディスク容量消費
- バッテリー消費が多い

#### 2. **初期セットアップ**
- Dockerのインストールが必要
- 初回起動に時間がかかる
- ポート競合の可能性

#### 3. **完全な機能パリティではない**
- 一部のクラウド専用機能は利用不可
- スケーリング動作の完全再現は不可

#### 4. **バージョン管理の複雑さ**
- マイグレーションファイルの管理が必要
- チーム間での同期が重要

## 💡 ユースケース

### CLI を使うべきケース

1. **新機能の開発**
   - ローカルで安全にテスト
   - 本番データに影響なし

2. **チーム開発**
   - マイグレーションでDB変更を管理
   - Git で変更履歴を追跡

3. **CI/CDパイプライン**
   - 自動テスト環境
   - ステージング環境の構築

4. **オフライン開発**
   - 通勤時間の活用
   - ネットワーク制限がある環境

### クラウドのみで良いケース

1. **シンプルなプロトタイプ**
   - 個人プロジェクト
   - PoC (Proof of Concept)

2. **ノーコード的な利用**
   - Studio UIのみで完結
   - 複雑なマイグレーション不要

## 🛠️ ハンズオン

### 前提条件

```bash
# 必要なツール
- Node.js 18以上
- Docker Desktop
- Git
```

### Step 1: Supabase CLIのインストール

**macOS / Linux:**
```bash
# npmでインストール
npm install -g supabase

# または Homebrew (macOS)
brew install supabase/tap/supabase
```

**Windows:**
```bash
# npm でインストール
npm install -g supabase

# または Scoop
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase
```

**インストール確認:**
```bash
supabase --version
# 出力例: 1.142.2
```

### Step 2: Dockerのインストールと起動

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/)をダウンロード
2. インストールして起動
3. 動作確認:
```bash
docker --version
# 出力例: Docker version 24.0.7
```

### Step 3: Supabaseプロジェクトの初期化

```bash
# プロジェクトディレクトリを作成
mkdir my-supabase-app
cd my-supabase-app

# Supabase プロジェクトを初期化
supabase init
```

**生成されるファイル構造:**
```
my-supabase-app/
├── supabase/
│   ├── config.toml          # Supabase 設定ファイル
│   ├── seed.sql             # 初期データ
│   ├── migrations/          # マイグレーションファイル
│   └── functions/           # Edge Functions
└── .gitignore
```

### Step 4: ローカルSupabaseの起動

```bash
supabase start
```

**初回起動時:**
- 必要なDockerイメージをダウンロード(数分かかります)
- すべてのコンテナを起動
- 初期設定を実行

**起動完了時の出力例:**
```
Started supabase local development setup.

         API URL: http://localhost:54321
     GraphQL URL: http://localhost:54321/graphql/v1
          DB URL: postgresql://postgres:postgres@localhost:54322/postgres
      Studio URL: http://localhost:54323
    Inbucket URL: http://localhost:54324
      JWT secret: super-secret-jwt-token-with-at-least-32-characters-long
        anon key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
service_role key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**重要な URL:**
- **Studio**: `http://localhost:54323` - 管理画面
- **API**: `http://localhost:54321` - REST API
- **DB**: `postgresql://postgres:postgres@localhost:54322/postgres`
- **Inbucket**: `http://localhost:54324` - メールテスト用

### Step 5: Supabase Studioにアクセス

ブラウザで `http://localhost:54323` を開く

**Studio でできること:**
- テーブル作成・編集
- SQL エディタ
- 認証ユーザー管理
- ストレージバケット管理
- Edge Functions管理
- ログとメトリクス確認

### Step 6: 最初のテーブルを作成

**方法1: Studio UI で作成**

1. Studio を開く
2. 「Table Editor」→「New Table」
3. テーブル名: `todos`
4. カラム追加:
   - `id` (int8, primary key, auto-increment)
   - `title` (text)
   - `is_complete` (bool, default: false)
   - `created_at` (timestamptz, default: now())
5. 「Save」

**方法2: SQL エディタで作成**

Studio の「SQL Editor」で実行:

```sql
-- todos テーブルを作成
CREATE TABLE todos (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  is_complete BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- テストデータを挿入
INSERT INTO todos (title) VALUES
  ('Learn Supabase'),
  ('Build an app'),
  ('Deploy to production');
```

### Step 7: マイグレーションファイルの作成

現在のデータベース状態からマイグレーションを作成:

```bash
# 変更を検出してマイグレーションファイルを作成
supabase db diff -f create_todos_table

# 生成されたファイルを確認
cat supabase/migrations/20240101000000_create_todos_table.sql
```

**マイグレーションファイルの例:**
```sql
-- supabase/migrations/20240101000000_create_todos_table.sql

create table "public"."todos" (
  "id" bigserial primary key,
  "title" text not null,
  "is_complete" boolean default false,
  "created_at" timestamptz default now()
);
```

### Step 8: データベースのリセットと再構築

```bash
# データベースをリセット(全データ削除)
supabase db reset

# マイグレーションが自動的に再適用される
# seed.sql のデータも自動投入
```

### Step 9: Supabase の停止と再起動

```bash
# Supabase を停止
supabase stop

# 再起動
supabase start
```

## 🎯 Supabase CLI 主要コマンド

### プロジェクト管理

```bash
# 初期化
supabase init

# ローカル環境起動
supabase start

# ローカル環境停止
supabase stop

# ステータス確認
supabase status

# クラウドプロジェクトにリンク
supabase link --project-ref <project-id>
```

### データベース管理

```bash
# マイグレーション作成
supabase migration new <migration_name>

# 変更を検出してマイグレーション作成
supabase db diff -f <migration_name>

# マイグレーション適用
supabase db push

# データベースリセット
supabase db reset

# リモートDBの変更をローカルに取得
supabase db pull
```

### Edge Functions

```bash
# 新しい関数作成
supabase functions new <function-name>

# ローカルで関数を実行
supabase functions serve

# 関数をデプロイ
supabase functions deploy <function-name>
```

### その他

```bash
# TypeScript型定義を生成
supabase gen types typescript --local > types/supabase.ts

# シークレット管理
supabase secrets set KEY=value
supabase secrets list

# ログ確認
supabase logs
```

## 📂 プロジェクト構造の詳細

```
my-supabase-app/
├── supabase/
│   ├── config.toml           # Supabase設定
│   ├── seed.sql              # 初期データ(開発用)
│   │
│   ├── migrations/           # データベースマイグレーション
│   │   ├── 20240101000000_create_todos.sql
│   │   └── 20240102000000_add_users.sql
│   │
│   └── functions/            # Edge Functions
│       ├── hello/
│       │   └── index.ts
│       └── webhook/
│           └── index.ts
│
├── src/                      # アプリケーションコード
├── types/                    # TypeScript型定義
│   └── supabase.ts          # 自動生成される型
│
└── .env.local               # 環境変数
```

### config.toml の主要設定

```toml
# supabase/config.toml

[api]
# ポート設定
port = 54321
enabled = true

[db]
# データベースポート
port = 54322

[studio]
# Studio ポート
port = 54323
enabled = true

[auth]
# 認証設定
enabled = true
site_url = "http://localhost:3000"

[auth.email]
# メール認証設定
enable_signup = true
enable_confirmations = false  # ローカルでは無効化推奨
```

## 🔐 環境変数の設定

### ローカル開発用

```bash
# .env.local ファイルを作成
cat > .env.local << EOF
NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
EOF
```

### 本番環境用

```bash
# .env.production
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

## 🚀 クラウドプロジェクトとの連携

### Supabase Cloud プロジェクト作成

1. [supabase.com](https://supabase.com) でアカウント作成
2. 「New Project」をクリック
3. プロジェクト名、データベースパスワード、リージョンを設定
4. プロジェクト作成(数分かかります)

### ローカルとクラウドのリンク

```bash
# クラウドプロジェクトにリンク
supabase link --project-ref <project-ref>

# project-refはプロジェクトのURLから取得
# 例: https://abcdefghijklmnop.supabase.co
# project-ref = abcdefghijklmnop
```

### ローカルの変更をクラウドにプッシュ

```bash
# マイグレーションをクラウドに適用
supabase db push

# Edge Functions をデプロイ
supabase functions deploy
```

### クラウドの変更をローカルにプル

```bash
# リモートの変更を取得
supabase db pull
```

## 🎓 ベストプラクティス

### 1. **マイグレーションファイルの管理**

```bash
# ✅ 良い例: 説明的な名前
supabase migration new create_users_table
supabase migration new add_email_verification
supabase migration new create_rls_policies

# ❌ 悪い例: 不明確な名前
supabase migration new update
supabase migration new fix
```

### 2. **seed.sql の活用**

開発用の初期データを`seed.sql`に記述:

```sql
-- supabase/seed.sql

-- テストユーザー
INSERT INTO auth.users (id, email) VALUES
  ('11111111-1111-1111-1111-111111111111', 'test@example.com');

-- テストデータ
INSERT INTO todos (title, user_id) VALUES
  ('Test Todo 1', '11111111-1111-1111-1111-111111111111'),
  ('Test Todo 2', '11111111-1111-1111-1111-111111111111');
```

### 3. **環境ごとの設定分離**

```bash
.env.local          # ローカル開発
.env.development    # 開発環境
.env.staging        # ステージング環境
.env.production     # 本番環境
```

### 4. **型安全性の確保**

```bash
# データベーススキーマから TypeScript 型を生成
supabase gen types typescript --local > types/supabase.ts

# クライアントコードで使用
import { Database } from './types/supabase'
```

### 5. **Git での管理**

```gitignore
# .gitignore

# Supabase
.supabase/
**/supabase/.branches
**/supabase/.temp

# 環境変数
.env*.local
.env.production
```

## 🐛 トラブルシューティング

### ポート競合エラー

```bash
Error: Port 54321 is already in use

# 解決策1: 使用中のプロセスを停止
lsof -i :54321
kill -9 <PID>

# 解決策2: config.toml でポート変更
[api]
port = 54325
```

### Docker メモリ不足

```bash
Error: Docker has insufficient memory

# 解決策: Docker Desktop の設定
# Settings → Resources → Memory を 4GB 以上に増やす
```

### マイグレーションエラー

```bash
Error: Migration failed

# 解決策: データベースリセット
supabase db reset

# または特定のマイグレーションを修正
# supabase/migrations/xxxxx.sql を編集
```

## 📚 次のステップ

ローカル開発環境が整いました! 次はPostgreSQLの基礎を学び、実際にデータベースを操作してみましょう。

**次へ:** [Step 03: PostgreSQL基礎](./step03-postgresql-basics.md)

## 🔗 参考リンク

- [Supabase CLI ドキュメント](https://supabase.com/docs/guides/cli)
- [Local Development](https://supabase.com/docs/guides/cli/local-development)
- [Managing Environments](https://supabase.com/docs/guides/cli/managing-environments)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

---

**完了チェックリスト:**
- [ ] Supabase CLI をインストールした
- [ ] Docker Desktop をインストールした
- [ ] `supabase init` でプロジェクトを初期化した
- [ ] `supabase start` でローカル環境を起動した
- [ ] Supabase Studio にアクセスできた
- [ ] 最初のテーブルを作成した
- [ ] マイグレーションファイルを作成した
- [ ] 主要な CLI コマンドを理解した
