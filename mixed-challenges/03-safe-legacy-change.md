# Mixed Challenge 3 — Safe Legacy Change

## السيناريو

عندك method مستخدمة في 18 module:

```ts
async send(to: string, body: string, urgent = false): Promise<boolean> {
  if (urgent) await this.provider.sendPriority(to, body);
  else await this.provider.send(to, body);
  await this.audit.write({ to, urgent });
  return true;
}
```

المطلوب عقد جديد يرجع provider message id ويقبل object فيها channel metadata. بعض consumers بيتنشروا بشكل مستقل.

## Existing Test

```ts
it('audits only after provider succeeds', async () => {
  await service.send('a@b.com', 'hello', true);
  expect(provider.sendPriority.mock.invocationCallOrder[0])
    .toBeLessThan(audit.write.mock.invocationCallOrder[0]);
});
```

## مهمتك

اكتب خطة rollout وrollback، العقود المؤقتة، tests المطلوبة، وobservability تثبت migration. فرّق بين refactoring، contract change، والfeature الجديدة. ما تفترضش إن كل consumers تتغير في PR واحدة.

## Solution — بعد المحاولة

أضف API جديدة بجانب القديمة، وخلي adapter يحافظ على boolean والـaudit order. انقل consumers على دفعات مع metric للقديم، وثبت provider id وmetadata بعقد الجديدة. امسح القديمة بعد release window بصفر استخدام. `Promise.all` أو تغيير audit timing خارج scope. أهم تقييم هنا safety والتدرج، مش جمال final interface فقط.

