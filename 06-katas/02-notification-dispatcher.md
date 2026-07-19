# Kata 2 — Notification Dispatcher

المستوى: متوسط  
الوقت المقترح: 75–100 دقيقة

## Requirements

- القنوات: `EMAIL`, `SMS`, `PUSH`.
- EMAIL تحتاج address وsubject؛ SMS تحتاج phone وحد أقصى 160 character؛ PUSH تحتاج deviceToken.
- transient error يتعمله retry مرتين إضافيتين، permanent error لا.
- كل محاولة ناجحة أو فاشلة تتسجل في audit.
- ترتيب recipients لازم يفضل زي input.
- public `dispatch(notification)` لا تتغير.

## Legacy Code

```ts
export class NotificationDispatcher {
  constructor(private email: any, private sms: any, private push: any, private audit: any) {}

  async dispatch(n: any): Promise<void> {
    for (const r of n.recipients) {
      let tries = 0;
      while (tries < 3) {
        try {
          tries++;
          if (r.channel === 'EMAIL') {
            if (!r.address) throw new Error('INVALID_EMAIL_RECIPIENT');
            await this.email.send(r.address, n.subject, n.body);
          } else if (r.channel === 'SMS') {
            if (!r.phone) throw new Error('INVALID_SMS_RECIPIENT');
            await this.sms.send(r.phone, n.body.substring(0, 160));
          } else if (r.channel === 'PUSH') {
            if (!r.deviceToken) throw new Error('INVALID_PUSH_RECIPIENT');
            await this.push.send(r.deviceToken, n.body);
          } else throw new Error('UNKNOWN_CHANNEL');
          await this.audit.write({ recipient: r.id, status: 'SENT', tries });
          break;
        } catch (error: any) {
          const transient = error.code === 'ETIMEDOUT' || error.code === 'ECONNRESET';
          if (!transient || tries === 3) {
            await this.audit.write({ recipient: r.id, status: 'FAILED', tries });
            throw error;
          }
        }
      }
    }
  }
}
```

## Existing Tests

```ts
it('truncates SMS and audits success', async () => {
  const sms = { send: jest.fn().mockResolvedValue(undefined) };
  const audit = { write: jest.fn().mockResolvedValue(undefined) };
  const d = new NotificationDispatcher({}, sms, {}, audit);
  await d.dispatch({ body: 'x'.repeat(200), recipients: [{ id: 'r1', channel: 'SMS', phone: '010' }] });
  expect(sms.send).toHaveBeenCalledWith('010', 'x'.repeat(160));
  expect(audit.write).toHaveBeenCalledWith({ recipient: 'r1', status: 'SENT', tries: 1 });
});

it('retries transient failure twice', async () => {
  const timeout = Object.assign(new Error('timeout'), { code: 'ETIMEDOUT' });
  const email = { send: jest.fn().mockRejectedValueOnce(timeout).mockRejectedValueOnce(timeout).mockResolvedValue(undefined) };
  const audit = { write: jest.fn().mockResolvedValue(undefined) };
  const d = new NotificationDispatcher(email, {}, {}, audit);
  await d.dispatch({ subject: 'S', body: 'B', recipients: [{ id: 'r1', channel: 'EMAIL', address: 'a@b.com' }] });
  expect(email.send).toHaveBeenCalledTimes(3);
  expect(audit.write).toHaveBeenLastCalledWith({ recipient: 'r1', status: 'SENT', tries: 3 });
});

it('does not retry permanent errors', async () => {
  const push = { send: jest.fn().mockRejectedValue(new Error('denied')) };
  const audit = { write: jest.fn().mockResolvedValue(undefined) };
  const d = new NotificationDispatcher({}, {}, push, audit);
  await expect(d.dispatch({ body: 'B', recipients: [{ id: 'r1', channel: 'PUSH', deviceToken: 't' }] })).rejects.toThrow('denied');
  expect(push.send).toHaveBeenCalledTimes(1);
  expect(audit.write).toHaveBeenCalledWith({ recipient: 'r1', status: 'FAILED', tries: 1 });
});
```

## Constraints والمهمة

- حافظ على sequential processing وfail-fast الحاليين.
- متضيفش queue أو parallelism؛ دول behavior changes.
- استبدل `any` بأنواع مناسبة قدر الإمكان.
- حسّن قابلية تغيير قواعد قناة واحدة من غير regression في القنوات التانية، من غير فرض شكل تصميم معين.
- أضف tests لـunknown channel وrecipient validation.

## تسليمك

ابعت الكود والtests وPR description تشرح فيها المخاطر والقرارات والحلول اللي رفضتها. المراجعة حسب [PR Review Rubric](./PR_REVIEW_RUBRIC.md).

الحل في [solutions/02-notification-dispatcher-solution.md](./solutions/02-notification-dispatcher-solution.md).
