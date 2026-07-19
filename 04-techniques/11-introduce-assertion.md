# Topic 11 — Introduce Assertion

## التقنية

Assertion توثّق invariant المفروض المبرمج ضمنه بالفعل. Validation تتعامل مع input متوقع يكون غلط؛ خلطهم يطلع 500 بدل 400 أو يخبي bug.

## Bad Code

```ts
function settle(payment: Payment) {
  return payment.capturedAmount - payment.refundedAmount;
}
```

النظام يفترض refunded لا يتجاوز captured لكن الافتراض مخفي.

## قبل الحل

مين مصدر `Payment`؟ لو client input، هل ده validation error أم programmer invariant؟ فين أقرب نقطة نقدر نمنع state الغلط؟ وإزاي monitoring يفرق assertion failure عن 4xx عادي؟

## Senior Review

- **صح:** فرّقت invalid input عن impossible internal state.
- **ناقص:** أضفت `console.assert` ممكن production تتجاهله أو رجعت BadRequest لكل corruption.
- **افتراض غلط:** assertion بديل validation، أو مجرد documentation بلا runtime policy.
- **بتعالج:** Hidden Assumption وتساعد كشف Primitive Obsession/invalid states؛ الأفضل أحيانًا factory تمنعها.

## Final Code

```ts
function assertValidSettlement(payment: Payment): void {
  if (payment.refundedAmount > payment.capturedAmount) {
    throw new Error('INVARIANT_REFUND_EXCEEDS_CAPTURE');
  }
}

function settle(payment: Payment) {
  assertValidSettlement(payment);
  return payment.capturedAmount - payment.refundedAmount;
}
```

اختبر valid boundary وbroken invariant. المكسب failure قريب من السبب. trade-off runtime branch؛ قليل غالبًا. لو payload من client، اعمل validation برسالة مناسبة قبل domain، مش assertion فقط.

## Jest Safety Net

```ts
it('allows a full refund boundary', () => {
  expect(settle({ capturedAmount: 1000, refundedAmount: 1000 })).toBe(0);
});

it('exposes corrupted settlement state', () => {
  expect(() => settle({ capturedAmount: 1000, refundedAmount: 1001 }))
    .toThrow('INVARIANT_REFUND_EXCEEDS_CAPTURE');
});
```

اختبار الـerror هنا مقصود لأنه diagnostic contract داخلي؛ HTTP mapping يتختبر منفصلًا لو موجود.

## تحليل الخطوات

استخراج assertion سمّى invariant ووضع failure قرب الحساب. ده يحسن diagnosability مقابل branch/error جديد. الأفضل موضوعيًا منع الحالة عند construction لو ممكن؛ assertion تظل defense ضد legacy/data corruption. نوع exception والمعالجة سياق تشغيلي مهم.

## Before vs After وفي NestJS

Assertion error لازم monitoring يمسكها كbug، وماتتحولش تلقائيًا لـBadRequest. استخدم exception filters بحذر.

## تمرين

أضف assertion إن approved request لازم لها approverId، وحدد فين validation الخارجية.

## Solution

factory/transition `approve(actorId)` تمنع state غير صالح؛ assertion عند serialization أو processing تكشف legacy corruption. DTO validation ترفض actorId ناقص لو client مسئول عنه.

## الخلاصة

Assertion تكشف assumption مكسورة؛ validation تشرح input غير صالح. الاتنين مش بدائل لبعض.
