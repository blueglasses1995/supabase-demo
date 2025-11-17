# Step 07: Authentication基礎

## ✅ 概要

Supabase Authは、GoTrueをベースにした強力な認証システムです。
メール/パスワード認証、OAuth、Magic Linkなど、多様な認証方法を簡単に実装できます。

**学習内容:**
- Supabase Authの仕組み
- メール/パスワード認証の実装
- JWTトークンの理解
- auth.usersテーブルの活用

## 🔧 技術的な原理

### Supabase Auth のアーキテクチャ

```
Client Application
    ↓
Supabase Client SDK
    ↓
GoTrue (Auth Server)
    ↓
auth.users テーブル (PostgreSQL)
    ↓
JWT Token 発行
    ↓
Client に返却
    ↓
以降のリクエストに JWT を含める
    ↓
PostgREST が JWT を検証
    ↓
auth.uid() でユーザーID取得
    ↓
RLS でアクセス制御
```

### JWT (JSON Web Token) の構造

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

↓ デコード ↓

Header: {"alg": "HS256", "typ": "JWT"}
Payload: {"sub": "user-id", "email": "user@example.com", "role": "authenticated"}
Signature: (秘密鍵で署名)
```

### auth スキーマの構造

```sql
auth.users            -- ユーザーの基本情報
auth.identities       -- OAuth プロバイダー情報
auth.sessions         -- アクティブなセッション
auth.refresh_tokens   -- リフレッシュトークン
```

## ⚖️ メリット・デメリット

### メリット

1. **包括的な認証機能**
   - メール/パスワード
   - OAuth (Google, GitHub, etc.)
   - Magic Link
   - Phone認証

2. **セキュアな設計**
   - JWT ベース
   - PKCE フロー対応
   - セッション管理

3. **簡単な実装**
   - SDK で数行のコード
   - メール送信機能内蔵

4. **RLSとの統合**
   - auth.uid() で現在のユーザーID取得
   - 行レベルのアクセス制御

### デメリット

1. **カスタマイズの制約**
   - 認証フローのカスタマイズに制限
   - 独自の認証ロジックには工夫が必要

2. **メール送信の制限**
   - 無料プランでは送信数に制限
   - カスタムSMTPは有料プラン

## 🛠️ ハンズオン

### Part 1: プロジェクトのセットアップ

```bash
# プロジェクト作成
npm create vite@latest my-auth-app -- --template react-ts
cd my-auth-app
npm install

# Supabase クライアントをインストール
npm install @supabase/supabase-js
```

### Part 2: Supabase クライアントの初期化

```typescript
// src/lib/supabase.ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

```env
# .env.local
VITE_SUPABASE_URL=http://localhost:54321
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### Part 3: サインアップ (新規登録)

```typescript
// src/components/SignUp.tsx
import { useState } from 'react'
import { supabase } from '../lib/supabase'

export function SignUp() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const handleSignUp = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)
    setError(null)

    const { data, error } = await supabase.auth.signUp({
      email,
      password,
    })

    if (error) {
      setError(error.message)
    } else {
      alert('確認メールを送信しました!')
    }

    setLoading(false)
  }

  return (
    <form onSubmit={handleSignUp}>
      <h2>新規登録</h2>
      {error && <div className="error">{error}</div>}

      <input
        type="email"
        placeholder="メールアドレス"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />

      <input
        type="password"
        placeholder="パスワード (6文字以上)"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        required
        minLength={6}
      />

      <button type="submit" disabled={loading}>
        {loading ? '登録中...' : '登録'}
      </button>
    </form>
  )
}
```

### Part 4: サインイン (ログイン)

```typescript
// src/components/SignIn.tsx
import { useState } from 'react'
import { supabase } from '../lib/supabase'

export function SignIn() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const handleSignIn = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)
    setError(null)

    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    })

    if (error) {
      setError(error.message)
    } else {
      console.log('ログイン成功!', data.user)
    }

    setLoading(false)
  }

  return (
    <form onSubmit={handleSignIn}>
      <h2>ログイン</h2>
      {error && <div className="error">{error}</div>}

      <input
        type="email"
        placeholder="メールアドレス"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />

      <input
        type="password"
        placeholder="パスワード"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        required
      />

      <button type="submit" disabled={loading}>
        {loading ? 'ログイン中...' : 'ログイン'}
      </button>
    </form>
  )
}
```

### Part 5: 認証状態の管理

```typescript
// src/hooks/useAuth.ts
import { useEffect, useState } from 'react'
import { User } from '@supabase/supabase-js'
import { supabase } from '../lib/supabase'

