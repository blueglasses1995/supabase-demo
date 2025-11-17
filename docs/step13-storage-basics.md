# Step 13: Storage基礎

## ✅ 概要

Supabase Storageは、S3互換のオブジェクトストレージです。
画像、動画、ドキュメントなど、あらゆるファイルを保存・配信できます。

**学習内容:**
- バケットの作成と管理
- ファイルのアップロード/ダウンロード
- パス構造とアクセス制御
- RLSとの統合

## 🔧 技術的な原理

```
クライアント
    ↓
Supabase Storage API
    ↓
S3互換ストレージ
    ↓
storage.objects テーブル (メタデータ)
    ↓
RLS ポリシー適用
```

## 🛠️ ハンズオン

### Part 1: バケット作成

```sql
-- SQL でバケット作成
INSERT INTO storage.buckets (id, name, public)
VALUES ('avatars', 'avatars', true);

-- または Studio UI で作成
-- Storage → New Bucket
```

### Part 2: ファイルアップロード

```typescript
// src/components/FileUpload.tsx
import { useState } from 'react'
import { supabase } from '../lib/supabase'

export function FileUpload() {
  const [uploading, setUploading] = useState(false)

  const uploadFile = async (event: React.ChangeEvent<HTMLInputElement>) => {
    try {
      setUploading(true)

      if (!event.target.files || event.target.files.length === 0) {
        throw new Error('ファイルを選択してください')
      }

      const file = event.target.files[0]
      const fileExt = file.name.split('.').pop()
      const fileName = `${Math.random()}.${fileExt}`
      const filePath = `${fileName}`

      const { error: uploadError } = await supabase.storage
        .from('avatars')
        .upload(filePath, file)

      if (uploadError) {
        throw uploadError
      }

      alert('アップロード成功!')
    } catch (error: any) {
      alert(error.message)
    } finally {
      setUploading(false)
    }
  }

  return (
    <div>
      <input
        type="file"
        onChange={uploadFile}
        disabled={uploading}
      />
    </div>
  )
}
```

### Part 3: 画像表示

```typescript
// 公開URLを取得
const { data } = supabase.storage
  .from('avatars')
  .getPublicUrl('avatar.png')

console.log(data.publicUrl)
// https://xxx.supabase.co/storage/v1/object/public/avatars/avatar.png

// React コンポーネント
function Avatar({ path }: { path: string }) {
  const { data } = supabase.storage
    .from('avatars')
    .getPublicUrl(path)

  return <img src={data.publicUrl} alt="Avatar" />
}
```

### Part 4: ファイル一覧・削除

```typescript
// ファイル一覧取得
const { data, error } = await supabase.storage
  .from('avatars')
  .list('folder', {
    limit: 100,
    offset: 0,
    sortBy: { column: 'name', order: 'asc' },
  })

// ファイル削除
const { error } = await supabase.storage
  .from('avatars')
  .remove(['avatar1.png', 'avatar2.png'])
```

### Part 5: RLSポリシー

```sql
-- storage.objects にRLSポリシーを設定
CREATE POLICY "Users can upload own avatar"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );

CREATE POLICY "Users can view own avatar"
  ON storage.objects FOR SELECT
  USING (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );

CREATE POLICY "Users can delete own avatar"
  ON storage.objects FOR DELETE
  USING (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );
```

## 📚 次のステップ

**次へ:** [Step 14: 画像変換とCDN](./step14-image-transformation.md)

---

**完了チェックリスト:**
- [ ] バケットを作成できた
- [ ] ファイルをアップロードできた
- [ ] ファイルを表示できた
- [ ] Storage RLSを理解した
