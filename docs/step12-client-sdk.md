# Step 12: Supabase Client SDK

## ✅ 概要

Supabase JavaScript Client SDKは、TypeScriptで書かれた公式クライアントライブラリです。
型安全な開発が可能で、すべてのSupabase機能に統一的にアクセスできます。

**学習内容:**
- クライアントの初期化
- 型定義の生成と活用
- エラーハンドリング
- リアルタイムサブスクリプション

## 🛠️ ハンズオン

### Part 1: 型定義の生成

```bash
# データベーススキーマから TypeScript 型を生成
supabase gen types typescript --local > src/types/database.types.ts
```

```typescript
// src/types/database.types.ts (自動生成)
export type Database = {
  public: {
    Tables: {
      posts: {
        Row: {
          id: number
          title: string
          content: string | null
          user_id: string
          created_at: string
        }
        Insert: {
          id?: number
          title: string
          content?: string | null
          user_id: string
          created_at?: string
        }
        Update: {
          id?: number
          title?: string
          content?: string | null
          user_id?: string
          created_at?: string
        }
      }
    }
  }
}
```

### Part 2: 型安全なクライアント

```typescript
// src/lib/supabase.ts
import { createClient } from '@supabase/supabase-js'
import { Database } from '../types/database.types'

export const supabase = createClient<Database>(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)

// 使用例
const { data, error } = await supabase
  .from('posts')  // 'posts' は型チェックされる
  .select('*')

// data の型は自動的に推論される
data?.forEach((post) => {
  console.log(post.title)  // 型安全
})
```

### Part 3: カスタムフックの作成

```typescript
// src/hooks/usePosts.ts
import { useState, useEffect } from 'react'
import { supabase } from '../lib/supabase'
import { Database } from '../types/database.types'

type Post = Database['public']['Tables']['posts']['Row']

export function usePosts() {
  const [posts, setPosts] = useState<Post[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    fetchPosts()
  }, [])

  async function fetchPosts() {
    try {
      setLoading(true)
      const { data, error } = await supabase
        .from('posts')
        .select('*')
        .order('created_at', { ascending: false })

      if (error) throw error

      setPosts(data || [])
    } catch (err: any) {
      setError(err.message)
    } finally {
      setLoading(false)
    }
  }

  async function createPost(post: Database['public']['Tables']['posts']['Insert']) {
    const { data, error } = await supabase
      .from('posts')
      .insert(post)
      .select()
      .single()

    if (error) throw error

    setPosts([data, ...posts])
    return data
  }

  async function updatePost(id: number, updates: Database['public']['Tables']['posts']['Update']) {
    const { data, error } = await supabase
      .from('posts')
      .update(updates)
      .eq('id', id)
      .select()
      .single()

    if (error) throw error

    setPosts(posts.map(p => p.id === id ? data : p))
    return data
  }

  async function deletePost(id: number) {
    const { error } = await supabase
      .from('posts')
      .delete()
      .eq('id', id)

    if (error) throw error

    setPosts(posts.filter(p => p.id !== id))
  }

  return {
    posts,
    loading,
    error,
    createPost,
    updatePost,
    deletePost,
    refetch: fetchPosts
  }
}
```

### Part 4: エラーハンドリング

```typescript
try {
  const { data, error } = await supabase
    .from('posts')
    .select('*')

  if (error) {
    // Supabase エラーのハンドリング
    if (error.code === 'PGRST116') {
      console.error('テーブルが見つかりません')
    } else if (error.code === '42501') {
      console.error('権限がありません (RLS)')
    } else {
      console.error('エラー:', error.message)
    }
  }
} catch (err) {
  // 予期しないエラー
  console.error('Unexpected error:', err)
}
```

## 📚 次のステップ

**次へ:** [Step 13: Storage基礎](./step13-storage-basics.md)

---

**完了チェックリスト:**
- [ ] 型定義を生成できた
- [ ] 型安全なクライアントを使えた
- [ ] カスタムフックを作成できた
- [ ] エラーハンドリングを理解した
