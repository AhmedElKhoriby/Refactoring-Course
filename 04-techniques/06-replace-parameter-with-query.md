# Topic 6 — Replace Parameter with Query

## التقنية

شيل parameter يقدر callee يحسبه أو يجيبه من data عنده، فتقل duplication في callers. ما تستخدمهاش لو هتخبي I/O أو dependency مهمة.

## Bad Code

```ts
const discount = customer.isVip ? 0.1 : 0;
return priceOrder(order, customer, discount);
```

caller بيحسب معرفة تخص pricing.

## Final Code

```ts
return priceOrder(order, customer);

function priceOrder(order: Order, customer: Customer): Money {
  const discountRate = customer.isVip ? 0.1 : 0;
  return order.subtotal.multiply(1 - discountRate);
}
```

ثبت outputs باختبارات VIP/non-VIP، انقل الحساب، ثم احذف parameter. المكسب source of truth واحدة. trade-off function بقت تعتمد على Customer أكتر.

مثال سيئ: إزالة `exchangeRate` وجعل الدالة تنادي network service بنفسها؛ ده hidden I/O ويصعّب reproducibility.

## NestJS وBefore vs After

خلي query pure من object موجود أو dependency ظاهرة. لو محتاج repository، application service تجيب data وتعدّيها غالبًا أو استخدم service dependency صريحة.

## تمرين

هل تشيل `now` من `isExpired(token, now)` وتستخدم `new Date()` داخليًا؟

## Solution

غالبًا لأ؛ `now` dependency زمنية مهمة تجعل الاختبار deterministic. ممكن تمرر `Clock`، لكن ما تخبيش الوقت global.

## الخلاصة

شيل parameter لما callee عنده مصدر موثوق ورخيص، مش لما ده يخفي dependency.

