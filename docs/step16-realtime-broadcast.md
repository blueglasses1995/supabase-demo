# Step 16: Realtime - Broadcast & Presence

## ✅ 概要

Broadcast は任意のメッセージをリアルタイム送信、Presence はユーザーのオンライン状態を共有する機能です。

**学習内容:**
- Broadcast によるメッセージ送信
- Presence でオンライン状態管理
- カーソル位置の共有
- 実用的なコラボレーション機能

## 🛠️ ハンズオン

### Part 1: Broadcast - カーソル位置共有

```typescript
function CursorSharing() {
  const [cursors, setCursors] = useState<any>({})
  const channelRef = useRef<any>(null)

  useEffect(() => {
    const channel = supabase.channel('cursor-room')

    channel
      .on('broadcast', { event: 'cursor' }, ({ payload }) => {
        setCursors((prev: any) => ({
          ...prev,
          [payload.user_id]: payload,
        }))
      })
      .subscribe()

    channelRef.current = channel

    return () => {
      supabase.removeChannel(channel)
    }
  }, [])

  const handleMouseMove = (e: React.MouseEvent) => {
    channelRef.current?.send({
      type: 'broadcast',
      event: 'cursor',
      payload: {
        user_id: 'current-user',
        x: e.clientX,
        y: e.clientY,
      },
    })
  }

  return (
    <div onMouseMove={handleMouseMove}>
      {Object.values(cursors).map((cursor: any) => (
        <div
          key={cursor.user_id}
          style={{
            position: 'fixed',
            left: cursor.x,
            top: cursor.y,
          }}
        >
          🖱️
        </div>
      ))}
    </div>
  )
}
```

### Part 2: Presence - オンライン状態

```typescript
function OnlineUsers() {
  const [onlineUsers, setOnlineUsers] = useState<any[]>([])

  useEffect(() => {
    const channel = supabase.channel('online-users', {
      config: {
        presence: {
          key: 'user-id',
        },
      },
    })

    channel
      .on('presence', { event: 'sync' }, () => {
        const state = channel.presenceState()
        setOnlineUsers(Object.values(state).flat())
      })
      .subscribe(async (status) => {
        if (status === 'SUBSCRIBED') {
          await channel.track({
            user_id: 'current-user-id',
            online_at: new Date().toISOString(),
          })
        }
      })

    return () => {
      supabase.removeChannel(channel)
    }
  }, [])

  return (
    <div>
      <h3>オンライン ({onlineUsers.length})</h3>
      {onlineUsers.map((user) => (
        <div key={user.user_id}>{user.user_id}</div>
      ))}
    </div>
  )
}
```

## 📚 次のステップ

**次へ:** [Step 17: Edge Functions基礎](./step17-edge-functions-basics.md)

---

**完了チェックリスト:**
- [ ] Broadcast を使えた
- [ ] Presence でオンライン状態を管理できた
- [ ] カーソル共有を実装できた
