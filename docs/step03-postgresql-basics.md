# Step 03: PostgreSQL基礎

## ✅ 概要

Supabaseの中核はPostgreSQL - 世界で最も先進的なオープンソースリレーショナルデータベースです。
このステップでは、PostgreSQLの基本概念とSupabase Studioでのデータベース操作を学びます。

**学習内容:**
- PostgreSQLの基本概念
- Supabase Studioでのテーブル操作
- SQL の基本(CRUD操作)
- データ型とConstraints
- クエリの実行

## 🔧 技術的な原理

### PostgreSQLとは

**PostgreSQL**は1996年から開発されている成熟したRDBMSです。

**主な特徴:**
- **ACID準拠**: トランザクションの信頼性
- **MVCC**: 多版同時実行制御で高い並行性
- **強力な型システム**: 豊富なデータ型
- **Extensions**: 機能拡張が可能
- **JSONB**: NoSQLライクなドキュメント保存

### Supabaseで使えるPostgreSQL機能

```
PostgreSQL 15+
├── Standard SQL (SELECT, INSERT, UPDATE, DELETE)
├── Advanced Features
│   ├── Window Functions (集計関数の高度な使い方)
│   ├── CTEs (Common Table Expressions)
│   ├── Triggers & Functions
│   └── Full-Text Search
├── Data Types
│   ├── 基本型 (INTEGER, TEXT, BOOLEAN, etc.)
│   ├── JSONB (JSON Binary)
│   ├── ARRAY
│   ├── UUID
│   └── TIMESTAMPTZ (タイムゾーン付き日時)
└── Extensions
    ├── uuid-ossp (UUID生成)
    ├── pgcrypto (暗号化)
    ├── pg_trgm (あいまい検索)
    └── pgvector (AI/ML ベクトル検索)
```

### データの保存方法

PostgreSQLは**行指向ストレージ**を使用:

```
Table: users
┌────┬───────────┬──────────────────┬────────────────┐
│ id │   name    │      email       │  created_at    │
├────┼───────────┼──────────────────┼────────────────┤
│ 1  │ Alice     │ alice@email.com  │ 2024-01-01...  │
│ 2  │ Bob       │ bob@email.com    │ 2024-01-02...  │
│ 3  │ Charlie   │ charlie@email.com│ 2024-01-03...  │
└────┴───────────┴──────────────────┴────────────────┘

各行は連続してディスクに保存される
→ 行全体の読み書きが高速
→ トランザクション処理に適している
```

## ⚖️ メリット・デメリット

### メリット

#### 1. **SQL標準準拠**
- 標準SQLが使える
- 他のデータベースからの移行が容易
- 既存のSQL知識を活用可能

#### 2. **強力なデータ整合性**
- ACID保証
- 外部キー制約
- CHECK制約
- トランザクション管理

#### 3. **豊富な機能**
- 複雑なクエリが可能
- サブクエリ、JOIN、Window Functions
- Full-Text Search標準搭載

#### 4. **柔軟性**
- JSONB型でNoSQLライクな使い方
- 配列型で複数値を保存
- カスタム型の定義

#### 5. **オープンソース**
- ライセンス費用不要
- コミュニティサポート
- 透明性の高い開発

### デメリット

#### 1. **学習曲線**
- SQLの学習が必要
- 適切なスキーマ設計には経験が必要
- インデックス最適化の知識が必要

#### 2. **スケーリングの複雑さ**
- 水平スケーリングが難しい(垂直スケーリングが基本)
- シャーディングが複雑

#### 3. **NoSQLに比べてスキーマが固定的**
- スキーマ変更にマイグレーションが必要
- 柔軟性はJSONBである程度カバー可能

## 💡 ユースケース

### PostgreSQLが適している

1. **トランザクション処理が重要**
   - 金融アプリケーション
   - eコマース(注文処理)
   - 会計システム

2. **複雑なクエリが必要**
   - レポート生成
   - データ分析
   - 複雑な集計

3. **データ整合性が重要**
   - ユーザー管理システム
   - 在庫管理
   - 予約システム

4. **リレーショナルなデータ**
   - ユーザーと投稿の関係
   - 注文と商品の関係
   - 組織の階層構造

## 🛠️ ハンズオン

