# Supabase 完全ハンズオン教材 - 初心者から実践まで

## 📚 この教材について

このリポジトリは、Supabaseを初めて学ぶ方のための包括的なハンズオン教材です。
2025年最新バージョンの全機能を網羅し、各機能の技術的な原理、メリット・デメリット、実践的なユースケースまで詳しく解説します。

## 🎯 学習目標

- Supabaseのアーキテクチャと全体像を理解する
- PostgreSQL、認証、ストレージ、Realtime、Edge Functionsなどすべての機能を実践的に習得する
- 実際のプロダクション環境で使える知識とスキルを身につける
- 各機能の技術的な仕組みと原理を深く理解する

## 📖 カリキュラム構成

各ステップは独立した1つの機能に焦点を当て、以下の内容を含みます:

1. **機能の概要** - その機能が何をするものか
2. **技術的な原理** - どのような技術で成り立っているか
3. **メリット・デメリット** - 利点と制約
4. **ユースケース** - 実際の活用シーン
5. **ハンズオン** - 実際に手を動かして学ぶ実践演習

### ステップ一覧

#### 基礎編

- **[Step 01: Supabase概要とアーキテクチャ](./docs/step01-overview-architecture.md)**
  - Supabaseとは何か、全体像の理解
  - アーキテクチャと各コンポーネントの役割
  - 他のBaaSとの比較

- **[Step 02: プロジェクトセットアップとCLI](./docs/step02-setup-cli.md)**
  - Supabaseプロジェクトの作成
  - Supabase CLIのインストールと使い方
  - ローカル開発環境のセットアップ

#### Database編

- **[Step 03: PostgreSQL基礎](./docs/step03-postgresql-basics.md)**
  - PostgreSQLの基本概念
  - Supabase Studioでのデータベース操作
  - 基本的なSQL操作

- **[Step 04: テーブル設計とリレーション](./docs/step04-tables-relations.md)**
  - テーブル設計のベストプラクティス
  - リレーション(1対多、多対多)の実装
  - 外部キーと参照整合性

- **[Step 05: SQL関数とトリガー](./docs/step05-functions-triggers.md)**
  - PostgreSQL関数の作成と活用
  - トリガーによる自動処理
  - ストアドプロシージャの実装

- **[Step 06: PostgreSQL Extensions](./docs/step06-postgres-extensions.md)**
  - 主要なExtensionsの紹介(uuid-ossp, pgcrypto等)
  - Extensionsの有効化と活用
  - カスタムデータ型の利用

#### 認証編

- **[Step 07: Authentication基礎](./docs/step07-auth-basics.md)**
  - Supabase Authの仕組み
  - メール/パスワード認証の実装
  - JWT トークンの理解

- **[Step 08: OAuth Provider統合](./docs/step08-oauth-providers.md)**
  - Google, GitHub, Twitter等のOAuth認証
  - OAuth認証フローの理解
  - プロバイダー設定とセキュリティ

- **[Step 09: Magic Link & Phone認証](./docs/step09-magic-link-phone.md)**
  - パスワードレス認証の実装
  - Magic Linkの仕組み
  - SMS/電話番号認証

- **[Step 10: Row Level Security (RLS)](./docs/step10-row-level-security.md)**
  - RLSの概念と重要性
  - ポリシーの作成と管理
  - セキュアなマルチテナントアプリの構築

#### API編

- **[Step 11: Auto-generated REST API](./docs/step11-rest-api.md)**
  - PostgRESTの仕組み
  - 自動生成されるAPIの活用
  - クエリパラメータとフィルタリング

- **[Step 12: Supabase Client SDK](./docs/step12-client-sdk.md)**
  - JavaScript/TypeScript クライアントの使い方
  - CRUD操作の実装
  - リアルタイムサブスクリプション

#### Storage編

- **[Step 13: Storage基礎](./docs/step13-storage-basics.md)**
  - Supabase Storageの仕組み
  - バケットの作成と管理
  - ファイルのアップロード/ダウンロード

- **[Step 14: 画像変換とCDN](./docs/step14-image-transformation.md)**
  - 画像の動的リサイズと最適化
  - CDN統合によるパフォーマンス向上
  - アクセス制御とセキュリティ

#### Realtime編

