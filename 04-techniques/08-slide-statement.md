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

## Before vs After وفي NestJS

Interceptors وtransactions تخلي حركة statement تغيّر السياق حتى لو القيم نفسها. راقب await boundaries.

## تمرين

حرّك validation قريب من input في function فيها audit وDB write، وحدد statement مينفعش تتحرك.

## Solution

pure validation تتحرك قبل writes. audit الممثل للمحاولة أو النجاح مكانه يعتمد على contract؛ ما تفترضش إنه قابل للحركة.

## الخلاصة

Slide Statement refactoring تحضيرية، لكن ترتيب الـside effects behavior لازم يتحفظ.

