# Topic 1 — ليه بنكتب Tests؟

## الفكرة

في الـRefactoring، الـtest دليل إن behavior المهم ثابت بينما structure بتتغير. كمان هي executable documentation وتكشف assumptions. الهدف مش coverage عالي؛ الهدف ثقة مناسبة في العقود عالية القيمة.

## Legacy Code

```ts
function approvalResult(request: Request): Result {
  if (request.status !== 'PENDING') return { allowed: false, reason: 'STATUS' };
  if (request.amount > request.approverLimit) return { allowed: false, reason: 'LIMIT' };
  return { allowed: true };
}
```

قبل تقسيم الدالة، اكتب Characterization Tests للسلوك الفعلي:

```ts
describe('approvalResult', () => {
  it('rejects non-pending before checking limit', () => {
    expect(approvalResult({ status: 'DONE', amount: 200, approverLimit: 100 }))
      .toEqual({ allowed: false, reason: 'STATUS' });
  });

  it('allows amount equal to limit', () => {
    expect(approvalResult({ status: 'PENDING', amount: 100, approverLimit: 100 }))
      .toEqual({ allowed: true });
  });
});
```

الـboundary والـprecedence أهم من line coverage. بعد refactoring لـguard clauses، نفس tests تفضل خضرا.

## Before vs After وفي NestJS

من غير tests، أي output مختلف محتاج تحقيق يدوي. معاها feedback سريع. لكن test غلط ممكن تثبّت bug؛ سمّي characterization بوضوح وراجع expected behavior مع product/domain.

في NestJS اختبر domain pure بسرعة، integration للrepository وserialization، وe2e لرحلة حرجة. مش لازم كل service تتبني بـTestingModule لو plain constructor كفاية.

## تمرين

اختار 4 حالات تحفظ behavior لدالة discount عند thresholds 0 و1000 وVIP.

## Solution

أقل من threshold، مساوي threshold، أعلى منه، وVIP عند boundary؛ أضف invalid negative لو العقد يحددها. ركز على boundaries والفروع مش كل رقم.

## الخلاصة

الـtests شبكة أمان ومصدر فهم. اختبر العقود والحدود والمخاطر، مش implementation lines.

