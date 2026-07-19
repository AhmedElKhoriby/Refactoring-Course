# Solution — Kata 3: Sales Report

```ts
interface DayTotal { day: string; gross: number; discount: number; net: number }
interface Report { days: DayTotal[]; gross: number; discount: number; net: number }

const zero = (): Omit<DayTotal, 'day'> => ({ gross: 0, discount: 0, net: 0 });

export function salesReport(sales: Sale[], timeZone: string): Report {
  const formatter = new Intl.DateTimeFormat('en-CA', {
    timeZone, year: 'numeric', month: '2-digit', day: '2-digit',
  });
  const byDay = new Map<string, DayTotal>();
  const totals = zero();

  for (const sale of sales) {
    if (sale.status === 'CANCELLED') continue;
    const day = formatter.format(sale.createdAt);
    const gross = sale.unitPriceMinor * sale.quantity;
    const discount = sale.discountMinor;
    const net = gross - discount;
    const current = byDay.get(day) ?? { day, ...zero() };
    current.gross += gross;
    current.discount += discount;
    current.net += net;
    byDay.set(day, current);
    totals.gross += gross;
    totals.discount += discount;
    totals.net += net;
  }

  return {
    days: [...byDay.values()].sort((a, b) => a.day.localeCompare(b.day)),
    ...totals,
  };
}
```

أنشأنا formatter مرة، فبقى invalid timezone يتكشف حتى مع input فاضي. استخدمنا loop واحدة لأنها aggregation واضحة وفعالة؛ pipeline متعددة مش أحسن تلقائيًا. راجع format المتوقع في environment لأن `Intl` locale output contract حساس.

