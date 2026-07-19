# Topic 6 — Replace Parameter with Query

## التقنية

شيل parameter يقدر callee يحسبه أو يجيبه من data عنده، فتقل duplication في callers. ما تستخدمهاش لو هتخبي I/O أو dependency مهمة.

## Bad Code

```ts
const discount = customer.isVip ? 0.1 : 0;
return priceOrder(order, customer, discount);
```

caller بيحسب معرفة تخص pricing.

## قبل الحل

هل الـcallee عنده كل data اللازمة من غير I/O؟ هل `discount` input policy قابل للتغيير من caller، ولا derived value واحدة؟ قارن نقل calculation بنقل network lookup.

## Senior Review

- **صح:** أزلت parameter مشتقة من source موجود وموثوق.
- **ناقص:** أخفيت repository/network/clock dependency داخل query.
- **افتراض غلط:** parameters الأقل API أفضل دائمًا.
- **بتعالج:** Long Parameter List وDuplicated Calculation؛ وقد تزيد Hidden Dependency لو أسيء استخدامها.

## Final Code

```ts
return priceOrder(order, customer);

function priceOrder(order: Order, customer: Customer): Money {
  const discountRate = customer.isVip ? 0.1 : 0;
  return order.subtotal.multiply(1 - discountRate);
}
```

ثبت outputs باختبارات VIP/non-VIP، انقل الحساب، ثم احذف parameter. المكسب source of truth واحدة. trade-off function بقت تعتمد على Customer أكتر.

## Jest Safety Net

```ts
it.each([
  [true, 9000],
  [false, 10000],
])('preserves VIP pricing', (isVip, expectedMinor) => {
  const result = priceOrder(orderWithSubtotal(10000), customer({ isVip }));
  expect(result.minor).toBe(expectedMinor);
});
```

ما نعملش spy على “query” الداخلية؛ المهم final price. لو نقلنا network lookup جوهها، test محتاجة fake جديدة وده إنذار dependency مخفية.

## تحليل الخطوات

نقل discount calculation جعل ownership أوضح ومنع callers متعارضة. حذف parameter بسّط signature، مقابل coupling أوسع مع Customer. ده أفضل لو rate policy واحدة داخلية؛ لو caller يختار promotion أو simulation، parameter كانت behavior مقصودة ولازم تفضل.

مثال سيئ: إزالة `exchangeRate` وجعل الدالة تنادي network service بنفسها؛ ده hidden I/O ويصعّب reproducibility.

## NestJS وBefore vs After

خلي query pure من object موجود أو dependency ظاهرة. لو محتاج repository، application service تجيب data وتعدّيها غالبًا أو استخدم service dependency صريحة.

## تمرين

هل تشيل `now` من `isExpired(token, now)` وتستخدم `new Date()` داخليًا؟

## Solution

غالبًا لأ؛ `now` dependency زمنية مهمة تجعل الاختبار deterministic. ممكن تمرر `Clock`، لكن ما تخبيش الوقت global.

## الخلاصة

شيل parameter لما callee عنده مصدر موثوق ورخيص، مش لما ده يخفي dependency.
