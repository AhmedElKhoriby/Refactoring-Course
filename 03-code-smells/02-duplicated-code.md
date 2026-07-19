# Topic 2 — Duplicated Code

## الفكرة

التكرار مؤذٍ لما نفس المعرفة لازم تتغير مع بعض في أكتر من مكان. تشابه السطور مش كفاية؛ قواعد شكلها متشابه لكن لها أسباب تغيير مختلفة ما تتجمعش.

## Bad Code

```ts
function validateCreate(dto: CreateContractDto) {
  if (dto.endDate <= dto.startDate) throw new Error('INVALID_PERIOD');
  if (dto.amount <= 0) throw new Error('INVALID_AMOUNT');
}

function validateUpdate(dto: UpdateContractDto) {
  if (dto.endDate <= dto.startDate) throw new Error('INVALID_PERIOD');
  if (dto.amount <= 0) throw new Error('INVALID_AMOUNT');
  if (dto.status === 'SIGNED') throw new Error('LOCKED');
}
```

## الخطوات والـFinal Code

```ts
interface ContractTerms { startDate: Date; endDate: Date; amount: number }

function validateTerms(terms: ContractTerms): void {
  if (terms.endDate <= terms.startDate) throw new Error('INVALID_PERIOD');
  if (terms.amount <= 0) throw new Error('INVALID_AMOUNT');
}

function validateCreate(dto: CreateContractDto) { validateTerms(dto); }
function validateUpdate(dto: UpdateContractDto) {
  validateTerms(dto);
  if (dto.status === 'SIGNED') throw new Error('LOCKED');
}
```

استخرجنا المعرفة المشتركة فقط، وسيبنا update rule مكانها. trade-off dependency مشتركة: لو create وupdate rules هتتباعد قريب، extraction ممكن تعطلهم.

## Before vs After وفي NestJS

Before تعديل period في مكانين. After invariant في مكان واحد. في NestJS متكررش domain validation بين DTO decorators وservice من غير قصد: DTO يحمي shape، domain يحمي invariant.

## تمرين

في email وSMS فيه retry loop متشابه بس retryable errors مختلفة. استخرج الجزء المشترك من غير توحيد policy بالغلط.

## Solution

اعمل `retry(operation, isRetryable, maxAttempts)` ومرر predicate لكل قناة. لو semantics مختلفة جدًا، سيب duplication مؤقتًا.

## الخلاصة

اجمع المعرفة اللي بتتغير لنفس السبب، مش السطور اللي شكلها واحد.

