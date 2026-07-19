# Topic 3 — إمتى نعمل Refactoring؟

## الفكرة

أفضل توقيت غالبًا قبل أو أثناء تغيير حقيقي: لما تلاقي إن إضافة requirement بسيطة صعبة بسبب شكل الكود، اعمل `Preparatory Refactoring` يفتح الطريق، وبعدها ضيف الـfeature. كمان نعمله لما duplication يسبب bugs متكررة، أو لما فهمنا للدومين يتحسن.

## Bad Code: إضافة موافقة Legal

```ts
async approve(id: string, role: string) {
  const request = await this.repo.findById(id);
  if (role === 'MANAGER') request.managerApprovedAt = new Date();
  if (role === 'FINANCE') request.financeApprovedAt = new Date();
  await this.repo.save(request);
}
```

المطلوب الجديد: `LEGAL` متاحة للعقود الدولية فقط. إضافة `if` ثالثة ممكن تشتغل، لكن validation والتوقيت والـaudit هيبدأوا يتداخلوا.

## قبل ما تشوف الحل

هل تعمل design للـLEGAL قبل ما requirement تتأكد؟ لو مؤكدة، إيه السلوك القديم اللي تثبته الأول؟ افصل في اقتراحك بين خطوة Refactoring وخطوة Feature، وحدد إزاي تعرف test failure جاية من أنهي واحدة.

## مراجعة reasoning

- **صح لو:** اخترت تغيير صغير يسهّل الـLEGAL القريبة، وثبّت manager/finance قبلها.
- **ناقص لو:** ما ذكرتش error behavior أو timestamp consistency.
- **افتراض غلط:** إن إضافة Strategy لكل role واجبة لمجرد وجود ثالث role.
- **التصنيف:** صعوبة إضافة LEGAL `Design Friction`؛ الـifs الحالية smell، مش bad code مؤكد.

## الخطوات

1. قبل إضافة behavior جديد، ثبّت السلوك القديم باختبارات manager وfinance.
2. استخرج اختيار التحديث في دالة واضحة؛ دي خطوة structure فقط.
3. شغّل الاختبارات.
4. بعد كده ضيف Legal واختباراتها كـ feature منفصلة.

```ts
private markApproved(request: ApprovalRequest, role: ExistingRole, at: Date) {
  if (role === 'MANAGER') request.managerApprovedAt = at;
  else request.financeApprovedAt = at;
}

async approve(id: string, role: ExistingRole) {
  const request = await this.repo.findById(id);
  this.markApproved(request, role, new Date());
  await this.repo.save(request);
}
```

بعد ثبات الخطوة، نضيف `LEGAL` بقواعدها. فصل الخطوتين يخلي failure واضح: هل من النقل ولا من الـfeature؟ الـtrade-off إننا لمسنا كود شغال؛ يستاهل لما التغيير قريب ومؤكد.

## قرار كل خطوة

1. **Characterization tests:** لا تغيّر production code؛ تمنح baseline. تكلفتها maintenance، لكنها أفضل موضوعيًا هنا لأن السلوك هيتلمس.
2. **Extract `markApproved`:** تجمع variation في مكان واحد. تحسن قابلية إضافة role، وتضيف indirection؛ فائدتها مرتبطة بكون LEGAL مؤكدة.
3. **إضافة LEGAL بعد الأخضر:** دي Feature وليست Refactoring. فصلها يجعل الـreview والrollback أوضح.

## Before vs After

- Before: تعديل behavior والتنظيم هيحصلوا في نفس القفزة.
- After: refactoring صغير قابل للرجوع، وبعده feature واضحة.
- Context: لو طلب Legal مجرد احتمال بعيد، ما تعملش design كامل له دلوقتي.

في NestJS، اعمل ده قبل توسيع handler أو service، وفي PR/commit مستقل منطقيًا لو ده يسهل review. متستخدمش refactoring كحجة لتجديد module كله.

## تمرين

قبل إضافة `PUSH` لـ NotificationService فيها `EMAIL` و`SMS`، حدد خطوة preparatory واحدة فقط واكتب test يحميها.

## Solution

استخرج mapping القناة الحالية إلى sender في `senderFor(channel)` مع نفس الـsenders ونفس الأخطاء. اختبر EMAIL وSMS وunknown. بعدها إضافة PUSH تبقى feature. ما تعملش plugin architecture لو القنوات الثلاث ثابتة.

## الخلاصة

اعمل Refactoring لما يسهّل تغيير قريب، يمنع خطأ متكرر، أو يعكس فهمًا أحسن. التوقيت جزء من جودة القرار.
