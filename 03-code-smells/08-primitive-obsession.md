# Topic 8 — Primitive Obsession

## الفكرة

لما `string` أو `number` يشيل domain rules مهمة، القيم غير الصالحة تنتشر والوحدات تتلخبط. مش كل string محتاجة class؛ استخرج type لما فيه validation أو behavior أو خطر تبديل.

## Bad Code

```ts
function transfer(from: string, to: string, amount: number, currency: string) {
  // amount ممكن سالب، currency أي نص، والوحدة مش واضحة
}
```

## دورك قبل الإجابة

اذكر invalid states الممكنة: negative amount، non-integer minor، currency mismatch، تبديل account ids. أنهيها تستحق runtime object وأنهيها يكفيها branded type أو boundary validation؟

## Senior Review

- **صح:** ربطت type جديد بـinvariant/behavior حقيقي.
- **ناقص:** غلفت كل string في class من غير مكسب.
- **افتراض غلط:** TypeScript type وحده يحمي runtime JSON، أو class وحدها تمنع ORM hydration غير الصالح.
- **روائح مرتبطة:** Long Parameter List وData Clumps؛ Money value تقلل Duplicated Validation.

## الخطوات والـFinal Code

```ts
class Money {
  private constructor(readonly minor: number, readonly currency: Currency) {}

  static ofMinor(minor: number, currency: Currency) {
    if (!Number.isInteger(minor) || minor < 0) throw new Error('INVALID_MONEY');
    return new Money(minor, currency);
  }

  add(other: Money): Money {
    if (other.currency !== this.currency) throw new Error('CURRENCY_MISMATCH');
    return Money.ofMinor(this.minor + other.minor, this.currency);
  }
}

function transfer(from: AccountId, to: AccountId, amount: Money) { /* ... */ }
```

invariants بقت مركزية والوحدة minor واضحة. trade-off mapping/serialization وobjects أكتر. Email بسيط عند boundary ممكن branded type + validator يكفي.

## تحليل الخطوات

Factory أقفلت invalid Money، و`add` وضعت currency rule قرب البيانات؛ مكسب correctness موضوعي. private constructor يزيد mapping complexity، و`AccountId` branded type أخف من class لأن behavior غير موجود. مستوى modeling سياقي حسب تكرار الأخطاء وأهمية المجال.

## Before vs After وفي NestJS

DTO يحول JSON إلى domain value بعد validation؛ متخليش ORM/framework constructors تكسر invariants. Swagger schema تفضل primitives على wire.

## تمرين

صمّم `DateRange` يمنع end قبل start ويدعم `contains(date)`.

## Solution

constructor/factory يتحقق `end >= start`، properties readonly، و`contains` تستخدم inclusive أو exclusive حسب contract موثق. اختبر الحدود.

## الخلاصة

استبدل primitive لما النوع الجديد يقفل invalid states أو يجمع behavior حقيقي، مش لمجرد التغليف.
