# Topic 5 — مشاكل ومخاطر Refactoring

## المشاكل الشائعة

Refactoring ممكن يكسر hidden behavior، يعمل merge conflicts، يوسّع الـscope، أو يغيّر performance وترتيب side effects من غير قصد. Types مش بتكشف database contracts أو timing أو external consumers.

## Bad Code وتغيير خطر

```ts
async register(dto: RegisterDto) {
  const user = await this.users.insert(dto);
  await this.mail.sendWelcome(user.email);
  await this.audit.write('USER_CREATED', user.id);
  return user;
}
```

اقتراح “تنضيف”: تشغيل mail وaudit بـ`Promise.all`. الشكل أقصر وأسرع، لكنه غيّر behavior: الاتنين بقوا concurrent، failure semantics اختلفت، والـaudit ممكن يحصل قبل email. ده optimization/behavior change، مش refactoring خالص.

## قبل ما تشوف الخطة

اكتب observable behavior في صورة timeline. لو `mail` فشلت، هل `audit` بتتنادى؟ ولو `audit` فشلت؟ هل `Promise.all` يحافظ على ده؟ اقترح safety net يناسب side effects، مش pure output فقط.

## مراجعة reasoning

- **صح لو:** اعتبرت ordering والpartial failure جزءًا من behavior.
- **ناقص لو:** ركزت على return value وتجاهلت external calls.
- **افتراض غلط:** إن concurrency “تحسين داخلي” لا يلاحظه أحد.
- **التصنيف:** اختلاط orchestration smell؛ غياب transaction/outbox ممكن يبقى design problem حسب reliability requirement.

## خطة آمنة

1. اكتب contract: ترتيب calls، نتيجة partial failure، والـreturn.
2. اعمل characterization tests بالـmocks أو integration test.
3. غيّر structure من غير تغيير الترتيب.
4. افصل أي performance change في قرار واختبارات مستقلة.

```ts
private async notifyAndAudit(user: User): Promise<void> {
  await this.mail.sendWelcome(user.email);
  await this.audit.write('USER_CREATED', user.id);
}

async register(dto: RegisterDto) {
  const user = await this.users.insert(dto);
  await this.notifyAndAudit(user);
  return user;
}
```

المكسب هنا اسم واضح وإمكانية نقل orchestration لاحقًا. الـtrade-off: method إضافية ومفيش حل لمشكلة transaction. موضوع outbox تغيير تصميم/اعتمادية أكبر، مش خطوة مجانية.

## تحليل الخطوة

استخراج `notifyAndAudit` غيّر مكان السطور فقط، وحافظ على `await` وترتيبها. اتحسن اسم المرحلة وإمكانية اختبار orchestration، مقابل method إضافية تخفي تفاصيل مهمة لو الاسم ضعيف. التحسين محدود وcontext-dependent؛ `Promise.all` أو Outbox قرارات behavior/architecture مستقلة.

## Before vs After

- السلوك والترتيب ثابتين.
- intent أوضح، لكن hidden failure contract ما زال محتاج توثيق.
- ما خلطناش concurrency improvement بالـrefactoring.

في NestJS راقب DI tokens، request scope، interceptors، decorators، وserialization. automated rename ممكن ينجح compile ويفشل metadata runtime.

## تمرين

اكتب 4 risks لنقل repository calls من service إلى domain object، وحدد safety net لكل risk.

## Solution

أمثلة: domain بقى مربوط بـI/O، transaction boundary اتغير، call count/N+1، وصعوبة serialization. الحماية: architecture check، integration tests، query count monitoring، وcontract tests.

## الخلاصة

Refactoring آمن يبدأ بتعريف behavior والمخاطر. أي تغيير performance أو ordering أو contract لازم يتعامل كتغيير behavior صريح.
