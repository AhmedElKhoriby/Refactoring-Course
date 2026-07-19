# Mixed Challenge 2 — Approval Report

## السيناريو

```ts
export function report(rows: any[], role: string, dept: string) {
  const x: any[] = [];
  let t = 0;
  for (const r of rows) {
    if (r.s === 'P' && (role === 'A' || role === 'M' && r.d === dept)) {
      const v = r.p * r.q - r.disc;
      t += v;
      x.push({ n: r.n, v });
    }
  }
  return { x, t };
}
```

## Existing Tests

```ts
it('includes manager department pending rows', () => {
  expect(report([{ s: 'P', d: 'd1', p: 100, q: 2, disc: 10, n: 'A' }], 'M', 'd1'))
    .toEqual({ x: [{ n: 'A', v: 190 }], t: 190 });
});

it('excludes another department for manager', () => {
  expect(report([{ s: 'P', d: 'd2', p: 100, q: 1, disc: 0, n: 'A' }], 'M', 'd1'))
    .toEqual({ x: [], t: 0 });
});
```

## مهمتك

حلل الروائح المرتبطة ببعض، ثم حسّن الكود على checkpoints خضرا. لا تفترض إن تحويل loop لـpipeline هدف. أضف tests للـadmin ولـoperator precedence ولـempty input، وقارن performance/readability لو rows ضخمة.

## Solution — بعد المحاولة

ابدأ بالأسماء/types، ثم سمّي eligibility وnet calculation كـpure functions لو ده يحسن اللغة. loop واحدة واضحة مع accumulator typed حل محترم؛ pipeline حل محترم لبيانات صغيرة. ما تعملش polymorphic roles لموضع واحد. لاحظ ارتباط Mysterious Name وLong Function وPrimitive Obsession وLoops من غير افتراض إنهم أربع إصلاحات منفصلة.

