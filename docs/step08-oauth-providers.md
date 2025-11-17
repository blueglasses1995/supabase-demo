# Step 08: OAuth Provider統合

## ✅ 概要

SupabaseはGoogle, GitHub, Twitter, Discordなど20以上のOAuthプロバイダーに対応しています。
ソーシャルログインを実装することで、ユーザー体験を向上できます。

**学習内容:**
- OAuth認証フローの理解
- Google, GitHub認証の実装
- プロバイダー設定
- マルチプロバイダー対応

## 🔧 技術的な原理

### OAuth 2.0 フロー

```
1. ユーザーが「Googleでログイン」をクリック
    ↓
2. GoogleのOAuth同意画面にリダイレクト
    ↓
3. ユーザーが許可
    ↓
4. Googleが認証コードを返す
    ↓
5. Supabaseが認証コードをトークンに交換
    ↓
6. ユーザー情報を取得してauth.usersに保存
    ↓
7. JWTトークンを発行してクライアントに返す
```

## 🛠️ ハンズオン

### Part 1: Google OAuth設定

#### 1. Google Cloud Consoleでの設定

```
1. https://console.cloud.google.com/ にアクセス
2. プロジェクトを作成
3. 「APIとサービス」→「認証情報」
4. 「OAuth 2.0 クライアント ID」を作成
5. 承認済みのリダイレクト URI を追加:
   https://your-project.supabase.co/auth/v1/callback
```

#### 2. Supabase Studioでの設定

```
1. Authentication → Providers
2. Google を有効化
3. Client ID と Client Secret を入力
4. Save
```

#### 3. フロントエンド実装

```typescript
// src/components/GoogleSignIn.tsx
import { supabase } from '../lib/supabase'

export function GoogleSignIn() {
  const handleGoogleSignIn = async () => {
    const { data, error } = await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: {
        redirectTo: window.location.origin,
        queryParams: {
          access_type: 'offline',
          prompt: 'consent',
        },
      },
    })

    if (error) {
      console.error('Error signing in with Google:', error.message)
    }
  }

  return (
    <button onClick={handleGoogleSignIn}>
      Googleでログイン
    </button>
  )
}
```

### Part 2: GitHub OAuth設定

#### 1. GitHub OAuth App作成

```
1. GitHub Settings → Developer settings → OAuth Apps
2. New OAuth App
3. Authorization callback URL:
   https://your-project.supabase.co/auth/v1/callback
4. Client ID と Client Secret を取得
```

#### 2. フロントエンド実装

```typescript
// src/components/GitHubSignIn.tsx
import { supabase } from '../lib/supabase'

export function GitHubSignIn() {
  const handleGitHubSignIn = async () => {
    const { data, error } = await supabase.auth.signInWithOAuth({
      provider: 'github',
      options: {
        redirectTo: window.location.origin,
      },
    })

    if (error) {
      console.error('Error:', error.message)
    }
  }

  return (
    <button onClick={handleGitHubSignIn}>
      GitHubでログイン
    </button>
  )
}
```

### Part 3: 複数プロバイダー対応

```typescript
// src/components/SocialAuth.tsx
import { Provider } from '@supabase/supabase-js'
import { supabase } from '../lib/supabase'

type SocialProvider = Extract<Provider, 'google' | 'github' | 'twitter'>

export function SocialAuth() {
  const handleSocialSignIn = async (provider: SocialProvider) => {
    const { error } = await supabase.auth.signInWithOAuth({
      provider,
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    })

    if (error) {
      console.error(`Error signing in with ${provider}:`, error.message)
    }
  }

  return (
    <div>
      <h3>ソーシャルログイン</h3>
      <button onClick={() => handleSocialSignIn('google')}>
        Google
      </button>
      <button onClick={() => handleSocialSignIn('github')}>
        GitHub
      </button>
      <button onClick={() => handleSocialSignIn('twitter')}>
        Twitter
      </button>
    </div>
  )
}
```

### Part 4: プロバイダー情報の取得

```typescript
// ユーザーがどのプロバイダーでログインしたか確認
const { data: { user } } = await supabase.auth.getUser()

if (user) {
  // identities から プロバイダー情報を取得
  const providers = user.identities?.map((identity) => identity.provider)
  console.log('Logged in with:', providers)
  // 例: ['google'], ['github'], ['email']
}
```

```sql
-- auth.identities テーブルをクエリ
SELECT
  u.email,
  i.provider,
  i.created_at
FROM auth.users u
JOIN auth.identities i ON u.id = i.user_id
WHERE u.id = auth.uid();
```

## 📚 次のステップ

**次へ:** [Step 09: Magic Link & Phone認証](./step09-magic-link-phone.md)

---

**完了チェックリスト:**
- [ ] OAuth フローを理解した
- [ ] Google認証を実装できた
- [ ] GitHub認証を実装できた
- [ ] 複数プロバイダーに対応できた
