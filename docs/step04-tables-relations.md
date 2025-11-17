# Step 04: テーブル設計とリレーション

## ✅ 概要

リレーショナルデータベースの真価は、テーブル間の関係性を定義できることにあります。
このステップでは、効果的なテーブル設計とリレーションの実装を学びます。

**学習内容:**
- 1対多、多対多のリレーション
- 外部キー制約
- JOIN によるデータ結合
- 正規化とデータモデリング

## 🔧 技術的な原理

### リレーションの種類

```
1. One-to-One (1対1)
   User ←→ Profile
   1人のユーザーに1つのプロフィール

2. One-to-Many (1対多)
   User → Posts
   1人のユーザーが複数の投稿

3. Many-to-Many (多対多)
   Posts ←→ Tags
   1つの投稿に複数のタグ、1つのタグが複数の投稿
```

### 外部キーの仕組み

```sql
-- 外部キーは参照整合性を保証
CREATE TABLE posts (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id)
);

-- 内部的な動作:
-- 1. posts.user_id に値を挿入
-- 2. auth.users.id に存在するかチェック
-- 3. 存在しなければエラー
-- 4. 存在すればINSERT成功
```

## 🛠️ ハンズオン

### Part 1: One-to-Many リレーション

```sql
-- Authors テーブル
CREATE TABLE authors (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  bio TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Books テーブル (1人の著者が複数の本を執筆)
CREATE TABLE books (
  id BIGSERIAL PRIMARY KEY,
  author_id BIGINT REFERENCES authors(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  isbn TEXT UNIQUE,
  published_date DATE,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- インデックス作成
CREATE INDEX books_author_id_idx ON books(author_id);

-- データ挿入
INSERT INTO authors (name, email) VALUES
  ('著者A', 'author_a@example.com'),
  ('著者B', 'author_b@example.com');

INSERT INTO books (author_id, title, isbn) VALUES
  (1, '書籍1', 'ISBN-001'),
  (1, '書籍2', 'ISBN-002'),
  (2, '書籍3', 'ISBN-003');

-- JOIN で著者と本を結合
SELECT
  a.name as author_name,
  b.title as book_title,
  b.isbn
FROM authors a
INNER JOIN books b ON a.id = b.author_id
ORDER BY a.name, b.title;
```

### Part 2: Many-to-Many リレーション

多対多は中間テーブル(Junction Table)で実装:

```sql
-- Students テーブル
CREATE TABLE students (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Courses テーブル
CREATE TABLE courses (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  code TEXT UNIQUE NOT NULL,
  credits INTEGER,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Enrollments テーブル (中間テーブル)
CREATE TABLE enrollments (
  student_id BIGINT REFERENCES students(id) ON DELETE CASCADE,
  course_id BIGINT REFERENCES courses(id) ON DELETE CASCADE,
  enrolled_at TIMESTAMPTZ DEFAULT now(),
  grade TEXT,
  PRIMARY KEY (student_id, course_id)
);

-- インデックス
CREATE INDEX enrollments_student_id_idx ON enrollments(student_id);
CREATE INDEX enrollments_course_id_idx ON enrollments(course_id);

-- データ挿入
INSERT INTO students (name, email) VALUES
  ('田中太郎', 'tanaka@example.com'),
  ('佐藤花子', 'sato@example.com');

INSERT INTO courses (name, code, credits) VALUES
  ('データベース入門', 'CS101', 3),
  ('Web開発', 'CS102', 4),
  ('機械学習', 'CS201', 3);

-- 受講登録
INSERT INTO enrollments (student_id, course_id) VALUES
  (1, 1), (1, 2),  -- 田中: データベース、Web開発
  (2, 1), (2, 3);  -- 佐藤: データベース、機械学習

-- 学生が受講しているコースを取得
SELECT
  s.name as student_name,
  c.name as course_name,
  c.credits,
  e.enrolled_at
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON e.course_id = c.id
WHERE s.id = 1;

-- コースを受講している学生を取得
SELECT
  c.name as course_name,
  COUNT(e.student_id) as student_count,
  array_agg(s.name) as students
FROM courses c
LEFT JOIN enrollments e ON c.id = e.course_id
LEFT JOIN students s ON e.student_id = s.id
GROUP BY c.id, c.name;
```

### Part 3: Self-Referencing (自己参照)

コメントの返信など、同じテーブル内での関係:

```sql
CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  parent_id BIGINT REFERENCES comments(id) ON DELETE CASCADE,
  post_id BIGINT NOT NULL,
  user_id UUID REFERENCES auth.users(id),
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- ルートコメント
INSERT INTO comments (post_id, user_id, content) VALUES
  (1, auth.uid(), 'これは素晴らしい記事です!');

-- 返信コメント
INSERT INTO comments (parent_id, post_id, user_id, content) VALUES
  (1, 1, auth.uid(), 'ありがとうございます!');

-- コメントツリーを取得 (再帰CTE)
WITH RECURSIVE comment_tree AS (
  -- ルートコメント
  SELECT id, parent_id, content, 0 as depth
  FROM comments
  WHERE parent_id IS NULL AND post_id = 1

  UNION ALL

  -- 子コメント
  SELECT c.id, c.parent_id, c.content, ct.depth + 1
  FROM comments c
  INNER JOIN comment_tree ct ON c.parent_id = ct.id
)
SELECT * FROM comment_tree ORDER BY depth, id;
```

