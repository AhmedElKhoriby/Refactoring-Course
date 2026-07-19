# Topic 2 — Extract Variable

## التقنية

بنسمّي أجزاء expression معقدة علشان تكشف الـbusiness rules وتقلل أخطاء precedence. بتفيد Mysterious Name والconditions المعقدة.

## Bad Code

```ts
const fee = amount * (user.vip && days < 30 ? 0.01 : country === 'EG' ? 0.03 : 0.05) + (urgent ? 100 : 0);
```

## قبل الحل

اكتب أسماء business لأجزاء expression من غير ما تغيّر ترتيب الحساب. هل `days < 30` معناها fast transfer فعلًا ولا assumption محتاج تأكيد؟ أنهي boundaries لازم تختبرها؟

## Senior Review

- **صح:** الأسماء شرحت intention وثبّت thresholds.
- **ناقص:** سميت variables `condition1/rate1` أو تجاهلت rounding/units.
- **افتراض غلط:** extraction دائمًا مجانية؛ getters أو functions ممكن تتنفذ في وقت/عدد مختلف.
- **بتعالج:** expressions معقدة وMysterious Name، وتهيئ لـExtract Method.

## Safety Test

```ts
it.each([
  [{ vip: true }, 10, 'EG', false, 10],
  [{ vip: false }, 40, 'EG', true, 130],
])('preserves fee rules', (user, days, country, urgent, expected) => {
  expect(calculateFee(1000, user, days, country, urgent)).toBe(expected);
});
```

## Final Code

```ts
const isVipFastTransfer = user.vip && days < 30;
const baseRate = isVipFastTransfer ? 0.01 : country === 'EG' ? 0.03 : 0.05;
const urgencyFee = urgent ? 100 : 0;
const fee = amount * baseRate + urgencyFee;
```

غيرنا أسماء وسيطة فقط؛ calculation count ثابت. trade-off scope فيه variables أكتر. لو property getters لها side effects، extraction ممكن تغيّر وقت القراءة لو نقلتها.

## تحليل الخطوات

`isVipFastTransfer` كشف معنى الشرط لكنه يعتمد على صحة vocabulary؛ `baseRate` وضح decision output؛ `urgencyFee` فصل جزء additive. القراءة تحسنت مقابل variables أكتر. التحسين موضوعي للتعبير الحالي المعقد، لكن أسماء خاطئة أسوأ من expression صريحة.

## Before vs After وفي NestJS

Before rule مدفونة. After الـreview يقدر يناقش `baseRate`. في billing services، استخدم Money بدل floats كتحسين مستقل.

## تمرين

قسّم شرط eligibility فيه role/status/limit لثلاث variables مسماة.

## Solution

`hasApproverRole`, `isRequestPending`, `isWithinApprovalLimit` ثم conjunction. اختبر كل سبب رفض مهم.

## الخلاصة

الاسم الوسيط المفيد يشرح “ليه”، مش يعيد صياغة syntax.
