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

الـtrade-off function إضافية. لو items mutable أثناء التنفيذ، query المتكررة ممكن ترجع قيم مختلفة؛ snapshot أو immutability مهمين.

## NestJS وBefore vs After

متستبدلش temp بنتيجة repository query تتكرر؛ ده يعمل N+1. التقنية غالبًا للـpure calculations.

## تمرين

استخرج `taxableSubtotal` من invoice calculation من غير تكرار expensive calculation.

## Solution

اعمل pure `calculateTaxableSubtotal(items)`، نادها مرة واحفظ الناتج لو مستخدم أكتر من مرة. الاسم query، مش شرط تلغي كل temp.

## الخلاصة

الهدف فصل المعرفة، مش منع variables. راقب التكلفة والـsnapshot semantics.

