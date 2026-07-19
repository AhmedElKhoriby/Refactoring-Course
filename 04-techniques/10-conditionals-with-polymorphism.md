# Topic 10 — Replace Conditionals with Polymorphism

## التقنية

لما نفس type-based conditional يتكرر وسلوك الأنواع مستقل، strategies/polymorphism تجمع كل variant. switch واحدة صغيرة ممكن تكون أوضح وأرخص.

## Bad Code

```ts
function renewalFee(contract: Contract) {
  if (contract.type === 'MONTHLY') return contract.amount * 0.05;
  if (contract.type === 'ANNUAL') return contract.amount * 0.02;
  return 0;
}

function noticeDays(contract: Contract) {
  if (contract.type === 'MONTHLY') return 7;
  if (contract.type === 'ANNUAL') return 30;
  return 0;
}
```

## قبل الحل

عدّ كام conditional تتكرر على نفس `type`، وهل كل variant له rules بتكبر بشكل مستقل. قارن switch exhaustive واحدة بـclasses/providers. إيه أبسط design يتحمل requirement المتوقعة، مش المتخيلة؟

## Senior Review

- **صح:** بررت polymorphism بتكرار variation ومحاور التغيير.
- **ناقص:** أنشأت classes وfactory وDI لكل حالتين صغيرتين بلا dependencies.
- **افتراض غلط:** Open/Closed Principle يمنع تعديل switch أو إن كل `if` smell.
- **بتعالج:** Repeated Switches وPrimitive Obsession/Type Code، وقد تنتج Parallel Hierarchies لو أفرطنا.

## خطوات والـFinal Code

اختبر كل type، قدّم interface، انقل variant واحد كل مرة:

```ts
interface RenewalPolicy {
  fee(amount: number): number;
  noticeDays(): number;
}

class MonthlyPolicy implements RenewalPolicy {
  fee(amount: number) { return amount * 0.05; }
  noticeDays() { return 7; }
}

class AnnualPolicy implements RenewalPolicy {
  fee(amount: number) { return amount * 0.02; }
  noticeDays() { return 30; }
}
```

factory واحدة تختار policy. المكسب كل نوع متجمع وإضافة variant ما تعدلش functions كتير. trade-off classes/factory/DI أكتر. لو conditional واحدة بثلاث حالات ثابتة، خليك في switch exhaustive.

## Jest Safety Net

```ts
it.each([
  ['MONTHLY', 10000, 500, 7],
  ['ANNUAL', 10000, 200, 30],
])('preserves %s policy', (type, amount, fee, days) => {
  const policy = policyFor(type as ContractType);
  expect(policy.fee(amount)).toBe(fee);
  expect(policy.noticeDays()).toBe(days);
});
```

Table-driven test تنفع قبل وبعد النقل؛ متختبرش class names أو factory internals.

## تحليل الخطوات

Interface عرّفت variation contract، ثم نقل كل نوع جمع سلوكه. إضافة نوع بقت localized، مقابل navigation وinstantiation أكبر. ده context-dependent: المثال فيه conditionalين متكررين فيبرر policy؛ object literals قد تكون أبسط من classes لو مفيش state/dependencies.

## NestJS وBefore vs After

مش لازم كل policy provider منفصل؛ plain objects كفاية لو مفيش dependencies. DI dynamic modules هنا ممكن over-engineering.

## تمرين

قرر هل email/SMS/push formatting يحتاج strategies، واكتب criterion.

## Solution

لو formatting وvalidation والlimits مختلفين ومتزايدين، strategy مناسبة. لو الفرق subject موجود/غير موجود فقط، conditional واضحة أفضل.

## الخلاصة

استخدم polymorphism لتجميع variation متكرر وحقيقي، مش للهروب من أي `if`.
