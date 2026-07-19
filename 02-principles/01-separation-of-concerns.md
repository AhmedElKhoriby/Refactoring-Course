# Topic 1 — Separation of Concerns

## الفكرة

كل جزء يبقى مسئول عن سبب تغيير واضح. مش معناها class لكل 3 سطور؛ معناها إن validation وbusiness calculation وI/O ما يبقوش متشابكين لدرجة إن تعديل واحد يهز الباقي.

## Bad Code

```ts
async createSale(dto: CreateSaleDto) {
  if (!dto.items.length) throw new Error('EMPTY');
  let total = 0;
  for (const item of dto.items) total += item.price * item.quantity;
  if (dto.customerType === 'VIP') total *= 0.9;
  const sale = await this.db.sale.create({ data: { ...dto, total } });
  await this.mail.send(dto.email, `Total: ${total}`);
  return sale;
}
```

الدالة فيها orchestration، rule حساب، persistence، وnotification. قبل الحل: هل كل concern محتاجة class؟ لأ.

## قبل ما تشوف الحل

لو VAT rule اتغيرت، ولو email template اتغير، أنهي سطور هتلمسها؟ استخرج concern واحدة فقط لها أعلى مكسب testability. هل repository وmailer concerns منفصلة بالفعل بسبب dependencies، ولا محتاجين wrappers جديدة؟

## مراجعة reasoning

- **صح لو:** اخترت calculation pure كأول فصل، وسيبت orchestration في service.
- **ناقص لو:** قسمت حسب عدد السطور بدل أسباب التغيير.
- **افتراض غلط:** `Separation of Concerns` يعني Controller→UseCase→Manager→Helper→Repository لكل عملية.
- **التصنيف:** خلط rule مع I/O design smell؛ طول الدالة نتيجة ثانوية؛ شكل loop preference.

## الخطوات والـFinal Code

1. استخرج calculation pure لأنها business rule قابلة للاختبار.
2. خلي service orchestrate الـI/O؛ repositories وmailer موجودين أصلًا كdependencies.

```ts
function calculateTotal(items: SaleItem[], customerType: CustomerType): number {
  if (items.length === 0) throw new Error('EMPTY');
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  return customerType === 'VIP' ? subtotal * 0.9 : subtotal;
}

async createSale(dto: CreateSaleDto) {
  const total = calculateTotal(dto.items, dto.customerType);
  const sale = await this.sales.create({ ...dto, total });
  await this.mail.send(dto.email, `Total: ${total}`);
  return sale;
}
```

التحسين: rule معزولة وسريعة الاختبار، والـservice بتشرح workflow. الـtrade-off: التنقل بين دالتين. فصل notification لevent قرار أكبر يعتمد على reliability requirements، مش لازم هنا.

## تحليل الخطوات

1. **Extract `calculateTotal`:** نقلنا rule إلى pure function؛ السبب استقلالها عن I/O. اتحسنت سرعة ودقة الاختبار، مقابل mapping محتمل بين DTO/domain. أفضل موضوعيًا لأن rule حقيقية قابلة للتغيير.
2. **إبقاء workflow:** ما نقلناش كل call إلى class؛ حافظنا على cohesion. ده context-dependent، ويتغير لو notification لها retry/ownership مستقل.

## Before vs After وفي NestJS

Before أي تعديل في الخصم محتاج setup للdatabase وmail. After نختبر الحساب وحده، ونختبر orchestration بعدد قليل من mocks. في مشروع كبير، خلّي domain logic بعيد عن decorators وORM models، لكن متعملش layers شكلية ملهاش سبب تغيير مستقل.

## تمرين

افصل validation وحساب expiry وحفظ token في `issueResetToken` بأقل عدد abstractions.

## Solution

استخرج pure `calculateExpiry(now, ttl)` وخلي existence validation والحفظ في service. Repository جديدة غير لازمة لو موجودة بالفعل؛ `TokenExpiryStrategyFactory` مبالغة لو rule واحدة.

## الخلاصة

افصل أسباب التغيير، مش عدد السطور. Cohesion أعلى أهم من classes أكتر.
