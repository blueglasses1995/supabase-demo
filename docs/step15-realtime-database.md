# Step 15: Realtime - Database Changes

## ✅ 概要

Supabase Realtimeは、データベースの変更をリアルタイムで監視できる強力な機能です。
PostgreSQLのReplication Slotsを使い、INSERT/UPDATE/DELETEイベントを即座に検知します。

**学習内容:**
- Realtimeの仕組み
- データベース変更の監視
- フィルタリング
- 実用的な活用例

## 🔧 技術的な原理

```
PostgreSQL
    ↓
Write-Ahead Log (WAL)
    ↓
Logical Replication Slot
    ↓
Realtime Server (Phoenix/Elixir)
    ↓
WebSocket
    ↓
クライアント
```

## 🛠️ ハンズオン

### Part 1: Realtimeの有効化

```sql
-- テーブルでRealtimeを有効化
ALTER PUBLICATION supabase_realtime ADD TABLE posts;

-- または Studio UI で
-- Table Editor → posts → Enable Realtime
```

### Part 2: 基本的なサブスクリプション

```typescript
import { useEffect, useState } from 'react'
import { supabase } from '../lib/supabase'

function RealtimePosts() {
  const [posts, setPosts] = useState<any[]>([])

  useEffect(() => {
    // 初期データ取得
    fetchPosts()

    // Realtimeサブスクリプション
    const channel = supabase
      .channel('posts-channel')
      .on(
        'postgres_changes',
        {
          event: '*',  // INSERT, UPDATE, DELETE すべて
          schema: 'public',
          table: 'posts',
        },
        (payload) => {
          console.log('変更検知:', payload)

          if (payload.eventType === 'INSERT') {
            setPosts((prev) => [payload.new, ...prev])
          } else if (payload.eventType === 'UPDATE') {
            setPosts((prev) =>
              prev.map((post) =>
                post.id === payload.new.id ? payload.new : post
              )
            )
          } else if (payload.eventType === 'DELETE') {
            setPosts((prev) =>
              prev.filter((post) => post.id !== payload.old.id)
            )
          }
        }
      )
      .subscribe()

    // クリーンアップ
    return () => {
      supabase.removeChannel(channel)
    }
  }, [])

  async function fetchPosts() {
    const { data } = await supabase
      .from('posts')
      .select('*')
      .order('created_at', { ascending: false })
    setPosts(data || [])
  }

  return (
    <div>
      {posts.map((post) => (
        <div key={post.id}>{post.title}</div>
      ))}
    </div>
  )
}
```

### Part 3: イベントフィルタリング

```typescript
// INSERT のみ監視
supabase
  .channel('insert-only')
  .on(
    'postgres_changes',
    { event: 'INSERT', schema: 'public', table: 'posts' },
    handleInsert
  )
  .subscribe()

// 特定のフィルター
supabase
  .channel('user-posts')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'posts',
      filter: 'user_id=eq.' + userId,
    },
    handleChange
  )
  .subscribe()
```

### Part 4: 実用例 - リアルタイムチャット

```typescript
function Chat() {
  const [messages, setMessages] = useState<any[]>([])
  const [newMessage, setNewMessage] = useState('')

  useEffect(() => {
    fetchMessages()

    const channel = supabase
      .channel('chat-room')
      .on(
        'postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'messages' },
        (payload) => {
          setMessages((prev) => [...prev, payload.new])
        }
      )
      .subscribe()

    return () => {
      supabase.removeChannel(channel)
    }
  }, [])

  async function fetchMessages() {
    const { data } = await supabase
      .from('messages')
      .select('*')
      .order('created_at', { ascending: true })
    setMessages(data || [])
  }

  async function sendMessage() {
    await supabase
      .from('messages')
      .insert({ content: newMessage, user_id: 'current-user-id' })
    setNewMessage('')
  }

  return (
    <div>
      <div>
        {messages.map((msg) => (
          <div key={msg.id}>{msg.content}</div>
        ))}
      </div>
      <input
        value={newMessage}
        onChange={(e) => setNewMessage(e.target.value)}
      />
      <button onClick={sendMessage}>送信</button>
    </div>
  )
}
```

## 📚 次のステップ

**次へ:** [Step 16: Realtime - Broadcast & Presence](./step16-realtime-broadcast.md)

---

**完了チェックリスト:**
- [ ] Realtimeの仕組みを理解した
- [ ] データベース変更を監視できた
- [ ] リアルタイムチャットを実装できた
