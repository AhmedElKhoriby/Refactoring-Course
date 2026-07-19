# Topic 4 — Common Test Smells

## أشهر الروائح

- `Mystery Guest`: fixture/database state مخفية.
- `Fragile Test`: assertions على private calls أو ترتيب غير مهم.
- `Mock Explosion`: كل test فيها 10 mocks.
- `Slow Test`: setup framework/DB من غير داعي.
- `Conditional Test Logic`: loops وifs تخفي الحالة.
- `Obscure Assertion`: expected object ضخم من غير معنى.
- `Test Interdependence`: test تنجح حسب ترتيب التشغيل.

## Bad Test

```ts
it('works', async () => {
  const module = await buildWholeApp();
  seedEverything();
  const result = await service.run(loadFixture('data.json'));
  expect(result).toMatchSnapshot();
});
```

مش واضح السلوك ولا سبب failure، وsnapshot ممكن تثبّت noise.

## Refactored Test

```ts
it('rejects a signed contract without sending notification', async () => {
  const contract = contractBuilder().signed().build();

  await expect(service.cancel(contract.id)).rejects.toThrow('CONTRACT_SIGNED');

  expect(notifier.send).not.toHaveBeenCalled();
});
```

fixture محلية مقروءة، behavior في الاسم، assertions محددة. trade-off builders نفسها محتاجة بساطة؛ builder سحرية ممكن تبقى Mystery Guest جديدة.

## NestJS وإصلاح تدريجي

افصل pure tests عن integration suites، reset mocks/state في كل test، واستخدم database transaction/isolated schema. متعملش rewrite للtest suite؛ أصلح tests اللي بتمنع refactoring الحالي.

## تمرين

شخّص test فيها 14 mocks وsnapshot 300 سطر و`if (process.env.CI)`.

## Solution

Mock Explosion + Overspecified Snapshot + Conditional Test. اقسم use case أو اختبر boundary أعلى، استبدل snapshot بـassertions على fields المهمة، وخلي environment ثابت أو suites منفصلة معلنة.

## الخلاصة

Test code محتاج readability وisolation زي production code. الرائحة دليل تحقيق، مش أمر rewrite.