### Part 1: テーブル作成

#### Studio UI でテーブル作成

1. Supabase Studio (`http://localhost:54323`) を開く
2. 左メニュー「Table Editor」をクリック
3. 「New Table」をクリック

**テーブル設定:**
```
Name: posts
Description: Blog posts table

Columns:
┌──────────────┬──────────┬────────────────────┬─────────┐
│ Name         │ Type     │ Default Value      │ Extra   │
├──────────────┼──────────┼────────────────────┼─────────┤
│ id           │ int8     │ (auto-increment)   │ PK      │
│ title        │ text     │                    │ NOT NULL│
│ content      │ text     │                    │         │
│ user_id      │ uuid     │ auth.uid()         │         │
│ published    │ bool     │ false              │         │
│ created_at   │ timestamptz│ now()            │         │
│ updated_at   │ timestamptz│ now()            │         │
└──────────────┴──────────┴────────────────────┴─────────┘
```

4. 「Save」をクリック

#### SQL でテーブル作成

Studio の「SQL Editor」で実行:

```sql
-- posts テーブルを作成
CREATE TABLE posts (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  content TEXT,
  user_id UUID REFERENCES auth.users(id),
  published BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- インデックスを作成(検索高速化)
CREATE INDEX posts_user_id_idx ON posts(user_id);
CREATE INDEX posts_created_at_idx ON posts(created_at DESC);
```

### Part 2: データ型の理解

#### 主要なデータ型

```sql
-- 数値型
CREATE TABLE numeric_examples (
  small_int SMALLINT,      -- -32768 to 32767
  integer_val INTEGER,     -- -2147483648 to 2147483647
  big_int BIGINT,          -- 大きな整数
  decimal_val NUMERIC(10,2), -- 10桁、小数点以下2桁
  float_val REAL,          -- 浮動小数点
  money_val MONEY          -- 通貨型
);

-- 文字列型
CREATE TABLE string_examples (
  short_text VARCHAR(100), -- 最大100文字
  long_text TEXT,          -- 無制限
  fixed_char CHAR(10)      -- 固定10文字
);

-- 日時型
CREATE TABLE datetime_examples (
  date_only DATE,                    -- 日付のみ
  time_only TIME,                    -- 時刻のみ
  timestamp_val TIMESTAMP,           -- タイムゾーンなし
  timestamptz_val TIMESTAMPTZ        -- タイムゾーン付き (推奨!)
);

-- Boolean型
CREATE TABLE boolean_example (
  is_active BOOLEAN DEFAULT true,
  is_deleted BOOLEAN DEFAULT false
);

-- UUID型 (ユニークID)
CREATE TABLE uuid_example (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT
);

-- JSON型
CREATE TABLE json_examples (
  metadata JSON,           -- JSON テキスト
  data JSONB               -- JSON Binary (推奨!)
);

-- 配列型
CREATE TABLE array_examples (
  tags TEXT[],             -- 文字列配列
  numbers INTEGER[]        -- 整数配列
);
```

### Part 3: CRUD操作

#### Create (INSERT)

```sql
-- 単一行の挿入
INSERT INTO posts (title, content, published)
VALUES ('My First Post', 'This is the content', true);

-- 複数行の挿入
INSERT INTO posts (title, content, published) VALUES
  ('Post 1', 'Content 1', true),
  ('Post 2', 'Content 2', false),
  ('Post 3', 'Content 3', true);

-- 挿入して結果を返す
INSERT INTO posts (title, content)
VALUES ('New Post', 'Content')
RETURNING *;

-- 挿入して特定のカラムを返す
INSERT INTO posts (title, content)
VALUES ('Another Post', 'More content')
RETURNING id, created_at;
```

#### Read (SELECT)

