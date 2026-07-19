# Solution — Kata 2: Notification Dispatcher

عرّف discriminated union للrecipients، وStrategy بسيطة function-based، وخلي retry في مكان واحد.

```ts
type Recipient =
  | { id: string; channel: 'EMAIL'; address: string }
  | { id: string; channel: 'SMS'; phone: string }
  | { id: string; channel: 'PUSH'; deviceToken: string };

type Notification = { subject?: string; body: string; recipients: Recipient[] };

private sendTo(recipient: Recipient, n: Notification): Promise<void> {
  switch (recipient.channel) {
    case 'EMAIL':
      if (!recipient.address) throw new Error('INVALID_EMAIL_RECIPIENT');
      return this.email.send(recipient.address, n.subject, n.body);
    case 'SMS':
      if (!recipient.phone) throw new Error('INVALID_SMS_RECIPIENT');
      return this.sms.send(recipient.phone, n.body.substring(0, 160));
    case 'PUSH':
      if (!recipient.deviceToken) throw new Error('INVALID_PUSH_RECIPIENT');
      return this.push.send(recipient.deviceToken, n.body);
    default:
      throw new Error('UNKNOWN_CHANNEL');
  }
}

private isTransient(error: unknown): boolean {
  const code = (error as { code?: string }).code;
  return code === 'ETIMEDOUT' || code === 'ECONNRESET';
}

private async deliver(recipient: Recipient, n: Notification): Promise<void> {
  let tries = 0;
  while (tries < 3) {
    try {
      tries += 1;
      await this.sendTo(recipient, n);
      await this.audit.write({ recipient: recipient.id, status: 'SENT', tries });
      return;
    } catch (error) {
      if (this.isTransient(error) && tries < 3) continue;
      await this.audit.write({ recipient: recipient.id, status: 'FAILED', tries });
      throw error;
    }
  }
}

async dispatch(notification: Notification): Promise<void> {
  for (const recipient of notification.recipients) {
    await this.deliver(recipient, notification);
  }
}
```

classes لكل channel اختيار مقبول لو لكل قناة dependencies/rules بتزيد؛ هنا switch واحدة isolated أبسط. ما استخدمناش `Promise.all` لأنه يغيّر الترتيب وfail-fast.

