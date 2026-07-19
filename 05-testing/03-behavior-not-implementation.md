# Topic 3 — Test Behavior, Not Implementation

## الفكرة

Test جيدة تفشل لما contract يتكسر، مش لما private method تتسمّى أو الدالة تتقسم. اسأل: المستهلك يلاحظ إيه؟ output، error، persisted state، أو external call مهم.

## Brittle Test

```ts
jest.spyOn(service as any, 'calculateDiscount');
await service.checkout(order);
expect(service['calculateDiscount']).toHaveBeenCalledWith(order);
```

لو inline الحساب أو نقلناه لـpolicy، test تفشل رغم ثبات السعر.

## قبل ما تشوف البديل

مين consumer للـcheckout وإيه اللي يلاحظه؟ هل amount المرسلة للgateway behavior؟ هل عدد calls وترتيبها مهمين؟ اكتب assertion تفضل صحيحة لو calculation اتعملت inline أو Strategy.

## Senior Review

- **صح:** assert على charged amount/error/persisted result من public contract.
- **ناقص:** استبدلت private spy بـsnapshot ضخمة أو mock internals أخرى.
- **افتراض غلط:** كل collaborator call implementation detail؛ payment/audit boundary ممكن تكون behavior مهم.
- **التصنيف:** brittle test test smell وtechnical debt لو تمنع refactoring؛ اختلاف matcher style preference.

## Behavior Test

```ts
it('charges VIP customer 10% less', async () => {
  gateway.charge = jest.fn().mockResolvedValue({ id: 'p1' });
  await service.checkout(vipOrder({ subtotal: 10_000 }));
  expect(gateway.charge).toHaveBeenCalledWith(
    expect.objectContaining({ amountInMinor: 9_000 }),
  );
});
```

هنا gateway call observable ومهم. لو sequence بين save/charge contract reliability، اختبره؛ غير كده ما تقيدش order بلا سبب.

## تحليل التحويل

حذفنا spy على private structure واستبدلناه بنتيجة يلاحظها boundary. اتحسنت حرية إعادة التصميم، مقابل failure أقل تحديدًا لو الحساب انكسر. pure calculator test تكمل الصورة. ده أفضل موضوعيًا لأن هدف test حماية behavior، لكن تعريف “observable” سياقي حسب contract.

## Trade-offs

اختبارات public behavior أوسع وأثبت، لكن failure location أقل دقة. pure unit tests للقواعد بتدي feedback دقيق من غير implementation coupling لأنها تختبر API صغيرة مقصودة.

في NestJS، controller e2e يثبت status/body، service test يثبت orchestration، وdomain test يثبت rules. متكررّش نفس كل الحالات في الثلاث مستويات.

## تمرين

حوّل test بتتوقع نداء private `hashPassword` لاختبار behavior.

## Solution

مرر `PasswordHasher` boundary كdependency، assert إنه استُخدم لو hashing external security contract، أو integration test إن stored password مش plain وإن verify ينجح. متختبرش اسم private method.

## الخلاصة

اربط tests بما يهم المستهلك. كل assertion على implementation هي تكلفة refactoring مستقبلية.
