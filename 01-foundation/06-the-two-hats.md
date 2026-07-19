# Topic 6 — The Two Hats

## الفكرة

وأنت لابس قبعة `Refactoring`، تغيّر structure والtests تفضل خضرا. وأنت لابس قبعة `Feature`، تغيّر behavior وتضيف test جديد. بتبدّل بينهم كتير، لكن ما تخلطهمش في خطوة واحدة.

## Bad Change

```ts
async notify(user: User) {
  if (user.email) await this.mail.send(user.email, 'Welcome');
  // اتضافت feature واتغير تصميم الإيميل في نفس الوقت
  if (user.phone) await this.sms.send(user.phone, renderWelcome(user));
}
```

لو test فشل، السبب SMS الجديدة ولا `renderWelcome` اللي غيّرت نص email؟

## الخطوات

1. قبعة Refactoring: استخرج الرسالة الحالية مع الحفاظ الحرفي على النص.
2. شغّل tests.
3. قبعة Feature: ضيف SMS واختبارات السلوك الجديد.

```ts
private welcomeMessage(): string {
  return 'Welcome';
}

async notify(user: User) {
  if (user.email) await this.mail.send(user.email, this.welcomeMessage());
}
```

ثم:

```ts
async notify(user: User) {
  const message = this.welcomeMessage();
  if (user.email) await this.mail.send(user.email, message);
  if (user.phone) await this.sms.send(user.phone, message);
}
```

الـtrade-off إن الخطوات أكتر، لكن كل diff مفهوم وقابل للرجوع. مش لازم commits منفصلة دائمًا، المهم التفكير والاختبار يفصلوا السببين.

في NestJS PR كبير، رتّب commits بحيث rename/extract قبل feature؛ ده يسهل review و`git bisect`.

## تمرين

عايز تضيف `REJECTED` status وفي نفس الوقت تنظف nested conditions. اكتب ترتيب 3 خطوات وحدد القبعة في كل خطوة.

## Solution

Characterization tests للقديم (Safety)، تسطيح القديم من غير status جديدة (Refactoring)، ثم إضافة REJECTED واختبارها (Feature). لو الإصلاح لازم يغيّر نتيجة قديمة، سمّه Bug Fix.

## الخلاصة

اسأل باستمرار: “أنا دلوقتي بحافظ على behavior ولا بغيّره؟” وضوح القبعة يقلل مساحة الشك.