```sql
-- すべてのデータを取得
SELECT * FROM posts;

-- 特定のカラムのみ取得
SELECT id, title, created_at FROM posts;

-- 条件で絞り込み
SELECT * FROM posts
WHERE published = true;

-- 複数条件
SELECT * FROM posts
WHERE published = true
  AND created_at > '2024-01-01';

-- LIKE でパターンマッチ
SELECT * FROM posts
WHERE title LIKE '%Supabase%';

-- IN で複数値マッチ
SELECT * FROM posts
WHERE id IN (1, 2, 3);

-- ORDER BY でソート
SELECT * FROM posts
ORDER BY created_at DESC;

-- LIMIT で件数制限
SELECT * FROM posts
ORDER BY created_at DESC
LIMIT 10;

-- OFFSET でページネーション
SELECT * FROM posts
ORDER BY created_at DESC
LIMIT 10 OFFSET 20;  -- 21-30件目

-- COUNT で件数取得
SELECT COUNT(*) FROM posts;

-- GROUP BY で集計
SELECT published, COUNT(*) as count
FROM posts
GROUP BY published;
```

#### Update (UPDATE)

```sql
-- 特定の行を更新
UPDATE posts
SET published = true
WHERE id = 1;

-- 複数カラムを更新
UPDATE posts
SET
  title = 'Updated Title',
  content = 'Updated Content',
  updated_at = now()
WHERE id = 1;

-- 条件に合うすべての行を更新
UPDATE posts
SET published = true
WHERE created_at < '2024-01-01';

-- 更新して結果を返す
UPDATE posts
SET published = true
WHERE id = 1
RETURNING *;
```

#### Delete (DELETE)

```sql
-- 特定の行を削除
DELETE FROM posts
WHERE id = 1;

-- 条件に合うすべての行を削除
DELETE FROM posts
WHERE created_at < '2023-01-01';

-- 削除して結果を返す
DELETE FROM posts
WHERE id = 1
RETURNING *;

-- すべてのデータを削除 (注意!)
DELETE FROM posts;

-- TRUNCATE (高速削除、AUTO INCREMENTもリセット)
TRUNCATE TABLE posts;
```

### Part 4: Constraints (制約)

制約はデータの整合性を保証します。

```sql
CREATE TABLE users (
  -- PRIMARY KEY (主キー)
  id BIGSERIAL PRIMARY KEY,

  -- UNIQUE (一意制約)
  email TEXT UNIQUE NOT NULL,
  username TEXT UNIQUE NOT NULL,

  -- NOT NULL (必須)
  name TEXT NOT NULL,

  -- DEFAULT (デフォルト値)
  role TEXT DEFAULT 'user',
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now(),

  -- CHECK (値の範囲制約)
  age INTEGER CHECK (age >= 0 AND age <= 150),

  -- 複数カラムでの UNIQUE
  UNIQUE(email, username)
);

-- 外部キー制約の例
CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  post_id BIGINT REFERENCES posts(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

**外部キーのオプション:**
- `ON DELETE CASCADE`: 親が削除されたら子も削除
- `ON DELETE SET NULL`: 親が削除されたら NULL に設定
- `ON DELETE RESTRICT`: 子がある場合は親を削除できない (デフォルト)

### Part 5: インデックス

インデックスはクエリを高速化します。

```sql
-- 単一カラムのインデックス
CREATE INDEX posts_title_idx ON posts(title);

-- 複数カラムのインデックス
CREATE INDEX posts_user_published_idx ON posts(user_id, published);

-- ユニークインデックス
CREATE UNIQUE INDEX users_email_idx ON posts(email);

-- 部分インデックス (条件付き)
CREATE INDEX posts_published_idx ON posts(created_at)
WHERE published = true;

-- JSONB フィールドのインデックス
CREATE INDEX posts_metadata_idx ON posts USING gin(metadata);

-- テキスト検索用インデックス
CREATE INDEX posts_title_search_idx ON posts USING gin(to_tsvector('english', title));

-- インデックスの削除
DROP INDEX posts_title_idx;
```

### Part 6: トランザクション

```sql
-- トランザクション開始
BEGIN;

-- 複数の操作を実行
INSERT INTO posts (title, content) VALUES ('Post 1', 'Content 1');
UPDATE users SET post_count = post_count + 1 WHERE id = 1;

-- すべて成功したらコミット
COMMIT;

-- 失敗したらロールバック
ROLLBACK;
```

**実用例:**

```sql
-- 銀行振込のような操作
BEGIN;

-- A さんの口座から引き落とし
UPDATE accounts SET balance = balance - 100 WHERE user_id = 'user_a';

-- B さんの口座に入金
UPDATE accounts SET balance = balance + 100 WHERE user_id = 'user_b';

