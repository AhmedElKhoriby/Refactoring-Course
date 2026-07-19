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

## قبل الحل: شخّص بنفسك

قسّم السطور حسب مستوى abstraction. أنهي block له اسم business واضح؟ هل استخراج `saveRequest()` هيضيف معنى؟ اكتب behavior اللي لازم يفضل: errors، mutation، وترتيب save/audit.

## Senior Review

- **صح:** استخرجت validation/audit concepts، وحافظت على public behavior.
- **ناقص:** اختبرت private methods بدل contract، أو تجاهلت ordering.
- **افتراض غلط:** كل 3 سطور method؛ extraction من غير اسم مفيد تزيد indirection.
- **بتعالج غالبًا:** Long Function، Duplicated Code، وcomments بتشرح block. لا تعالج coupling وحدها.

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

## تحليل كل خطوة

| الخطوة | اتغير إيه/ليه | اتحسن إيه | السعر | الحكم |
|---|---|---|---|---|
| `ensurePending` | نقل guard باسم domain | orchestration أوضح واختبار الحالات من public API | قفزة إضافية | مبرر لو validation تتوسع |
| `recordApproval` | سمّى external side effect | audit intent ظاهر | wrapper لسطر | context-dependent |
| ثبات `await` | لم نغير behavior | safety | لا مكسب structure | واجب موضوعيًا |

## NestJS وBefore vs After

service بقت تحكي workflow، والتفاصيل متجمعة. private methods مش لازم تختبرها مباشرة؛ اختبر public behavior.

## تمرين

استخرج validation وحساب subject من `sendPasswordReset` مع الحفاظ على call order.

## Solution

`ensureUserCanReset(user)` pure و`passwordResetSubject(locale)` pure؛ خلي token creation وmailer في orchestration. ما تستخرجش `callMailer` لمجرد إخفاء سطر.

## الخلاصة

استخرج concept له اسم، خطوة صغيرة كل مرة، واختبر behavior العام.
