# Step 11: Auto-generated REST API

## ✅ 概要

SupabaseはPostgREST経由で、データベーススキーマから自動的にREST APIを生成します。
コードを書かずに、フル機能のAPIが使えます。

**学習内容:**
- PostgRESTの仕組み
- CRUD操作のAPI呼び出し
- クエリフィルタリング
- ページネーションとソート

## 🔧 技術的な原理

PostgRESTは、PostgreSQLスキーマを直接REST APIに変換します。

```
テーブル作成
CREATE TABLE products (id, name, price)
    ↓
自動的にエンドポイント生成
GET    /products       (全件取得)
GET    /products?id=eq.1 (フィルタ)
POST   /products       (作成)
PATCH  /products?id=eq.1 (更新)
DELETE /products?id=eq.1 (削除)
```

## 🛠️ ハンズオン

### Part 1: 基本的なCRUD操作

```typescript
import { supabase } from './supabase'

// Create (作成)
const { data, error } = await supabase
  .from('products')
  .insert({
    name: 'Laptop',
    price: 999.99,
    stock: 10
  })
  .select()

// Read (取得)
const { data, error } = await supabase
  .from('products')
  .select('*')

// Update (更新)
const { data, error } = await supabase
  .from('products')
  .update({ price: 899.99 })
  .eq('id', 1)
  .select()

// Delete (削除)
const { data, error } = await supabase
  .from('products')
  .delete()
  .eq('id', 1)
```

### Part 2: フィルタリング

```typescript
// 等価 (eq)
.eq('status', 'active')

// 不等価 (neq)
.neq('status', 'deleted')

// 大なり (gt), 大なりイコール (gte)
.gt('price', 100)
.gte('price', 100)

// 小なり (lt), 小なりイコール (lte)
.lt('price', 1000)
.lte('price', 1000)

// LIKE (パターンマッチ)
.like('name', '%laptop%')
.ilike('name', '%LAPTOP%')  // 大文字小文字を区別しない

// IN (複数値)
.in('id', [1, 2, 3])

// IS (NULL チェック)
.is('deleted_at', null)

// 範囲
.gte('price', 100).lte('price', 500)

// OR条件
.or('status.eq.active,status.eq.pending')

// 複雑な条件
const { data } = await supabase
  .from('products')
  .select('*')
  .gte('price', 100)
  .lte('price', 500)
  .eq('in_stock', true)
  .ilike('name', '%laptop%')
```

### Part 3: ソートとページネーション

```typescript
// ソート
const { data } = await supabase
  .from('products')
  .select('*')
  .order('created_at', { ascending: false })

// 複数カラムでソート
.order('category', { ascending: true })
.order('price', { ascending: false })

// ページネーション (LIMIT & OFFSET)
const { data } = await supabase
  .from('products')
  .select('*')
  .range(0, 9)  // 0-9件目 (10件)

// 2ページ目
.range(10, 19)

// 件数取得
const { count } = await supabase
  .from('products')
  .select('*', { count: 'exact', head: true })
```

### Part 4: JOIN (リレーション取得)

```typescript
// 外部キーで関連データ取得
const { data } = await supabase
  .from('posts')
  .select(`
    id,
    title,
    profiles (
      username,
      avatar_url
    )
  `)

// 複数リレーション
const { data } = await supabase
  .from('posts')
  .select(`
    *,
    profiles (*),
    comments (*)
  `)

// 多対多
const { data } = await supabase
  .from('posts')
  .select(`
    *,
    post_tags (
      tags (*)
    )
  `)
```

### Part 5: 集計とカウント

```typescript
// カウント
const { count } = await supabase
  .from('posts')
  .select('*', { count: 'exact', head: true })

// PostgreSQL 関数呼び出し
const { data } = await supabase
  .rpc('get_post_count', { user_id: 'uuid-here' })
```

## 📚 次のステップ

**次へ:** [Step 12: Supabase Client SDK](./step12-client-sdk.md)

---

**完了チェックリスト:**
- [ ] PostgRESTの仕組みを理解した
- [ ] フィルタリングができる
- [ ] ページネーションを実装できた
- [ ] JOINでリレーションデータを取得できた
