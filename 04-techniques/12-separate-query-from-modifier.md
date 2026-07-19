# Topic 12 — Separate Query from Modifier

## التقنية

Function يا إما تسأل عن قيمة (Query) يا إما تغيّر state (Modifier) قدر الإمكان. ده يخلي تكرار القراءة آمن ويكشف side effects. أحيانًا atomic command لازم يرجع نتيجة، وده استثناء منطقي.

## Bad Code

```ts
async getPermissions(userId: string) {
  const permissions = await this.repo.findPermissions(userId);
  await this.audit.write('PERMISSIONS_VIEWED', userId);
  return permissions;
}
```

أي cache/retry للquery يكرر audit.

## الخطوات والـFinal Code

ثبت result والaudit باختبار، ثم افصل العقود:

```ts
getPermissions(userId: string) {
  return this.repo.findPermissions(userId);
}

recordPermissionsViewed(userId: string) {
  return this.audit.write('PERMISSIONS_VIEWED', userId);
}

async viewPermissions(userId: string) {
  const permissions = await this.getPermissions(userId);
  await this.recordPermissionsViewed(userId);
  return permissions;
}
```

الـquery بقت نقية بالنسبة للتطبيق، والuse case يحتفظ بالسلوك. trade-off caller يقدر ينادي query وينسى audit؛ لو audit mandatory security contract، خليك في `viewPermissions` public وخلي query الداخلية خاصة.

## NestJS وBefore vs After

افصل read services عن commands لما الحجم يبرر، مش لازم CQRS framework كامل. `create()` طبيعي يرجع id رغم إنه modifier؛ atomic result مفيد.

## تمرين

افصل `findOrCreateCustomer(email)` وحدد race condition.

## Solution

`findByEmail` query و`create` command، لكن orchestration naive فيها race. database unique constraint وupsert/transaction مطلوبين؛ الفصل وحده مش حل concurrency.

## الخلاصة

اكشف side effects وخلي القراءة قابلة للتوقع، مع احترام atomic operations والـmandatory audit.

