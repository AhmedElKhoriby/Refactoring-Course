# Topic 3 — Introduce Parameter Object

## التقنية

لما parameters بتظهر مع بعض ولها مفهوم واحد، اجمعها في object. ده يقلل Long Parameter List ويفتح مكان validation/behavior، لكن ممكن يخبي dependencies.

## Bad Code

```ts
findReports(start: Date, end: Date, status?: Status, ownerId?: string) { /* ... */ }
```

## الاختبار والخطوات

```ts
it('uses inclusive report period', async () => {
  await repo.findReports(new Date('2026-01-01'), new Date('2026-01-31'), 'PAID');
  expect(db.report.findMany).toHaveBeenCalledWith(expect.objectContaining({ /* same query */ }));
});
```

ضيف overload/دالة جديدة، انقل callers، ثم احذف القديمة:

```ts
interface ReportFilters {
  period: { start: Date; end: Date };
  status?: Status;
  ownerId?: string;
}

findReports(filters: ReportFilters) { /* نفس query semantics */ }
```

المكسب call واضح وإضافة filter أسهل. trade-off object ممكن تكبر؛ `actorId` أو transaction ما ينضموش لمجرد تقليل العدد.

## Before vs After وفي NestJS

Controller DTO يعمل mapping لـdomain `ReportFilters`. ما تمررش decorated DTO لكل layers تلقائيًا.

## تمرين

حوّل `createContract(name,start,end,amount,currency)` لـparameter object وحدد invariant مناسب.

## Solution

`ContractDraft { name, period: DateRange, value: Money }`. لو ده قفزة كبيرة، ابدأ interface مسطحة وبعد tests قدم Value Objects تدريجيًا.

## الخلاصة

اجمع concept مش مجرد arguments، وهاجر العقد تدريجيًا لو callers كتير.

