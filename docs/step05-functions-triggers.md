# Step 05: SQL関数とトリガー

## ✅ 概要

PostgreSQL の関数とトリガーを使うと、データベース内でビジネスロジックを実装できます。
自動処理、複雑な計算、データ検証などを効率的に行えます。

**学習内容:**
- PostgreSQL関数(PL/pgSQL)
- トリガーによる自動処理
- ストアドプロシージャ
- updated_atの自動更新

## 🔧 技術的な原理

### 関数の仕組み

```
クライアント → SQL関数呼び出し
                ↓
         PostgreSQLエンジン
                ↓
         関数実行(PL/pgSQL)
                ↓
            結果を返す
```

### トリガーの仕組み

```
INSERT/UPDATE/DELETE実行
    ↓
BEFORE Trigger (実行前)
    ↓
実際のデータ変更
    ↓
AFTER Trigger (実行後)
    ↓
完了
```

## 🛠️ ハンズオン

### Part 1: 基本的な関数

```sql
-- シンプルな関数
CREATE OR REPLACE FUNCTION add_numbers(a INTEGER, b INTEGER)
RETURNS INTEGER AS $$
BEGIN
  RETURN a + b;
END;
$$ LANGUAGE plpgsql;

-- 使用
SELECT add_numbers(5, 10);  -- 15

-- デフォルト値付き
CREATE OR REPLACE FUNCTION greet(name TEXT DEFAULT 'World')
RETURNS TEXT AS $$
BEGIN
  RETURN 'Hello, ' || name || '!';
END;
$$ LANGUAGE plpgsql;

SELECT greet();           -- Hello, World!
SELECT greet('Supabase'); -- Hello, Supabase!
```

### Part 2: データベースを操作する関数

```sql
-- ユーザーの投稿数を取得
CREATE OR REPLACE FUNCTION get_user_post_count(user_uuid UUID)
RETURNS INTEGER AS $$
DECLARE
  post_count INTEGER;
BEGIN
  SELECT COUNT(*) INTO post_count
  FROM posts
  WHERE user_id = user_uuid;

  RETURN post_count;
END;
$$ LANGUAGE plpgsql;

-- 使用
SELECT get_user_post_count('user-uuid-here');

-- 複雑な検索関数
CREATE OR REPLACE FUNCTION search_posts(
  search_term TEXT,
  published_only BOOLEAN DEFAULT true
)
RETURNS TABLE(
  id BIGINT,
  title TEXT,
  excerpt TEXT,
  created_at TIMESTAMPTZ
) AS $$
BEGIN
  RETURN QUERY
  SELECT p.id, p.title, p.excerpt, p.created_at
  FROM posts p
  WHERE p.title ILIKE '%' || search_term || '%'
    AND (NOT published_only OR p.published = true)
  ORDER BY p.created_at DESC;
END;
$$ LANGUAGE plpgsql;

-- 使用
SELECT * FROM search_posts('supabase');
```

### Part 3: updated_at自動更新トリガー

最も実用的なトリガーの例:

```sql
-- 1. トリガー関数を作成
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 2. トリガーを設定
CREATE TRIGGER update_posts_updated_at
  BEFORE UPDATE ON posts
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

-- これで UPDATE 時に updated_at が自動更新される!
UPDATE posts SET title = 'New Title' WHERE id = 1;
-- updated_at が自動的に更新される
```

### Part 4: バリデーショントリガー

