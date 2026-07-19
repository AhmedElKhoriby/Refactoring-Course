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

## Before vs After وفي NestJS

استخدم TestingModule لو محتاج framework wiring/guards/interceptors. للـservice العادية، instantiate dependencies يدويًا أسرع وأوضح. mocks الكتير إشارة coupling مش بطولة testing.

## تمرين

اختبر retry: ينجح في المحاولة الثالثة، ولا ينتظر وقت حقيقي.

## Solution

mock operation يرفض مرتين ثم ينجح، استخدم fake timers و`advanceTimersByTimeAsync`، assert 3 calls والنتيجة. اختبر non-retryable error بمحاولة واحدة.

## الخلاصة

اختار capability تخدم دليل محدد. Framework مش هدف في حد ذاته.

