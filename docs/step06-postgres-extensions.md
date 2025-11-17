# Step 06: PostgreSQL Extensions

## ✅ 概要

PostgreSQL Extensions は、データベースに追加機能を提供するプラグインです。
Supabaseでは多くの便利なExtensionsがプリインストールされています。

**学習内容:**
- 主要なExtensionsの紹介と使い方
- uuid-ossp (UUID生成)
- pgcrypto (暗号化)
- pg_trgm (あいまい検索)
- postgis (地理空間データ)

## 🔧 技術的な原理

Extensions は PostgreSQL のコア機能を拡張するモジュールです。

```
PostgreSQL Core
    +
Extensions (追加モジュール)
    =
強化されたデータベース機能
```

## 🛠️ ハンズオン

### Part 1: uuid-ossp (UUID生成)

```sql
-- Extension を有効化
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- UUID v4 を生成
SELECT uuid_generate_v4();
-- 例: 550e8400-e29b-41d4-a716-446655440000

-- テーブルで使用
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

INSERT INTO users (email) VALUES ('user@example.com');
-- id が自動生成される!
```

### Part 2: pgcrypto (暗号化)

```sql
-- Extension を有効化
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- ランダムUUID生成 (より高速)
SELECT gen_random_uuid();

-- パスワードハッシュ化
SELECT crypt('my_password', gen_salt('bf'));

-- パスワード検証
SELECT crypt('my_password', stored_hash) = stored_hash;

-- データの暗号化
CREATE TABLE secrets (
  id SERIAL PRIMARY KEY,
  data BYTEA
);

-- 暗号化して保存
INSERT INTO secrets (data)
VALUES (
  pgp_sym_encrypt('secret data', 'encryption_key')
);

-- 復号化
SELECT pgp_sym_decrypt(data, 'encryption_key')
FROM secrets;
```

### Part 3: pg_trgm (あいまい検索)

```sql
-- Extension を有効化
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- 類似度検索
SELECT similarity('word', 'ward');  -- 0.5

-- あいまい検索
SELECT *
FROM products
WHERE name % 'laptp';  -- 'laptop' がヒット

-- GINインデックスで高速化
CREATE INDEX products_name_trgm_idx
ON products
USING gin (name gin_trgm_ops);

-- 複数カラムでの検索
SELECT
  title,
  similarity(title, 'postgre') as title_sim,
  similarity(content, 'postgre') as content_sim
FROM posts
WHERE title % 'postgre' OR content % 'postgre'
ORDER BY
  GREATEST(
    similarity(title, 'postgre'),
    similarity(content, 'postgre')
  ) DESC;
```

### Part 4: Full-Text Search (標準機能)

```sql
-- 全文検索用カラム追加
ALTER TABLE posts
ADD COLUMN search_vector tsvector;

-- 検索ベクトルを更新
UPDATE posts
SET search_vector =
  to_tsvector('english', title || ' ' || content);

-- GINインデックス作成
CREATE INDEX posts_search_idx
ON posts
USING gin(search_vector);

-- 検索
SELECT title, ts_rank(search_vector, query) as rank
FROM posts, to_tsquery('english', 'postgresql & supabase') query
WHERE search_vector @@ query
ORDER BY rank DESC;

-- 自動更新トリガー
CREATE OR REPLACE FUNCTION posts_search_trigger()
RETURNS trigger AS $$
BEGIN
  NEW.search_vector :=
    to_tsvector('english', NEW.title || ' ' || COALESCE(NEW.content, ''));
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER posts_search_update
  BEFORE INSERT OR UPDATE ON posts
  FOR EACH ROW
  EXECUTE FUNCTION posts_search_trigger();
```

### Part 5: PostGIS (地理空間データ)

```sql
-- Extension を有効化
CREATE EXTENSION IF NOT EXISTS postgis;

-- 場所テーブル
CREATE TABLE locations (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  location GEOGRAPHY(POINT, 4326),
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 空間インデックス
CREATE INDEX locations_gix
ON locations
USING gist (location);

-- データ挿入 (経度, 緯度)
INSERT INTO locations (name, location) VALUES
  ('東京タワー', ST_SetSRID(ST_MakePoint(139.7454, 35.6586), 4326)),
  ('スカイツリー', ST_SetSRID(ST_MakePoint(139.8107, 35.7101), 4326));

-- 2点間の距離 (メートル)
SELECT
  l1.name,
  l2.name,
  ST_Distance(l1.location, l2.location) as distance_meters
FROM locations l1, locations l2
WHERE l1.id = 1 AND l2.id = 2;

-- 半径内の場所を検索
SELECT name, location
FROM locations
WHERE ST_DWithin(
  location,
  ST_SetSRID(ST_MakePoint(139.7454, 35.6586), 4326),
  1000  -- 1km
);
```

### Part 6: pg_stat_statements (クエリ統計)

```sql
-- Extension を有効化
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- 遅いクエリを特定
SELECT
  query,
  calls,
  total_exec_time,
  mean_exec_time,
  max_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

## 💡 実用的なExtensionsの組み合わせ

```sql
-- 多言語対応ブログシステム
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TABLE multilingual_posts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title TEXT NOT NULL,
  content TEXT,
  language TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 複合インデックス
CREATE INDEX ml_posts_search_idx
ON multilingual_posts
USING gin (title gin_trgm_ops, content gin_trgm_ops);

-- 多言語あいまい検索
SELECT *
FROM multilingual_posts
WHERE language = 'ja'
  AND (title % '検索語' OR content % '検索語')
ORDER BY
  GREATEST(
    similarity(title, '検索語'),
    similarity(content, '検索語')
  ) DESC;
```

## 🎓 Supabase で使える主要Extensions

| Extension | 用途 |
|-----------|------|
| uuid-ossp | UUID生成 |
| pgcrypto | 暗号化、ハッシュ化 |
| pg_trgm | あいまい検索 |
| postgis | 地理空間データ |
| pg_stat_statements | クエリ性能分析 |
| pgvector | AI/MLベクトル検索 (Step 19) |
| http | HTTP リクエスト |
| pg_cron | 定期実行ジョブ |

## 📚 次のステップ

**次へ:** [Step 07: Authentication基礎](./step07-auth-basics.md)

---

**完了チェックリスト:**
- [ ] uuid-ossp で UUID を生成できた
- [ ] pg_trgm であいまい検索を実装できた
- [ ] Full-Text Search を理解した
- [ ] PostGIS で地理空間データを扱えた
