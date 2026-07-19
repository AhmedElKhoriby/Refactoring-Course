# Topic 4 — Safety-Driven

## الفكرة

اختار شبكة الأمان حسب نوع الخطر: compiler للـstatic contracts، unit tests للrules، integration tests للـDB/framework، contract tests للـconsumers، وobservability للواقع. 100% coverage مش ضمان، وtest واحدة مناسبة ممكن تكون أهم من عشرين سطحية.

## Bad Refactoring

```ts
async transfer(from: string, to: string, amount: number) {
  await this.accounts.debit(from, amount);
  await this.accounts.credit(to, amount);
}
```

نقلها لـrepository method من غير اختبار transaction boundary ممكن يسيب خصم من غير إضافة.

## خطوات آمنة

1. عرّف invariants: مجموع الرصيد ثابت، ومفيش partial transfer.
2. Integration test بفشل credit.
3. انقل orchestration جوه transaction.
4. شغّل test، وراقب metrics بعد deploy.

```ts
async transfer(from: string, to: string, amount: number) {
  await this.unitOfWork.transaction(async tx => {
    await tx.accounts.debit(from, amount);
    await tx.accounts.credit(to, amount);
  });
}
```

ده مش structure فقط لو القديم كان يسمح partial failure؛ هو behavior correction. لازم يتسمى ويتراجع كده. الـtrade-off: transaction أطول وlocking محتمل.

## Before vs After وفي NestJS

Unit test وحدها مش هتثبت transaction. استخدم test database أو integration environment، وخلي e2e للcritical flow. في NestJS اختبر Pipes/Guards serialization لما التغيير يعدي framework boundary.

## تمرين

اربط كل تغيير بحماية: rename private method، تغيير SQL join، نقل event name، وتبسيط pure calculator.

## Solution

Rename: IDE+typecheck+unit tests. SQL: integration tests وquery plan/performance. Event: contract tests مع consumers وtelemetry. Pure calculator: table-driven unit tests وproperty/invariant cases.

## الخلاصة

الأمان مش test command واحدة؛ هو اختيار دليل مناسب إن السلوك المهم فضل صحيح.

