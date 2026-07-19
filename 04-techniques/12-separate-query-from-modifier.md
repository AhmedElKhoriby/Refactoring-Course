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

## قبل الحل

هل audit جزء mandatory من “view” ولا side effect خفي لدالة اسمها `get`؟ مين callers اللي محتاجة read من غير audit؟ هل الفصل ممكن يسمح bypass أمني؟

## Senior Review

- **صح:** فصلت primitive operations وحافظت على public audited use case.
- **ناقص:** جعلت raw query public فصار audit اختياريًا بالغلط.
- **افتراض غلط:** command لا يجوز ترجع value؛ create returning id طبيعي.
- **بتعالج:** Hidden Side Effects وMutable Data، وتحسن testability؛ لا تستدعي CQRS framework تلقائيًا.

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

## Jest Safety Net

```ts
it('returns permissions and records one view', async () => {
  repo.findPermissions.mockResolvedValue(['CONTRACT_VIEW']);
  await expect(service.viewPermissions('u1')).resolves.toEqual(['CONTRACT_VIEW']);
  expect(audit.write).toHaveBeenCalledWith('PERMISSIONS_VIEWED', 'u1');
});

it('keeps the raw query free from audit side effects', async () => {
  await service.getPermissions('u1');
  expect(audit.write).not.toHaveBeenCalled();
});
```

لو `getPermissions` private، اختبرها من collaborator أو contract أصغر بدل bracket access للprivate method.

## تحليل الخطوات

`getPermissions` عزل القراءة، و`recordPermissionsViewed` كشف modifier، ثم `viewPermissions` أعاد orchestration بنفس order. المكسب اختبار وإعادة استخدام، والسعر API surface وخطر bypass. visibility تحدد إذا التحسين آمن؛ القرار سياقي حسب audit contract.

## NestJS وBefore vs After

افصل read services عن commands لما الحجم يبرر، مش لازم CQRS framework كامل. `create()` طبيعي يرجع id رغم إنه modifier؛ atomic result مفيد.

## تمرين

افصل `findOrCreateCustomer(email)` وحدد race condition.

## Solution

`findByEmail` query و`create` command، لكن orchestration naive فيها race. database unique constraint وupsert/transaction مطلوبين؛ الفصل وحده مش حل concurrency.

## الخلاصة

اكشف side effects وخلي القراءة قابلة للتوقع، مع احترام atomic operations والـmandatory audit.
