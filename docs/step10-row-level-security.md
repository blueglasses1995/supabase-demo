# Step 10: Row Level Security (RLS)

## ✅ 概要

Row Level Security (RLS) は PostgreSQL の強力な機能で、行レベルでアクセス制御を実現します。
Supabaseアプリケーションのセキュリティの要となる重要な概念です。

**学習内容:**
- RLSの概念と重要性
- ポリシーの作成と管理
- auth.uid()の活用
- マルチテナントアプリの実装

## 🔧 技術的な原理

### RLS の仕組み

```
クライアントからのクエリ
    ↓
PostgREST (JWT検証)
    ↓
auth.uid() をセッション変数に設定
    ↓
PostgreSQL クエリ実行
    ↓
RLS ポリシー適用 (WHERE句を自動追加)
    ↓
ユーザーに許可された行のみ返す
```

### RLS なしの危険性

```sql
-- RLS が無効の場合
SELECT * FROM posts;
-- すべてのユーザーの投稿が見える! (危険)

-- RLS が有効の場合
SELECT * FROM posts;
-- 内部的に以下のように変換される:
SELECT * FROM posts WHERE user_id = auth.uid();
-- 自分の投稿のみ見える (安全)
```

## ⚖️ メリット・デメリット

### メリット

1. **データベースレベルのセキュリティ**
   - アプリケーションコードをバイパスできない
   - SQLインジェクション対策

2. **シンプルな実装**
   - フロントエンドでアクセス制御不要
   - 一箇所でセキュリティ管理

3. **マルチテナント対応**
   - 簡単にデータ分離
   - スケーラブル

### デメリット

1. **複雑なポリシーのデバッグが困難**
2. **パフォーマンスへの影響** (適切なインデックスが必要)

## 🛠️ ハンズオン

### Part 1: 基本的なRLSポリシー

```sql
-- 1. RLS を有効化
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- 2. ポリシー作成: 自分の投稿のみ閲覧可能
CREATE POLICY "Users can view own posts"
  ON posts
  FOR SELECT
  USING (auth.uid() = user_id);

-- 3. ポリシー作成: 自分の投稿のみ作成可能
CREATE POLICY "Users can create own posts"
  ON posts
  FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- 4. ポリシー作成: 自分の投稿のみ更新可能
CREATE POLICY "Users can update own posts"
  ON posts
  FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- 5. ポリシー作成: 自分の投稿のみ削除可能
CREATE POLICY "Users can delete own posts"
  ON posts
  FOR DELETE
  USING (auth.uid() = user_id);
```

### Part 2: 公開/非公開を管理

```sql
-- published カラムがある場合
CREATE POLICY "Public posts are viewable by everyone"
  ON posts
  FOR SELECT
  USING (
    published = true
    OR auth.uid() = user_id
  );

-- 解説:
-- published = true: 誰でも閲覧可能
-- OR auth.uid() = user_id: または投稿者本人
```

### Part 3: ロールベースのアクセス制御

```sql
-- profiles テーブルに role カラム追加
ALTER TABLE profiles ADD COLUMN role TEXT DEFAULT 'user';

-- 管理者は全投稿を閲覧可能
CREATE POLICY "Admins can view all posts"
  ON posts
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE profiles.id = auth.uid()
      AND profiles.role = 'admin'
    )
  );

-- 管理者は全投稿を削除可能
CREATE POLICY "Admins can delete any post"
  ON posts
  FOR DELETE
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE profiles.id = auth.uid()
      AND profiles.role = 'admin'
    )
  );
```

### Part 4: リレーションを考慮したポリシー

```sql
-- comments テーブル
CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  post_id BIGINT REFERENCES posts(id),
  user_id UUID REFERENCES auth.users(id),
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- 公開投稿のコメントは誰でも閲覧可能
CREATE POLICY "Comments on public posts are viewable"
  ON comments
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM posts
      WHERE posts.id = comments.post_id
      AND posts.published = true
    )
  );

-- ログインユーザーはコメント作成可能
CREATE POLICY "Authenticated users can create comments"
  ON comments
  FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- 自分のコメントのみ削除可能
CREATE POLICY "Users can delete own comments"
  ON comments
  FOR DELETE
  USING (auth.uid() = user_id);
```