### Part 4: JOIN の種類

```sql
-- サンプルデータ準備
CREATE TABLE departments (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL
);

CREATE TABLE employees (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  department_id BIGINT REFERENCES departments(id)
);

INSERT INTO departments (name) VALUES
  ('営業'), ('開発'), ('人事');

INSERT INTO employees (name, department_id) VALUES
  ('山田', 1), ('鈴木', 2), ('高橋', NULL);

-- INNER JOIN: 両方に存在するレコードのみ
SELECT e.name, d.name as department
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;
-- 結果: 山田, 鈴木 (高橋は除外)

-- LEFT JOIN: 左テーブルのすべてのレコード
SELECT e.name, d.name as department
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;
-- 結果: 山田, 鈴木, 高橋(部署なし)

-- RIGHT JOIN: 右テーブルのすべてのレコード
SELECT e.name, d.name as department
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;
-- 結果: 山田, 鈴木, 人事(従業員なし)

-- FULL OUTER JOIN: 両方のすべてのレコード
SELECT e.name, d.name as department
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;
```

## 🎯 実践演習: eコマースシステム

```sql
-- 1. カテゴリーテーブル
CREATE TABLE categories (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  description TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 2. 商品テーブル
CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  category_id BIGINT REFERENCES categories(id),
  name TEXT NOT NULL,
  description TEXT,
  price NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
  image_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 3. 注文テーブル
CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  status TEXT NOT NULL DEFAULT 'pending',
  total_amount NUMERIC(10, 2) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  CHECK (status IN ('pending', 'paid', 'shipped', 'delivered', 'cancelled'))
);

-- 4. 注文明細テーブル
CREATE TABLE order_items (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT REFERENCES orders(id) ON DELETE CASCADE,
  product_id BIGINT REFERENCES products(id),
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  price NUMERIC(10, 2) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 5. レビューテーブル
CREATE TABLE reviews (
  id BIGSERIAL PRIMARY KEY,
  product_id BIGINT REFERENCES products(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id),
  rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
  comment TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(product_id, user_id)  -- 1商品1ユーザー1レビュー
);

-- インデックス作成
CREATE INDEX products_category_id_idx ON products(category_id);
CREATE INDEX orders_user_id_idx ON orders(user_id);
CREATE INDEX order_items_order_id_idx ON order_items(order_id);
CREATE INDEX order_items_product_id_idx ON order_items(product_id);
CREATE INDEX reviews_product_id_idx ON reviews(product_id);

-- サンプルデータ
INSERT INTO categories (name, slug) VALUES
  ('Electronics', 'electronics'),
  ('Books', 'books');

INSERT INTO products (category_id, name, price, stock) VALUES
  (1, 'Laptop', 999.99, 10),
  (1, 'Mouse', 29.99, 50),
  (2, 'PostgreSQL Book', 49.99, 20);

-- 商品一覧をカテゴリー付きで取得
SELECT
  p.id,
  p.name,
  p.price,
  p.stock,
  c.name as category,
  COALESCE(AVG(r.rating), 0) as avg_rating,
  COUNT(r.id) as review_count
FROM products p
LEFT JOIN categories c ON p.category_id = c.id
LEFT JOIN reviews r ON p.id = r.product_id
GROUP BY p.id, c.name
ORDER BY p.created_at DESC;

-- ユーザーの注文履歴を取得
SELECT
  o.id as order_id,
  o.status,
  o.created_at,
  array_agg(
    json_build_object(
      'product_name', p.name,
      'quantity', oi.quantity,
      'price', oi.price
    )
  ) as items,
  o.total_amount
FROM orders o
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id
WHERE o.user_id = auth.uid()
GROUP BY o.id
ORDER BY o.created_at DESC;
```

## 🎓 ベストプラクティス

### 1. CASCADE の適切な使用

```sql
-- ✅ 親が削除されたら子も削除すべき場合
ON DELETE CASCADE

-- ✅ 親が削除されたら NULL にする場合
ON DELETE SET NULL

-- ✅ 親を削除できないようにする場合
ON DELETE RESTRICT
```

### 2. インデックスは外部キーに

```sql
-- ✅ 外部キーカラムにはインデックス
CREATE INDEX posts_user_id_idx ON posts(user_id);
```

### 3. 正規化のバランス

```sql
-- ✅ 第3正規形まで正規化
-- ❌ 過度な正規化(パフォーマンス低下)
-- ⚠️ 必要に応じて非正規化(集計テーブル等)
```

## 📚 次のステップ

**次へ:** [Step 05: SQL関数とトリガー](./step05-functions-triggers.md)

---

**完了チェックリスト:**
- [ ] One-to-Many リレーションを実装できた
- [ ] Many-to-Many リレーションを理解した
- [ ] JOIN の種類を使い分けられる
- [ ] 外部キー制約の動作を理解した
