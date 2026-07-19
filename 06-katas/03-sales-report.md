# Kata 3 — Sales Report

المستوى: متوسط  
الوقت المقترح: 90 دقيقة

## Requirements

- تجاهل المبيعات `CANCELLED`.
- خزّن المال بوحدة minor integer؛ ممنوع floating-point rounding جديد.
- حوّل `createdAt` لليوم في timezone المطلوب.
- اجمع `gross`, `discount`, و`net` لكل يوم، ثم total عام.
- رتب الأيام تصاعديًا.
- لو timezone غير صالح، نفس error اللي بترميه `Intl` لازم يطلع.

## Legacy Code

```ts
interface Sale {
  id: string;
  status: 'PAID' | 'REFUNDED' | 'CANCELLED';
  createdAt: Date;
  unitPriceMinor: number;
  quantity: number;
  discountMinor: number;
}

export function salesReport(sales: Sale[], timeZone: string) {
  const result: any = { days: [], gross: 0, discount: 0, net: 0 };
  const grouped: any = {};
  for (const sale of sales) {
    if (sale.status !== 'CANCELLED') {
      const day = new Intl.DateTimeFormat('en-CA', {
        timeZone, year: 'numeric', month: '2-digit', day: '2-digit',
      }).format(sale.createdAt);
      if (!grouped[day]) grouped[day] = { day, gross: 0, discount: 0, net: 0 };
      const gross = sale.unitPriceMinor * sale.quantity;
      grouped[day].gross += gross;
      grouped[day].discount += sale.discountMinor;
      grouped[day].net += gross - sale.discountMinor;
      result.gross += gross;
      result.discount += sale.discountMinor;
      result.net += gross - sale.discountMinor;
    }
  }
  for (const key of Object.keys(grouped).sort()) result.days.push(grouped[key]);
  return result;
}
```

## Existing Tests

```ts
it('groups by Cairo calendar day and ignores cancelled', () => {
  const sales: Sale[] = [
    { id: '1', status: 'PAID', createdAt: new Date('2026-01-01T22:30:00Z'), unitPriceMinor: 1000, quantity: 2, discountMinor: 100 },
    { id: '2', status: 'CANCELLED', createdAt: new Date('2026-01-02T10:00:00Z'), unitPriceMinor: 9000, quantity: 1, discountMinor: 0 },
  ];
  expect(salesReport(sales, 'Africa/Cairo')).toEqual({
    days: [{ day: '01/02/2026', gross: 2000, discount: 100, net: 1900 }],
    gross: 2000, discount: 100, net: 1900,
  });
});

it('returns zero totals for empty input', () => {
  expect(salesReport([], 'UTC')).toEqual({ days: [], gross: 0, discount: 0, net: 0 });
});

it('rejects invalid timezone', () => {
  expect(() => salesReport([], 'Not/AZone')).toThrow(RangeError);
});
```

ملاحظة مقصودة: آخر test هيفشل مع الكود القديم لأن formatter لا يُنشأ لو input فاضي. ده bug/contract clarification، مش Refactoring. ثبّت القرار كتغيير منفصل.

## Constraints والمهمة

- public signature وoutput shape ثابتين.
- استخدم أنواع بدل `any`.
- خلّي مراحل التقرير قابلة للفهم والاختبار من غير فرض تقسيم محدد.
- ما تعملش `Money` framework كامل؛ integers contract كفاية هنا.
- أضف tests لـrefund وday ordering وDST boundary مناسب.

## تسليمك

ابعت implementation والtests، واشرح أي behavior اكتشفت إنه مبهم قبل ما تغيّره. المراجعة حسب [PR Review Rubric](./PR_REVIEW_RUBRIC.md).

الحل في [solutions/03-sales-report-solution.md](./solutions/03-sales-report-solution.md).