### Part 5: 組織/チームのマルチテナント

```sql
-- organizations テーブル
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- organization_members テーブル
CREATE TABLE organization_members (
  organization_id UUID REFERENCES organizations(id),
  user_id UUID REFERENCES auth.users(id),
  role TEXT NOT NULL DEFAULT 'member',
  PRIMARY KEY (organization_id, user_id)
);

-- projects テーブル (組織に紐づく)
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id),
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

ALTER TABLE projects ENABLE ROW LEVEL SECURITY;

-- 所属する組織のプロジェクトのみ閲覧可能
CREATE POLICY "Members can view organization projects"
  ON projects
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM organization_members
      WHERE organization_members.organization_id = projects.organization_id
      AND organization_members.user_id = auth.uid()
    )
  );

-- 管理者のみプロジェクト作成可能
CREATE POLICY "Admins can create projects"
  ON projects
  FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM organization_members
      WHERE organization_members.organization_id = projects.organization_id
      AND organization_members.user_id = auth.uid()
      AND organization_members.role = 'admin'
    )
  );
```

### Part 6: RLSのデバッグ

```sql
-- ポリシー一覧を確認
SELECT
  schemaname,
  tablename,
  policyname,
  permissive,
  roles,
  cmd,
  qual,
  with_check
FROM pg_policies
WHERE tablename = 'posts';

-- 現在のユーザーIDを確認
SELECT auth.uid();

-- RLS を一時的にバイパス (開発環境のみ)
ALTER TABLE posts DISABLE ROW LEVEL SECURITY;
-- 本番環境では絶対に使わない!
```

## 🎯 実践演習: ブログプラットフォーム

```sql
-- RLS 完全実装例
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- Profiles
CREATE POLICY "Public profiles are viewable by everyone"
  ON profiles FOR SELECT USING (true);

CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- Posts
CREATE POLICY "Public posts are viewable by everyone"
  ON posts FOR SELECT
  USING (published = true OR auth.uid() = user_id);

CREATE POLICY "Authenticated users can create posts"
  ON posts FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own posts"
  ON posts FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own posts"
  ON posts FOR DELETE
  USING (auth.uid() = user_id);

-- Comments
CREATE POLICY "Comments on public posts are viewable"
  ON comments FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM posts
      WHERE posts.id = comments.post_id
      AND (posts.published = true OR posts.user_id = auth.uid())
    )
  );

CREATE POLICY "Authenticated users can create comments"
  ON comments FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own comments"
  ON comments FOR DELETE
  USING (auth.uid() = user_id);
```

## 🎓 ベストプラクティス

### 1. すべてのテーブルでRLSを有効化

```sql
-- ✅ 良い例: すべてのテーブルでRLS有効
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- ❌ 悪い例: RLS無効のテーブルが混在
```

### 2. service_roleキーの使用は最小限に

```typescript
// ❌ フロントエンドで service_role は絶対使わない!
const supabase = createClient(url, SERVICE_ROLE_KEY) // 危険!

// ✅ anon キーを使用
const supabase = createClient(url, ANON_KEY)

// service_role はサーバーサイドのみ
```

### 3. インデックスの作成

```sql
-- RLS ポリシーで使うカラムにインデックス
CREATE INDEX posts_user_id_idx ON posts(user_id);
CREATE INDEX posts_published_idx ON posts(published) WHERE published = true;
```

## 📚 次のステップ

**次へ:** [Step 11: Auto-generated REST API](./step11-rest-api.md)

---

**完了チェックリスト:**
- [ ] RLSの重要性を理解した
- [ ] 基本的なポリシーを作成できた
- [ ] auth.uid()の使い方を理解した
- [ ] マルチテナントアプリを実装できた
- [ ] セキュリティのベストプラクティスを理解した
