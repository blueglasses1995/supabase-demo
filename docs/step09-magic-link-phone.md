# Step 09: Magic Link & Phone認証

## ✅ 概要

Magic LinkとPhone認証は、パスワードレスでログインできる便利な認証方法です。
セキュアで、ユーザー体験も向上します。

**学習内容:**
- Magic Link認証の実装
- Phone認証の実装
- OTP (One-Time Password)
- メール/SMSテンプレートのカスタマイズ

## 🔧 技術的な原理

### Magic Link フロー

```
1. ユーザーがメールアドレスを入力
    ↓
2. Supabaseがワンタイムリンクを生成
    ↓
3. メールでリンクを送信
    ↓
4. ユーザーがリンクをクリック
    ↓
5. トークンを検証してセッション作成
    ↓
6. ログイン完了
```

### Phone認証フロー

```
1. ユーザーが電話番号を入力
    ↓
2. Supabaseが6桁のOTPを生成
    ↓
3. SMSでOTPを送信
    ↓
4. ユーザーがOTPを入力
    ↓
5. OTPを検証
    ↓
6. ログイン完了
```

## 🛠️ ハンズオン

### Part 1: Magic Link認証

```typescript
// src/components/MagicLinkAuth.tsx
import { useState } from 'react'
import { supabase } from '../lib/supabase'

export function MagicLinkAuth() {
  const [email, setEmail] = useState('')
  const [loading, setLoading] = useState(false)
  const [sent, setSent] = useState(false)

  const handleMagicLink = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)

    const { error } = await supabase.auth.signInWithOtp({
      email,
      options: {
        emailRedirectTo: `${window.location.origin}/auth/callback`,
      },
    })

    if (error) {
      alert(error.message)
    } else {
      setSent(true)
      alert('メールを確認してください!')
    }

    setLoading(false)
  }

  if (sent) {
    return (
      <div>
        <p>Magic Linkをメールで送信しました!</p>
        <p>{email} を確認してください。</p>
      </div>
    )
  }

  return (
    <form onSubmit={handleMagicLink}>
      <h2>Magic Linkでログイン</h2>

      <input
        type="email"
        placeholder="メールアドレス"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />

      <button type="submit" disabled={loading}>
        {loading ? '送信中...' : 'Magic Linkを送信'}
      </button>
    </form>
  )
}
```

### Part 2: Phone認証 (OTP送信)

```typescript
// src/components/PhoneAuth.tsx
import { useState } from 'react'
import { supabase } from '../lib/supabase'

export function PhoneAuth() {
  const [phone, setPhone] = useState('')
  const [otp, setOtp] = useState('')
  const [loading, setLoading] = useState(false)
  const [otpSent, setOtpSent] = useState(false)

  const handleSendOTP = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)

    const { error } = await supabase.auth.signInWithOtp({
      phone,
    })

    if (error) {
      alert(error.message)
    } else {
      setOtpSent(true)
      alert('SMSにOTPを送信しました!')
    }

    setLoading(false)
  }

  const handleVerifyOTP = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)

    const { error } = await supabase.auth.verifyOtp({
      phone,
      token: otp,
      type: 'sms',
    })

    if (error) {
      alert(error.message)
    } else {
      alert('ログイン成功!')
    }

    setLoading(false)
  }

  if (!otpSent) {
    return (
      <form onSubmit={handleSendOTP}>
        <h2>電話番号でログイン</h2>

        <input
          type="tel"
          placeholder="+81 90 1234 5678"
          value={phone}
          onChange={(e) => setPhone(e.target.value)}
          required
        />

        <button type="submit" disabled={loading}>
          {loading ? '送信中...' : 'OTPを送信'}
        </button>
      </form>
    )
  }

  return (
    <form onSubmit={handleVerifyOTP}>
      <h2>OTPを入力</h2>
      <p>SMSで送信された6桁のコードを入力してください</p>

      <input
        type="text"
        placeholder="123456"
        value={otp}
        onChange={(e) => setOtp(e.target.value)}
        required
        maxLength={6}
      />

      <button type="submit" disabled={loading}>
        {loading ? '確認中...' : '確認'}
      </button>
    </form>
  )
}
```

### Part 3: メールテンプレートのカスタマイズ

```
Supabase Studio:
1. Authentication → Email Templates
2. "Confirm signup", "Magic Link" などを編集
3. HTMLテンプレート編集可能

変数:
{{ .ConfirmationURL }}  - 確認リンク
{{ .Token }}            - OTPコード
{{ .SiteURL }}          - サイトURL
{{ .Email }}            - メールアドレス
```

カスタムテンプレート例:

```html
<h2>ようこそ!</h2>
<p>以下のリンクをクリックしてログインしてください:</p>
<a href="{{ .ConfirmationURL }}">ログイン</a>
<p>このリンクは1時間有効です。</p>
```

## 📚 次のステップ

**次へ:** [Step 10: Row Level Security (RLS)](./step10-row-level-security.md)

---

**完了チェックリスト:**
- [ ] Magic Link認証を実装できた
- [ ] Phone認証を実装できた
- [ ] OTPの仕組みを理解した
