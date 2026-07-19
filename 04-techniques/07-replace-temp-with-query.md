# Topic 7 — Replace Temp with Query

## التقنية

حوّل local variable مشتقة إلى query function لما ده يسهّل extraction ويوحّد الحساب. لازم تتأكد إن إعادة الحساب رخيصة وإن القيمة مش snapshot مطلوب.

## Bad Code

```ts
function total(order: Order) {
  const base = order.items.reduce((sum, item) => sum + item.price * item.qty, 0);
  if (base > 1000) return base * 0.9;
  return base;
}
```

## قبل الحل

هل temp تمثل snapshot ولا calculation قابلة للإعادة؟ احسب تكلفة استدعائها مرتين، وفكر لو `order.items` mutable. هل الهدف حذف variable ولا كشف concept؟

## Senior Review

- **صح:** استخرجت query لكن احتفظت بالنتيجة لو الاستخدام متكرر/مكلف.
- **ناقص:** طبقت الاسم حرفيًا وحذفت كل temp حتى صار الحساب مرتين.
- **افتراض غلط:** method call أنظف من local variable دائمًا.
- **بتعالج:** Long Function وتسهّل Extract Method؛ قد تسبب Repeated Work أو stale/snapshot bugs.

## Final Code

```ts
function baseTotal(order: Order): number {
  return order.items.reduce((sum, item) => sum + item.price * item.qty, 0);
}

function total(order: Order) {
  const base = baseTotal(order);
  return base > 1000 ? base * 0.9 : base;
}
```

هنا احتفظنا temp علشان ما نحسبش مرتين، لكن الـquery بقت قابلة لإعادة الاستخدام. نسخة تستدعي `baseTotal` مرتين أنقى شكليًا وأسوأ أداء. اختبر boundary 1000 و1000.01.

## Jest Safety Net

```ts
it.each([
  [1000, 1000],
  [1001, 900.9],
])('preserves discount boundary', (base, expected) => {
  expect(total(orderWithSingleItem(base))).toBeCloseTo(expected);
});

it('calculates item prices once per call', () => {
  const price = jest.fn().mockReturnValue(1001);
  total(orderWithPriceGetter(price));
  expect(price).toHaveBeenCalledTimes(1);
});
```

الاختبار الثاني مطلوب فقط لو single evaluation جزء مهم/مكلف؛ غير كده يبقى implementation coupling.

## تحليل الخطوات

Extract `baseTotal` سمّى calculation وفصلها، وهو مكسب اختبار/إعادة استخدام. الاحتفاظ بـ`base` حفظ single evaluation؛ الاسم الأصلي للتقنية مش قانون. التحسين context-dependent لو calculation بسيطة لمرة واحدة؛ وقتها extraction قد تكون noise.

الـtrade-off function إضافية. لو items mutable أثناء التنفيذ، query المتكررة ممكن ترجع قيم مختلفة؛ snapshot أو immutability مهمين.

## NestJS وBefore vs After

متستبدلش temp بنتيجة repository query تتكرر؛ ده يعمل N+1. التقنية غالبًا للـpure calculations.

## تمرين

استخرج `taxableSubtotal` من invoice calculation من غير تكرار expensive calculation.

## Solution

اعمل pure `calculateTaxableSubtotal(items)`، نادها مرة واحفظ الناتج لو مستخدم أكتر من مرة. الاسم query، مش شرط تلغي كل temp.

## الخلاصة

الهدف فصل المعرفة، مش منع variables. راقب التكلفة والـsnapshot semantics.
