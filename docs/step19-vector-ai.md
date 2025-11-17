# Step 19: Vector/pgvector - AI統合

## ✅ 概要

pgvectorは、PostgreSQLでベクトル検索を可能にするExtensionです。
AI/MLアプリケーション、セマンティック検索、RAGシステムの構築に最適です。

**学習内容:**
- pgvectorの仕組み
- Embeddingsの保存
- 類似検索の実装
- OpenAI統合

## 🔧 技術的な原理

```
テキスト
    ↓
Embedding Model (OpenAI, Cohere等)
    ↓
ベクトル (例: [0.1, 0.3, -0.2, ...])
    ↓
PostgreSQL + pgvector
    ↓
コサイン類似度で検索
    ↓
類似するテキストを取得
```

## 🛠️ ハンズオン

### Part 1: pgvector有効化

```sql
-- Extension を有効化
CREATE EXTENSION IF NOT EXISTS vector;

-- documents テーブル作成
CREATE TABLE documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  embedding VECTOR(1536),  -- OpenAI ada-002 の次元数
  created_at TIMESTAMPTZ DEFAULT now()
);

-- ベクトル検索用インデックス
CREATE INDEX ON documents
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);
```

### Part 2: Embeddingの生成と保存

```typescript
// supabase/functions/generate-embedding/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  const { content } = await req.json()

  // OpenAI でEmbedding生成
  const embeddingResponse = await fetch(
    'https://api.openai.com/v1/embeddings',
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'text-embedding-ada-002',
        input: content,
      }),
    }
  )

  const { data: embeddings } = await embeddingResponse.json()
  const embedding = embeddings[0].embedding

  // Supabase に保存
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )

  const { data, error } = await supabase
    .from('documents')
    .insert({
      content,
      embedding,
    })
    .select()

  return new Response(JSON.stringify({ data }), {
    headers: { 'Content-Type': 'application/json' },
  })
})
```

### Part 3: 類似検索

```sql
-- 類似検索関数
CREATE OR REPLACE FUNCTION match_documents(
  query_embedding VECTOR(1536),
  match_threshold FLOAT,
  match_count INT
)
RETURNS TABLE (
  id BIGINT,
  content TEXT,
  similarity FLOAT
)
LANGUAGE SQL STABLE
AS $$
  SELECT
    id,
    content,
    1 - (embedding <=> query_embedding) AS similarity
  FROM documents
  WHERE 1 - (embedding <=> query_embedding) > match_threshold
  ORDER BY embedding <=> query_embedding
  LIMIT match_count;
$$;
```

```typescript
// クライアントから類似検索
async function searchSimilar(query: string) {
  // 1. クエリのEmbeddingを生成
  const { data: queryEmbedding } = await supabase.functions.invoke(
    'generate-embedding',
    { body: { content: query } }
  )

  // 2. 類似検索実行
  const { data, error } = await supabase.rpc('match_documents', {
    query_embedding: queryEmbedding,
    match_threshold: 0.7,
    match_count: 10,
  })

  return data
}
```

### Part 4: RAG (Retrieval-Augmented Generation)

```typescript
// supabase/functions/rag-chat/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  const { question } = await req.json()

  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )

  // 1. 質問のEmbeddingを生成
  const embeddingRes = await fetch(
    'https://api.openai.com/v1/embeddings',
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'text-embedding-ada-002',
        input: question,
      }),
    }
  )
  const { data: embeddings } = await embeddingRes.json()
  const queryEmbedding = embeddings[0].embedding

  // 2. 関連ドキュメントを検索
  const { data: documents } = await supabase.rpc('match_documents', {
    query_embedding: queryEmbedding,
    match_threshold: 0.7,
    match_count: 5,
  })

  // 3. コンテキストを作成
  const context = documents.map((d: any) => d.content).join('\n\n')

  // 4. GPT-4 で回答生成
  const chatRes = await fetch(
    'https://api.openai.com/v1/chat/completions',
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'gpt-4',
        messages: [
          {
            role: 'system',
            content: `以下のコンテキストを参照して質問に答えてください:\n\n${context}`,
          },
          {
            role: 'user',
            content: question,
          },
        ],
      }),
    }
  )

  const { choices } = await chatRes.json()
  const answer = choices[0].message.content

  return new Response(
    JSON.stringify({ answer, sources: documents }),
    { headers: { 'Content-Type': 'application/json' } }
  )
})
```

## 📚 次のステップ

**次へ:** [Step 20: Local Development & Migrations](./step20-local-dev-migrations.md)

---

**完了チェックリスト:**
- [ ] pgvectorを有効化できた
- [ ] Embeddingを生成・保存できた
- [ ] 類似検索を実装できた
- [ ] RAGシステムを構築できた
