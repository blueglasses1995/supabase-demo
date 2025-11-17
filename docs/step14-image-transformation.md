# Step 14: 画像変換とCDN

## ✅ 概要

Supabase Storageは、画像の動的リサイズ、最適化、フォーマット変換が可能です。
CDN統合により、世界中のユーザーに高速配信できます。

**学習内容:**
- 画像の動的リサイズ
- WebP変換と最適化
- CDNによる高速配信
- レスポンシブ画像

## 🛠️ ハンズオン

### Part 1: 画像変換

```typescript
// 幅を300pxにリサイズ
const { data } = supabase.storage
  .from('avatars')
  .getPublicUrl('avatar.png', {
    transform: {
      width: 300,
      height: 300,
    },
  })

// アスペクト比を維持してリサイズ
const { data } = supabase.storage
  .from('photos')
  .getPublicUrl('photo.jpg', {
    transform: {
      width: 800,
      resize: 'contain',  // 'cover', 'fill'
    },
  })

// 画質指定
const { data } = supabase.storage
  .from('photos')
  .getPublicUrl('photo.jpg', {
    transform: {
      width: 500,
      quality: 80,  // 1-100
    },
  })

// WebP変換
const { data } = supabase.storage
  .from('photos')
  .getPublicUrl('photo.jpg', {
    transform: {
      width: 500,
      format: 'webp',
    },
  })
```

### Part 2: レスポンシブ画像

```typescript
function ResponsiveImage({ path }: { path: string }) {
  const getImageUrl = (width: number) => {
    const { data } = supabase.storage
      .from('photos')
      .getPublicUrl(path, {
        transform: { width, format: 'webp' },
      })
    return data.publicUrl
  }

  return (
    <img
      src={getImageUrl(800)}
      srcSet={`
        ${getImageUrl(400)} 400w,
        ${getImageUrl(800)} 800w,
        ${getImageUrl(1200)} 1200w
      `}
      sizes="(max-width: 640px) 400px, (max-width: 1024px) 800px, 1200px"
      alt="Responsive"
    />
  )
}
```

## 📚 次のステップ

**次へ:** [Step 15: Realtime - Database Changes](./step15-realtime-database.md)

---

**完了チェックリスト:**
- [ ] 画像を動的にリサイズできた
- [ ] WebP変換を理解した
- [ ] レスポンシブ画像を実装できた