export function useAuth() {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // 現在のセッションを取得
    supabase.auth.getSession().then(({ data: { session } }) => {
      setUser(session?.user ?? null)
      setLoading(false)
    })

    // 認証状態の変化を監視
    const {
      data: { subscription },
    } = supabase.auth.onAuthStateChange((_event, session) => {
      setUser(session?.user ?? null)
    })

    return () => subscription.unsubscribe()
  }, [])

  return { user, loading }
}
```

### Part 6: サインアウト

```typescript
// src/components/SignOut.tsx
import { supabase } from '../lib/supabase'

export function SignOut() {
  const handleSignOut = async () => {
    const { error } = await supabase.auth.signOut()
    if (error) {
      console.error('Error signing out:', error.message)
    }
  }

  return (
    <button onClick={handleSignOut}>
      ログアウト
    </button>
  )
}
```

### Part 7: プロフィールテーブルの作成

```sql
-- profiles テーブルを作成
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  username TEXT UNIQUE,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- RLS を有効化
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- ポリシー: 誰でも閲覧可能
CREATE POLICY "Profiles are viewable by everyone"
  ON profiles FOR SELECT
  USING (true);

-- ポリシー: ユーザーは自分のプロフィールのみ更新可能
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- ユーザー登録時に自動でプロフィール作成
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger AS $$
BEGIN
  INSERT INTO public.profiles (id, username, full_name)
  VALUES (
    NEW.id,
    NEW.raw_user_meta_data->>'username',
    NEW.raw_user_meta_data->>'full_name'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- トリガー設定
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION public.handle_new_user();
```

### Part 8: プロフィール取得と更新

```typescript
// src/components/Profile.tsx
import { useEffect, useState } from 'react'
import { supabase } from '../lib/supabase'
import { useAuth } from '../hooks/useAuth'

export function Profile() {
  const { user } = useAuth()
  const [profile, setProfile] = useState<any>(null)
  const [loading, setLoading] = useState(true)
  const [username, setUsername] = useState('')
  const [fullName, setFullName] = useState('')

  useEffect(() => {
    if (user) {
      getProfile()
    }
  }, [user])

  async function getProfile() {
    try {
      setLoading(true)
      const { data, error } = await supabase
        .from('profiles')
        .select('*')
        .eq('id', user!.id)
        .single()

      if (error) throw error

      setProfile(data)
      setUsername(data.username || '')
      setFullName(data.full_name || '')
    } catch (error: any) {
      alert(error.message)
    } finally {
      setLoading(false)
    }
  }

  async function updateProfile() {
    try {
      setLoading(true)
      const { error } = await supabase
        .from('profiles')
        .update({
          username,
          full_name: fullName,
          updated_at: new Date().toISOString(),
        })
        .eq('id', user!.id)

      if (error) throw error

      alert('プロフィールを更新しました!')
    } catch (error: any) {
      alert(error.message)
    } finally {
      setLoading(false)
    }
  }

  return (
    <div>
      <h2>プロフィール</h2>
      <p>Email: {user?.email}</p>

      <input
        type="text"
        placeholder="ユーザー名"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
      />

      <input
        type="text"
        placeholder="氏名"
        value={fullName}
        onChange={(e) => setFullName(e.target.value)}
      />

      <button onClick={updateProfile} disabled={loading}>
        {loading ? '更新中...' : '更新'}
      </button>
    </div>
  )
}
```

## 🎓 ベストプラクティス

### 1. パスワード要件の強化

```typescript
// 強力なパスワードポリシー
const validatePassword = (password: string) => {
  const minLength = 8
  const hasUpperCase = /[A-Z]/.test(password)
  const hasLowerCase = /[a-z]/.test(password)
  const hasNumbers = /\d/.test(password)
  const hasSpecialChar = /[!@#$%^&*]/.test(password)

  return (
    password.length >= minLength &&
    hasUpperCase &&
    hasLowerCase &&
    hasNumbers &&
    hasSpecialChar
  )
}
```

### 2. エラーハンドリング

```typescript
try {
  const { data, error } = await supabase.auth.signInWithPassword({
    email,
    password,
  })

  if (error) {
    // エラー種類に応じた処理
    if (error.message.includes('Invalid login credentials')) {
      setError('メールアドレスまたはパスワードが正しくありません')
    } else if (error.message.includes('Email not confirmed')) {
      setError('メールアドレスが確認されていません')
    } else {
      setError(error.message)
    }
  }
} catch (err) {
  setError('予期しないエラーが発生しました')
}
```

## 📚 次のステップ

**次へ:** [Step 08: OAuth Provider統合](./step08-oauth-providers.md)

---

**完了チェックリスト:**
- [ ] Supabase Auth の仕組みを理解した
- [ ] サインアップ/サインインを実装できた
- [ ] JWT トークンの役割を理解した
- [ ] プロフィールテーブルを作成できた
- [ ] 認証状態を管理できた
