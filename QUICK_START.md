# クイックスタートガイド

このガイドに従って、5分でSupabaseハンズオン教材を始められます!

## 前提条件

以下をインストールしてください:

- **Node.js 18以上**: [nodejs.org](https://nodejs.org/)
- **Docker Desktop**: [docker.com](https://www.docker.com/products/docker-desktop/)
- **Git**: [git-scm.com](https://git-scm.com/)

## セットアップ手順

### 1. 依存関係のインストール

```bash
# プロジェクトディレクトリに移動
cd supabase-demo

# npm パッケージをインストール
npm install

# Supabase CLI をグローバルにインストール
npm install -g supabase
```

### 2. Supabaseローカル環境の起動

```bash
# Supabase を初期化 (すでに設定済みの場合はスキップ)
# supabase init

# Dockerを起動してから以下を実行
supabase start
```

初回起動時は Docker イメージのダウンロードで数分かかります。

起動完了後、以下の情報が表示されます:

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

### 3. Supabase Studio を開く

ブラウザで以下にアクセス:

```
http://localhost:54323
```

ここでデータベース、認証、ストレージなどをすべて管理できます!

### 4. 学習を始める

[README.md](./README.md) を開いて、Step 01から順番に学習してください。

**推奨学習順序:**

1. **[Step 01: Supabase概要とアーキテクチャ](./docs/step01-overview-architecture.md)** - まずはここから!
2. **[Step 02: プロジェクトセットアップとCLI](./docs/step02-setup-cli.md)**
3. **[Step 03: PostgreSQL基礎](./docs/step03-postgresql-basics.md)**
4. ... 順番に進めてください

## よく使うコマンド

```bash
# Supabase 起動
npm run supabase:start

# Supabase 停止
npm run supabase:stop

# ステータス確認
npm run supabase:status

# データベースリセット (マイグレーション再適用)
npm run supabase:reset

# TypeScript型定義生成
npm run types:generate
```

## トラブルシューティング

### Dockerが起動しない

```bash
# Docker Desktopを起動してから実行
supabase start
```

### ポート競合エラー

```bash
# 使用中のポートを確認
lsof -i :54321

# プロセスを終了してから再起動
supabase stop
supabase start
```

### データベースをリセットしたい

```bash
supabase db reset
```

## 次のステップ

準備ができたら、[Step 01](./docs/step01-overview-architecture.md) から学習を開始してください!

---

質問や問題がある場合は、各ステップの最後にある参考リンクを確認するか、[Supabase公式ドキュメント](https://supabase.com/docs)を参照してください。

**Happy Learning! 🚀**
