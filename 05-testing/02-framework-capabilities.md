# Topic 2 — Testing Framework Capabilities

## أدوات Jest المهمة

- `expect` للنتائج والأخطاء والـside effects.
- `jest.fn()` و`spyOn` لمراقبة boundaries، مش كل private call.
- `it.each` للجداول والbusiness rules.
- fake timers للوقت والـretry بحذر.
- lifecycle hooks للsetup النظيف.

## مثال Backend

```ts
it.each([
  ['ADMIN', 10_000, true],
  ['MANAGER', 500, true],
  ['MANAGER', 5_000, false],
])('evaluates %s approval', (role, amount, expected) => {
  expect(canApprove({ role, limit: 1000 } as User, amount)).toBe(expected);
});

it('sends once after save', async () => {
  repo.save = jest.fn().mockResolvedValue(savedUser);
  mail.send = jest.fn().mockResolvedValue(undefined);
  await service.register(dto);
  expect(repo.save).toHaveBeenCalledTimes(1);
  expect(mail.send).toHaveBeenCalledWith(savedUser.email, expect.any(String));
});
```

## قبل ما تشوف الاختيار

لكل assertion، سمّي capability المطلوبة: table test، mock boundary، fake clock، ولا integration test. هل محتاج Nest `TestingModule` فعلًا؟ إيه assertion لو شلتها test تفضل تحمي نفس behavior؟

## Senior Review

- **صح:** اخترت أبسط مستوى واستخدمت mocks عند external boundaries فقط.
- **ناقص:** عملت mock لكل internal collaborator أو assertions كتير بلا risk.
- **افتراض غلط:** استخدام features أكتر من Jest يعني test أحسن، أو `TestingModule` واجبة لأي Injectable.
- **روائح مرتبطة:** Mock Explosion غالبًا تكشف coupling؛ fake timers ممكن تخفي misuse للوقت لو cleanup ناقص.

## Bad Test

```ts
expect(service['buildMessage']).toHaveBeenCalled();
```

ده مربوط بـimplementation. الأفضل assert على الرسالة اللي خرجت للmailer لو هي behavior مهم.

للوقت:

```ts
jest.useFakeTimers().setSystemTime(new Date('2026-01-01T00:00:00Z'));
expect(issueToken().expiresAt).toEqual(new Date('2026-01-01T01:00:00Z'));
jest.useRealTimers();
```

## تحليل الأدوات والـtrade-offs

`it.each` يقلل duplication ويبرز rule table، لكنه يبقى مبهمًا لو row كبيرة. mocks تعزل I/O وتثبت calls المهمة، لكنها لا تثبت التكامل. fake timers تجعل الزمن deterministic، مقابل state global داخل Jest لازم يرجع. TestingModule يختبر wiring، لكنه أبطأ وأثقل من constructor test.

## Before vs After وفي NestJS

استخدم TestingModule لو محتاج framework wiring/guards/interceptors. للـservice العادية، instantiate dependencies يدويًا أسرع وأوضح. mocks الكتير إشارة coupling مش بطولة testing.

## تمرين

اختبر retry: ينجح في المحاولة الثالثة، ولا ينتظر وقت حقيقي.

## Solution

mock operation يرفض مرتين ثم ينجح، استخدم fake timers و`advanceTimersByTimeAsync`، assert 3 calls والنتيجة. اختبر non-retryable error بمحاولة واحدة.

## الخلاصة

اختار capability تخدم دليل محدد. Framework مش هدف في حد ذاته.
