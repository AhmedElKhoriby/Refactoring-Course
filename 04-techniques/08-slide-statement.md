# Topic 8 — Slide Statement

## التقنية

حرّك statements جنب الكود المرتبط بيها علشان تكشف مجموعة قابلة للاستخراج. الحركة آمنة بس لو dependencies وترتيب side effects يسمحوا.

## Bad Code

```ts
const user = await repo.find(id);
const startedAt = clock.now();
if (!user) throw new Error('NOT_FOUND');
const subject = `Welcome ${user.name}`;
metrics.increment('welcome_attempt');
await mail.send(user.email, subject);
logger.info({ id, startedAt });
```

## قبل الحل

ارسم data dependencies وside-effect order. هل metric بتقيس attempt ولا success؟ هل `startedAt` لازم قبل DB lookup؟ حدد statements الآمنة للحركة واللي محتاجة requirement.

## Senior Review

- **صح:** حافظت على semantics، مش بس grouping بصري.
- **ناقص:** حركت `metrics` بعد send وغيّرت failure behavior.
- **افتراض غلط:** statements المستقلة بالمتغيرات مستقلة سلوكيًا؛ timing/observability ممكن يربطهم.
- **بتعالج:** تمهّد لـExtract Method وSplit Phase، لكنها لا تحل design problem وحدها.

## الخطوات والـFinal Code

ما نحركش `metrics` بعد send لو metric بتحسب المحاولة حتى عند الفشل. نقدر نقرب validation من load ونقرب message من send:

```ts
const startedAt = clock.now();
const user = await repo.find(id);
if (!user) throw new Error('NOT_FOUND');

metrics.increment('welcome_attempt');
const subject = `Welcome ${user.name}`;
await mail.send(user.email, subject);
logger.info({ id, startedAt });
```

النتيجة بتمهّد لاستخراج send block. اختبر order بـmock invocationCallOrder لو الترتيب contract مهم. trade-off إن grouping بصري، مفيش abstraction جديدة بعد.

## Jest Safety Net

```ts
it('records the attempt before sending', async () => {
  await service.sendWelcome('u1');
  expect(metrics.increment).toHaveBeenCalledWith('welcome_attempt');
  expect(metrics.increment.mock.invocationCallOrder[0])
    .toBeLessThan(mail.send.mock.invocationCallOrder[0]);
});

it('does not log completion when sending fails', async () => {
  mail.send.mockRejectedValue(new Error('DOWN'));
  await expect(service.sendWelcome('u1')).rejects.toThrow('DOWN');
  expect(logger.info).not.toHaveBeenCalled();
});
```

دي behavior-sensitive tests؛ ترتيب subject variable نفسه مش محتاج assertion.

## تحليل الخطوات

نقل `startedAt` قبل lookup حافظ measurement الأصلية، وتقريب subject من send كشف block متماسك. عدم تحريك metric قرار behavior. grouping اتحسن من غير indirection، لكن مفيش مكسب كبير لو مش هنعمل extraction لاحقًا؛ الحكم سياقي.

## Before vs After وفي NestJS

Interceptors وtransactions تخلي حركة statement تغيّر السياق حتى لو القيم نفسها. راقب await boundaries.

## تمرين

حرّك validation قريب من input في function فيها audit وDB write، وحدد statement مينفعش تتحرك.

## Solution

pure validation تتحرك قبل writes. audit الممثل للمحاولة أو النجاح مكانه يعتمد على contract؛ ما تفترضش إنه قابل للحركة.

## الخلاصة

Slide Statement refactoring تحضيرية، لكن ترتيب الـside effects behavior لازم يتحفظ.
