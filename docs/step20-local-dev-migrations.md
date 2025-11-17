# Step 20: Local Development & Migrations

## ✅ 概要

最終ステップでは、本番レベルの開発フローを学びます。
マイグレーション管理、CI/CD、チーム開発のベストプラクティスを習得します。

**学習内容:**
- マイグレーション戦略
- 環境管理 (Local/Staging/Production)
- CI/CD パイプライン
- チーム開発フロー

## 🛠️ ハンズオン

### Part 1: マイグレーション作成

```bash
# 新しいマイグレーション作成
supabase migration new add_user_profiles

# 変更を検出して自動生成
supabase db diff -f add_new_columns

# マイグレーションファイル編集
# supabase/migrations/20240101000000_add_user_profiles.sql
```

```sql
-- supabase/migrations/20240101000000_add_user_profiles.sql

-- テーブル作成
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users ON DELETE CASCADE,
  username TEXT UNIQUE,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- RLS 有効化
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- ポリシー作成
CREATE POLICY "Public profiles are viewable by everyone"
  ON profiles FOR SELECT
  USING (true);

CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- インデックス
CREATE INDEX profiles_username_idx ON profiles(username);

-- トリガー
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION handle_new_user();
```

### Part 2: ロールバック可能なマイグレーション

```sql
-- UP (適用)
CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  price NUMERIC(10,2)
);

-- DOWN (ロールバック) - コメントで記載
-- DROP TABLE products;

-- マイグレーションをロールバックする場合は
-- 新しいマイグレーションを作成してDROP TABLE
```

### Part 3: 環境ごとの設定

```bash
# .env.local (ローカル開発)
SUPABASE_URL=http://localhost:54321
SUPABASE_ANON_KEY=local-anon-key

# .env.staging (ステージング)
SUPABASE_URL=https://staging.supabase.co
SUPABASE_ANON_KEY=staging-anon-key

# .env.production (本番)
SUPABASE_URL=https://production.supabase.co
SUPABASE_ANON_KEY=production-anon-key
```

### Part 4: GitHub Actions CI/CD

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - uses: supabase/setup-cli@v1
        with:
          version: latest

      - name: Start Supabase
        run: supabase start

      - name: Run tests
        run: npm test

      - name: Stop Supabase
        run: supabase stop

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v3

      - uses: supabase/setup-cli@v1
        with:
          version: latest

      - name: Link to Supabase
        run: |
          supabase link --project-ref ${{ secrets.SUPABASE_PROJECT_ID }}
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}

      - name: Push migrations
        run: supabase db push

      - name: Deploy Edge Functions
        run: supabase functions deploy
```

### Part 5: チーム開発フロー

```bash
# 開発者Aがマイグレーション作成
git checkout -b feature/add-comments
supabase migration new add_comments_table
# マイグレーションファイル編集
git add supabase/migrations/
git commit -m "Add comments table migration"
git push origin feature/add-comments

# 開発者Bが最新の変更を取得
git pull origin main
supabase db reset  # ローカルDBをマイグレーションから再構築

# マージ後、本番へデプロイ
supabase link --project-ref production-id
supabase db push  # マイグレーションを本番に適用
```

### Part 6: データベースのバックアップ

```bash
# ローカルDBをダンプ
supabase db dump -f backup.sql

# リモートDBをダンプ
supabase db dump --db-url postgresql://user:pass@host:5432/dbname -f remote_backup.sql

# バックアップから復元
psql -h localhost -p 54322 -U postgres -d postgres < backup.sql
```

### Part 7: シード データ

```sql
-- supabase/seed.sql

-- テストユーザー
INSERT INTO auth.users (id, email, encrypted_password)
VALUES
  ('11111111-1111-1111-1111-111111111111', 'test@example.com', crypt('password', gen_salt('bf')));

-- テストデータ
INSERT INTO profiles (id, username, full_name) VALUES
  ('11111111-1111-1111-1111-111111111111', 'testuser', 'Test User');

INSERT INTO posts (user_id, title, content, published) VALUES
  ('11111111-1111-1111-1111-111111111111', 'First Post', 'Content...', true),
  ('11111111-1111-1111-1111-111111111111', 'Second Post', 'More content...', true);
```

```bash
# シードデータを投入
supabase db reset  # マイグレーション + seed.sql 実行
```

## 🎓 本番環境のベストプラクティス

### 1. マイグレーション管理

```bash
# ✅ 良い例: 小さく頻繁にマイグレーション
supabase migration new add_user_role
supabase migration new add_email_index

# ❌ 悪い例: 大きな変更を1つのマイグレーションに
```

### 2. RLSは必須

```sql
-- ✅ すべてのテーブルでRLS有効化
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- ❌ RLS無効は絶対NG
ALTER TABLE sensitive_data DISABLE ROW LEVEL SECURITY; -- 危険!
```

### 3. インデックスの最適化

```sql
-- ✅ よく検索されるカラムにインデックス
CREATE INDEX posts_user_id_idx ON posts(user_id);
CREATE INDEX posts_created_at_idx ON posts(created_at DESC);

-- ✅ 複合インデックス
CREATE INDEX posts_user_published_idx ON posts(user_id, published) WHERE published = true;
```

## 🎉 まとめ

おめでとうございます! Supabaseの全機能を学習しました。

**習得したスキル:**
- PostgreSQLデータベース設計
- 認証とセキュリティ (RLS)
- REST API と型安全な開発
- ファイルストレージ
- リアルタイム機能
- Edge Functions
- AI/ML統合 (pgvector)
- 本番レベルの開発フロー

**次のアクション:**
1. 実際のプロジェクトで実践
2. Supabase コミュニティに参加
3. 公式ドキュメントで深掘り

---

**完了チェックリスト:**
- [ ] マイグレーション管理を理解した
- [ ] CI/CDパイプラインを構築できた
- [ ] チーム開発フローを理解した
- [ ] 本番環境のベストプラクティスを習得した
- [ ] 20ステップすべて完了!
