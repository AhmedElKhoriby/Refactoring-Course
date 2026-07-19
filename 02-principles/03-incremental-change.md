# Topic 3 — Incremental Change

## الفكرة

التغيير الصغير بيقلل عدد الافتراضات في كل خطوة، يسهّل review، ويخلي الرجوع ومصدر الفشل واضحين. “صغير” يعني behaviorally مفهوم، مش مجرد عدد سطور.

## Bad Plan

إعادة كتابة `ReportService` بالكامل: ORM جديد، DTO جديد، formatting جديد، وcaching في PR واحدة. حتى لو final design كويس، مفيش طريقة سهلة تعرف سبب اختلاف الأرقام.

## خطة Refactoring

```ts
async generate(filters: Filters) {
  const rows = await this.db.query(filters);
  return rows.map(r => ({ name: r.n, total: r.q * r.p }));
}
```

1. Characterization test للoutput الحالي.
2. Extract mapping pure من غير تغيير query.
3. بدّل ORM تحت adapter مع نفس rows contract.
4. غيّر DTO كـ migration منفصلة.
5. ضيف caching كـ feature وراقب invalidation.

```ts
const toReportRow = (row: RawRow): ReportRow => ({
  name: row.n,
  total: row.q * row.p,
});

async generate(filters: Filters) {
  const rows = await this.reportSource.find(filters);
  return rows.map(toReportRow);
}
```

الـtrade-off: intermediate adapters وتكرار مؤقت. حط cleanup step واضحة. موضوع caching مش Refactoring لأنه بيغير timing/staleness behavior.

## Before vs After وفي NestJS

في monorepo، انقل provider/module واحد في كل مرة وحافظ على public contract. استخدم commits قابلة للاختبار، مش commit لكل حركة ميكانيكية بلا معنى.

## تمرين

قسّم migration من direct emails إلى outbox لخمس خطوات deployable من غير downtime.

## Solution

أنشئ outbox table/writer، dual-write مع monitoring، شغّل worker من غير تعطيل direct send، قارن النتائج، حوّل source of send للworker، ثم امسح direct path. dual-send لازم تمنعه بـidempotency.

## الخلاصة

الخطوات الوسيطة الآمنة مش عيب تصميم؛ هي ثمن التحكم في المخاطر.

