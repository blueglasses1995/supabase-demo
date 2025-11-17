# Step 17: Edge Functions基礎

## ✅ 概要

Supabase Edge Functionsは、Denoランタイムで動作するサーバーレス関数です。
グローバルエッジネットワークで実行され、低レイテンシでカスタムロジックを実装できます。

**学習内容:**
- Deno runtimeの特徴
- Edge Functionの作成
- API エンドポイントの実装
- 外部APIとの統合

## 🔧 技術的な原理

```
クライアント
    ↓
https://project.supabase.co/functions/v1/function-name
    ↓
グローバルエッジネットワーク (最寄りのロケーション)
    ↓
Deno Runtime (V8 Isolate)
    ↓
関数コード実行
    ↓
レスポンス返却
```

## 🛠️ ハンズオン

### Part 1: Edge Function作成

```bash
# 新しい関数を作成
supabase functions new hello-world
```

```typescript
// supabase/functions/hello-world/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'

serve(async (req) => {
  const { name } = await req.json()

  const data = {
    message: `Hello ${name}!`,
  }

  return new Response(
    JSON.stringify(data),
    { headers: { 'Content-Type': 'application/json' } },
  )
})
```

### Part 2: ローカルで実行

```bash
# Edge Functions をローカルで起動
supabase functions serve

# 別のターミナルでテスト
curl -i --location --request POST 'http://localhost:54321/functions/v1/hello-world' \
  --header 'Content-Type: application/json' \
  --data '{"name":"World"}'
```

### Part 3: クライアントから呼び出し

```typescript
import { supabase } from './supabase'

const { data, error } = await supabase.functions.invoke('hello-world', {
  body: { name: 'Supabase' },
})

console.log(data)
// { message: "Hello Supabase!" }
```

### Part 4: Supabase Client の使用

```typescript
// supabase/functions/create-post/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  try {
    // Supabase クライアント作成
    const supabaseClient = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_ANON_KEY') ?? '',
      {
        global: {
          headers: { Authorization: req.headers.get('Authorization')! },
        },
      }
    )

    // リクエストボディ取得
    const { title, content } = await req.json()

    // データベースに挿入
    const { data, error } = await supabaseClient
      .from('posts')
      .insert({ title, content })
      .select()

    if (error) throw error

    return new Response(
      JSON.stringify({ data }),
      { headers: { 'Content-Type': 'application/json' }, status: 200 },
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { headers: { 'Content-Type': 'application/json' }, status: 400 },
    )
  }
})
```

### Part 5: 外部API統合

```typescript
// supabase/functions/openai-chat/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'

serve(async (req) => {
  const { message } = await req.json()

  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'gpt-4',
      messages: [{ role: 'user', content: message }],
    }),
  })

  const data = await response.json()

  return new Response(
    JSON.stringify(data),
    { headers: { 'Content-Type': 'application/json' } },
  )
})
```

### Part 6: デプロイ

```bash
# 関数をデプロイ
supabase functions deploy hello-world

# シークレットを設定
supabase secrets set OPENAI_API_KEY=sk-...

# デプロイされた関数を呼び出し
curl -i --location --request POST \
  'https://your-project.supabase.co/functions/v1/hello-world' \
  --header 'Authorization: Bearer ANON_KEY' \
  --header 'Content-Type: application/json' \
  --data '{"name":"Production"}'
```

## 📚 次のステップ

**次へ:** [Step 18: Background Tasks & Webhooks](./step18-background-tasks.md)

---

**完了チェックリスト:**
- [ ] Edge Functionを作成できた
- [ ] ローカルで実行できた
- [ ] 外部APIと統合できた
- [ ] デプロイできた