-- 両方成功したらコミット
COMMIT;

-- どちらかが失敗したらロールバックで両方取り消し
```

## 🎯 実践演習

### 演習1: ブログシステムのデータベース設計

```sql
-- ユーザーテーブル (auth.users を使用)
-- 追加のユーザー情報
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  username TEXT UNIQUE NOT NULL,
  bio TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 投稿テーブル
CREATE TABLE posts (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  content TEXT,
  excerpt TEXT,
  published BOOLEAN DEFAULT false,
  published_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- タグテーブル
CREATE TABLE tags (
  id BIGSERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  slug TEXT UNIQUE NOT NULL
);

-- 投稿とタグの多対多リレーション
CREATE TABLE post_tags (
  post_id BIGINT REFERENCES posts(id) ON DELETE CASCADE,
  tag_id BIGINT REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (post_id, tag_id)
);

-- コメントテーブル
CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  post_id BIGINT REFERENCES posts(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- インデックス作成
CREATE INDEX posts_user_id_idx ON posts(user_id);
CREATE INDEX posts_published_idx ON posts(published) WHERE published = true;
CREATE INDEX comments_post_id_idx ON comments(post_id);
```

### 演習2: データ挿入と検索

```sql
-- タグを挿入
INSERT INTO tags (name, slug) VALUES
  ('PostgreSQL', 'postgresql'),
  ('Supabase', 'supabase'),
  ('Tutorial', 'tutorial');

-- 投稿を挿入
INSERT INTO posts (user_id, title, slug, content, published)
VALUES (
  auth.uid(),
  'Getting Started with Supabase',
  'getting-started-with-supabase',
  'This is a comprehensive guide...',
  true
) RETURNING id;

-- 投稿にタグを関連付け
INSERT INTO post_tags (post_id, tag_id)
SELECT 1, id FROM tags WHERE slug IN ('supabase', 'tutorial');

-- タグ付き投稿を検索
SELECT p.*, array_agg(t.name) as tags
FROM posts p
LEFT JOIN post_tags pt ON p.id = pt.post_id
LEFT JOIN tags t ON pt.tag_id = t.id
WHERE p.published = true
GROUP BY p.id
ORDER BY p.created_at DESC;
```

## 🎓 ベストプラクティス

### 1. **適切なデータ型を選ぶ**

```sql
-- ✅ 良い例
created_at TIMESTAMPTZ DEFAULT now()  -- タイムゾーン付き
price NUMERIC(10, 2)                  -- 正確な小数点

-- ❌ 悪い例
created_at TEXT                       -- 文字列で日時を保存
price REAL                            -- 浮動小数点で金額
```

### 2. **NOT NULL を活用**

```sql
-- ✅ 必須フィールドは NOT NULL
email TEXT NOT NULL
name TEXT NOT NULL

-- ⚠️ NULL 許可は明示的に
bio TEXT  -- NULL OK
```

### 3. **インデックスを適切に使う**

```sql
-- ✅ よく検索されるカラムにインデックス
CREATE INDEX users_email_idx ON users(email);

-- ✅ 外部キーにインデックス
CREATE INDEX posts_user_id_idx ON posts(user_id);

-- ❌ 過剰なインデックスは避ける (書き込み性能が低下)
```

### 4. **命名規則を統一**

```sql
-- ✅ スネークケースで統一
created_at, updated_at, user_id

-- ❌ 混在させない
createdAt, UpdatedAt, userId
```

## 📚 次のステップ

PostgreSQLの基礎を理解できました! 次はテーブル間のリレーションを学びましょう。

**次へ:** [Step 04: テーブル設計とリレーション](./step04-tables-relations.md)

## 🔗 参考リンク

- [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [Supabase Database Guide](https://supabase.com/docs/guides/database/overview)
- [PostgreSQL Data Types](https://www.postgresql.org/docs/current/datatype.html)

---

**完了チェックリスト:**
- [ ] PostgreSQLの基本概念を理解した
- [ ] Studio UIでテーブルを作成できた
- [ ] SQLでCRUD操作ができた
- [ ] 主要なデータ型を理解した
- [ ] 制約(Constraints)の役割を理解した
- [ ] インデックスの重要性を理解した
