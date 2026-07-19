# Topic 1 — Extract Method

## التقنية وليه

بننقل جزء مترابط لدالة اسمها يشرح النية. بتساعد Long Function وDuplicated Code، لكن extraction سيئة لو الاسم مبهم أو parameters كتير.

## Bad Code واختبار الأمان

```ts
async approve(request: Request, actorId: string) {
  if (request.status !== 'PENDING') throw new Error('INVALID_STATUS');
  request.status = 'APPROVED';
  await this.repo.save(request);
  await this.audit.write('APPROVED', request.id, actorId);
}
```

```ts
it('saves before writing audit', async () => {
  await service.approve(pending, 'u1');
  expect(repo.save).toHaveBeenCalledWith(expect.objectContaining({ status: 'APPROVED' }));
  expect(audit.write).toHaveBeenCalledWith('APPROVED', pending.id, 'u1');
});
```

## الخطوات والـFinal Code

استخرج validation الأول، شغّل tests، ثم audit command:

```ts
private ensurePending(request: Request): void {
  if (request.status !== 'PENDING') throw new Error('INVALID_STATUS');
}

private recordApproval(requestId: string, actorId: string) {
  return this.audit.write('APPROVED', requestId, actorId);
}

async approve(request: Request, actorId: string) {
  this.ensurePending(request);
  request.status = 'APPROVED';
  await this.repo.save(request);
  await this.recordApproval(request.id, actorId);
}
```

تحسن مستوى القراءة؛ trade-off قفزتين إضافيتين. ترتيب side effects ثابت. لو method المستخرجة سطر واحد واسمها لا يضيف معنى، سيبها inline.

## NestJS وBefore vs After

service بقت تحكي workflow، والتفاصيل متجمعة. private methods مش لازم تختبرها مباشرة؛ اختبر public behavior.

## تمرين

استخرج validation وحساب subject من `sendPasswordReset` مع الحفاظ على call order.

## Solution

`ensureUserCanReset(user)` pure و`passwordResetSubject(locale)` pure؛ خلي token creation وmailer في orchestration. ما تستخرجش `callMailer` لمجرد إخفاء سطر.

## الخلاصة

استخرج concept له اسم، خطوة صغيرة كل مرة، واختبر behavior العام.

