# Step 18: Background Tasks & Webhooks

## ✅ 概要

Edge Functionsを使ったバックグラウンドタスクとWebhook処理を学びます。
非同期処理、定期実行、外部サービスとの統合を実装できます。

**学習内容:**
- Database Webhooks
- pg_cron による定期実行
- 非同期処理のパターン
- Webhook受信

## 🛠️ ハンズオン

### Part 1: Database Webhooks

```sql
-- Database Webhook を設定 (Studio UI)
-- Database → Webhooks → Enable Webhook

-- 新規投稿時にEdge Functionを呼び出す
CREATE OR REPLACE FUNCTION notify_new_post()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM net.http_post(
    url := 'https://your-project.supabase.co/functions/v1/process-post',
    headers := '{"Content-Type": "application/json", "Authorization": "Bearer ' || current_setting('app.settings.service_role_key') || '"}'::jsonb,
    body := json_build_object('post_id', NEW.id, 'title', NEW.title)::text
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER on_post_created
  AFTER INSERT ON posts
  FOR EACH ROW
  EXECUTE FUNCTION notify_new_post();
```

### Part 2: Webhook受信

```typescript
// supabase/functions/stripe-webhook/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import Stripe from 'https://esm.sh/stripe@12.0.0'

const stripe = new Stripe(Deno.env.get('STRIPE_SECRET_KEY') || '', {
  apiVersion: '2023-10-16',
})

serve(async (req) => {
  const signature = req.headers.get('stripe-signature')
  const body = await req.text()

  try {
    const event = stripe.webhooks.constructEvent(
      body,
      signature!,
      Deno.env.get('STRIPE_WEBHOOK_SECRET')!
    )

    switch (event.type) {
      case 'payment_intent.succeeded':
        // 支払い成功処理
        console.log('Payment succeeded:', event.data.object.id)
        break

      case 'customer.subscription.created':
        // サブスクリプション作成処理
        console.log('Subscription created:', event.data.object.id)
        break
    }

    return new Response(JSON.stringify({ received: true }), {
      headers: { 'Content-Type': 'application/json' },
    })
  } catch (err) {
    return new Response(
      JSON.stringify({ error: err.message }),
      { status: 400, headers: { 'Content-Type': 'application/json' } }
    )
  }
})
```

### Part 3: pg_cron 定期実行

```sql
-- pg_cron Extension を有効化
CREATE EXTENSION IF NOT EXISTS pg_cron;

-- 毎日午前2時に古いログを削除
SELECT cron.schedule(
  'delete-old-logs',
  '0 2 * * *',
  $$DELETE FROM logs WHERE created_at < NOW() - INTERVAL '30 days'$$
);

-- 毎時間実行
SELECT cron.schedule(
  'hourly-task',
  '0 * * * *',
  $$SELECT process_pending_tasks()$$
);

-- スケジュール確認
SELECT * FROM cron.job;

-- スケジュール削除
SELECT cron.unschedule('delete-old-logs');
```

### Part 4: メール送信 (Resend統合)

```typescript
// supabase/functions/send-email/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'

serve(async (req) => {
  const { to, subject, html } = await req.json()

  const res = await fetch('https://api.resend.com/emails', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${Deno.env.get('RESEND_API_KEY')}`,
    },
    body: JSON.stringify({
      from: 'noreply@yourdomain.com',
      to,
      subject,
      html,
    }),
  })

  const data = await res.json()

  return new Response(
    JSON.stringify(data),
    { headers: { 'Content-Type': 'application/json' } }
  )
})
```

## 📚 次のステップ

**次へ:** [Step 19: Vector/pgvector - AI統合](./step19-vector-ai.md)

---

**完了チェックリスト:**
- [ ] Database Webhookを設定できた
- [ ] Webhook受信を実装できた
- [ ] pg_cronで定期実行できた
- [ ] 外部サービスと統合できた
