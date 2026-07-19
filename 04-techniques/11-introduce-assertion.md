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

## Before vs After وفي NestJS

Assertion error لازم monitoring يمسكها كbug، وماتتحولش تلقائيًا لـBadRequest. استخدم exception filters بحذر.

## تمرين

أضف assertion إن approved request لازم لها approverId، وحدد فين validation الخارجية.

## Solution

factory/transition `approve(actorId)` تمنع state غير صالح؛ assertion عند serialization أو processing تكشف legacy corruption. DTO validation ترفض actorId ناقص لو client مسئول عنه.

## الخلاصة

Assertion تكشف assumption مكسورة؛ validation تشرح input غير صالح. الاتنين مش بدائل لبعض.

