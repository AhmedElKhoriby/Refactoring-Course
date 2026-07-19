# Topic 7 — Parallel Change

## الفكرة

`Parallel Change` يغيّر contract مستخدمة في أماكن كتير من غير big bang: `Expand` نضيف الجديد جنب القديم، `Migrate` ننقل consumers تدريجيًا، `Contract` نمسح القديم بعد التأكد.

## Legacy Contract

```ts
interface UserRepository {
  find(id: string): Promise<User | null>;
}
```

محتاجين tenant isolation: `find(tenantId, id)`. تغيير كل callers مرة واحدة خطر.

## الخطوات

```ts
interface UserRepository {
  /** @deprecated استخدم findByTenant */
  find(id: string): Promise<User | null>;
  findByTenant(tenantId: string, id: string): Promise<User | null>;
}
```

في Expand، implementation تدعم الاتنين ونضيف tests. في Migrate ننقل module وراء module ونراقب calls للقديم. في Contract نمسح `find` بعد ما البحث والـtelemetry يثبتوا إن مفيش consumer.

```ts
interface UserRepository {
  findByTenant(tenantId: string, id: string): Promise<User | null>;
}
```

الـtrade-off: فترة مؤقتة فيها APIs مكررة واحتمال إن الانتقال يطول. حط owner وdeadline وmetric. ده أفضل من flag parameter مبهم زي `find(id, true)`.

في NestJS ممكن تضيف provider adapter جديد، تنقل injections تدريجيًا، وبعدها تشيل token القديم. مع APIs خارجية، versioning وdeprecation window أساسيين.

## Before vs After

- Before: عقد بسيط لكنه غير tenant-safe.
- أثناء التغيير: تعقيد مؤقت مقصود وقابل للقياس.
- After: عقد صريح وكل consumer migrated من غير downtime.

## تمرين

خطط Expand/Migrate/Contract لتغيير `send(email, body)` إلى `send(message: EmailMessage)` عبر 12 module.

## Solution

ضيف `sendMessage`، خلّي القديم adapter يبني object، انقل callers على دفعات مع usage logging، ثم امسح القديم في release معلنة. ما تغيّرش semantics بتاعة retry أثناء migration.

## الخلاصة

التكرار المؤقت في migration أحيانًا أأمن من consistency فورية. لازم يبقى له نهاية واضحة.