```sql
-- メールアドレスの検証
CREATE OR REPLACE FUNCTION validate_email()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.email !~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$' THEN
    RAISE EXCEPTION 'Invalid email address: %', NEW.email;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER check_email_before_insert
  BEFORE INSERT OR UPDATE ON users
  FOR EACH ROW
  EXECUTE FUNCTION validate_email();

-- 価格の検証
CREATE OR REPLACE FUNCTION validate_price()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.price <= 0 THEN
    RAISE EXCEPTION 'Price must be positive';
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### Part 5: 監査ログトリガー

```sql
-- 監査ログテーブル
CREATE TABLE audit_log (
  id BIGSERIAL PRIMARY KEY,
  table_name TEXT NOT NULL,
  action TEXT NOT NULL,
  old_data JSONB,
  new_data JSONB,
  user_id UUID,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 監査トリガー関数
CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    INSERT INTO audit_log (table_name, action, new_data, user_id)
    VALUES (TG_TABLE_NAME, 'INSERT', row_to_json(NEW), auth.uid());
    RETURN NEW;

  ELSIF TG_OP = 'UPDATE' THEN
    INSERT INTO audit_log (table_name, action, old_data, new_data, user_id)
    VALUES (TG_TABLE_NAME, 'UPDATE', row_to_json(OLD), row_to_json(NEW), auth.uid());
    RETURN NEW;

  ELSIF TG_OP = 'DELETE' THEN
    INSERT INTO audit_log (table_name, action, old_data, user_id)
    VALUES (TG_TABLE_NAME, 'DELETE', row_to_json(OLD), auth.uid());
    RETURN OLD;
  END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- トリガー設定
CREATE TRIGGER products_audit
  AFTER INSERT OR UPDATE OR DELETE ON products
  FOR EACH ROW
  EXECUTE FUNCTION audit_trigger();
```

### Part 6: 集計の自動更新

```sql
-- ユーザーテーブルに投稿数カラム追加
ALTER TABLE profiles ADD COLUMN post_count INTEGER DEFAULT 0;

-- 投稿数を自動更新する関数
CREATE OR REPLACE FUNCTION update_user_post_count()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE profiles
    SET post_count = post_count + 1
    WHERE id = NEW.user_id;
    RETURN NEW;

  ELSIF TG_OP = 'DELETE' THEN
    UPDATE profiles
    SET post_count = post_count - 1
    WHERE id = OLD.user_id;
    RETURN OLD;
  END IF;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER maintain_post_count
  AFTER INSERT OR DELETE ON posts
  FOR EACH ROW
  EXECUTE FUNCTION update_user_post_count();
```

## 🎯 実践演習

```sql
-- 在庫管理システム
CREATE TABLE inventory (
  product_id BIGINT PRIMARY KEY,
  quantity INTEGER DEFAULT 0,
  reserved INTEGER DEFAULT 0,
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 在庫を減らす関数(トランザクション安全)
CREATE OR REPLACE FUNCTION reserve_inventory(
  p_product_id BIGINT,
  p_quantity INTEGER
)
RETURNS BOOLEAN AS $$
DECLARE
  available INTEGER;
BEGIN
  -- 在庫をロック
  SELECT quantity - reserved INTO available
  FROM inventory
  WHERE product_id = p_product_id
  FOR UPDATE;

  -- 在庫が足りるかチェック
  IF available < p_quantity THEN
    RETURN FALSE;
  END IF;

  -- 予約数を増やす
  UPDATE inventory
  SET reserved = reserved + p_quantity
  WHERE product_id = p_product_id;

  RETURN TRUE;
END;
$$ LANGUAGE plpgsql;
```

## 🎓 ベストプラクティス

### 1. SECURITY DEFINER の使用

```sql
-- RLS をバイパスする必要がある場合
CREATE OR REPLACE FUNCTION admin_function()
RETURNS void
SECURITY DEFINER  -- 関数の所有者権限で実行
AS $$ ... $$ LANGUAGE plpgsql;
```

### 2. エラーハンドリング

```sql
CREATE OR REPLACE FUNCTION safe_divide(a NUMERIC, b NUMERIC)
RETURNS NUMERIC AS $$
BEGIN
  IF b = 0 THEN
    RAISE EXCEPTION 'Division by zero';
  END IF;
  RETURN a / b;
EXCEPTION
  WHEN OTHERS THEN
    RAISE NOTICE 'Error occurred: %', SQLERRM;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;
```

## 📚 次のステップ

**次へ:** [Step 06: PostgreSQL Extensions](./step06-postgres-extensions.md)

---

**完了チェックリスト:**
- [ ] 基本的な関数を作成できた
- [ ] トリガーで自動処理を実装できた
- [ ] updated_at自動更新を理解した
- [ ] 監査ログの仕組みを理解した