- **[Step 15: Realtime - Database Changes](./docs/step15-realtime-database.md)**
  - PostgreSQL Replication Slotsの仕組み
  - データベース変更のリアルタイム監視
  - INSERT/UPDATE/DELETEイベントの処理

- **[Step 16: Realtime - Broadcast & Presence](./docs/step16-realtime-broadcast.md)**
  - Broadcastチャンネルの活用
  - Presenceによるユーザー状態管理
  - チャットアプリケーションの実装

#### Edge Functions編

- **[Step 17: Edge Functions基礎](./docs/step17-edge-functions-basics.md)**
  - Deno runtimeとEdge Computing
  - Edge Functionsの作成とデプロイ
  - APIエンドポイントの実装

- **[Step 18: Background Tasks & Webhooks](./docs/step18-background-tasks.md)**
  - バックグラウンドタスクの実装
  - Webhook処理
  - 非同期処理のベストプラクティス

#### AI/Vector編

- **[Step 19: Vector/pgvector - AI統合](./docs/step19-vector-ai.md)**
  - pgvectorの仕組み
  - Embeddingsの保存と類似検索
  - AI/MLアプリケーションとの統合

#### 開発フロー編

- **[Step 20: Local Development & Migrations](./docs/step20-local-dev-migrations.md)**
  - ローカル開発環境の完全活用
  - マイグレーションの作成と管理
  - CI/CDパイプラインの構築

## 🚀 はじめ方

### 前提条件

- Node.js 18以上
- Docker Desktop (ローカル開発用)
- Git
- テキストエディタ (VS Code推奨)

### セットアップ

```bash
# リポジトリのクローン
git clone <repository-url>
cd supabase-demo

# 依存関係のインストール
npm install

# Supabase CLIのインストール
npm install -g supabase

# ローカルSupabaseの起動
supabase init
supabase start
```

## 📂 ディレクトリ構造

```
supabase-demo/
├── docs/                    # 各ステップの詳細ドキュメント
│   ├── step01-overview-architecture.md
│   ├── step02-setup-cli.md
│   └── ...
├── examples/                # 各ステップのコード例
│   ├── step03-postgresql/
│   ├── step07-auth/
│   └── ...
├── supabase/               # Supabase設定とマイグレーション
│   ├── migrations/
│   ├── functions/
│   └── config.toml
└── README.md
```

## 🎓 学習の進め方

1. **順序通り進める**: Step 01から順番に進めることを推奨します。各ステップは前のステップの知識を前提としています。

2. **実際に手を動かす**: 読むだけでなく、必ず実際にコードを書いて動かしてみましょう。

3. **理解を深める**: 各機能の「技術的な原理」セクションで、内部の仕組みを理解しましょう。

4. **実践する**: 「ユースケース」を参考に、自分のアイデアで小さなプロジェクトを作ってみましょう。

## 📝 各ステップで学べること

各ステップのドキュメントには以下が含まれます:

- ✅ **概要**: 機能の説明と目的
- 🔧 **技術的な原理**: 内部アーキテクチャと仕組み
- ⚖️ **メリット・デメリット**: 利点と制約の理解
- 💡 **ユースケース**: 実際の活用例
- 🛠️ **ハンズオン**: ステップバイステップの実践演習
- 🎯 **ベストプラクティス**: プロダクション環境での推奨事項
- 📚 **参考リンク**: 公式ドキュメントとリソース

## 🌟 このカリキュラムの特徴

1. **最新バージョン対応**: 2025年時点の最新機能をすべて網羅
2. **技術的深掘り**: 表面的な使い方だけでなく、内部の仕組みまで解説
3. **実践重視**: 実際のプロダクション環境で使える知識
4. **段階的学習**: 1ステップ1機能で確実に習得
5. **日本語完全対応**: すべて日本語で詳しく解説

## 🔗 リソース

- [Supabase 公式ドキュメント](https://supabase.com/docs)
- [Supabase GitHub](https://github.com/supabase/supabase)
- [PostgreSQL ドキュメント](https://www.postgresql.org/docs/)
- [Deno ドキュメント](https://deno.land/manual)

## 📄 ライセンス

MIT License

## 🤝 コントリビューション

このハンズオン教材へのフィードバックや改善提案を歓迎します!

---

**さあ、Supabaseの学習を始めましょう! 🚀**

まずは [Step 01: Supabase概要とアーキテクチャ](./docs/step01-overview-architecture.md) から始めてください。
