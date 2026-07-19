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

## NestJS وBefore vs After

مش لازم كل policy provider منفصل؛ plain objects كفاية لو مفيش dependencies. DI dynamic modules هنا ممكن over-engineering.

## تمرين

قرر هل email/SMS/push formatting يحتاج strategies، واكتب criterion.

## Solution

لو formatting وvalidation والlimits مختلفين ومتزايدين، strategy مناسبة. لو الفرق subject موجود/غير موجود فقط، conditional واضحة أفضل.

## الخلاصة

استخدم polymorphism لتجميع variation متكرر وحقيقي، مش للهروب من أي `if`.

