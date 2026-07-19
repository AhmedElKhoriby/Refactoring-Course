# Topic 10 — Message Chains

## الفكرة

`a.b.c.d` تربط caller بشكل object graph كامل؛ أي تغيير في المنتصف ينتشر، وnull handling يتكرر. لكن optional chaining قصيرة مش مشكلة تلقائيًا.

## Bad Code

```ts
const email = request.owner.department.manager.profile.email;
await mailer.send(email, 'Approval required');
```

## الخطوات والـFinal Code

بدل Hide Delegate شكلي، عبّر عن السؤال الحقيقي في boundary مناسب:

```ts
interface ApprovalRecipientReader {
  findManagerEmailFor(requestId: string): Promise<string | null>;
}

const email = await this.recipients.findManagerEmailFor(request.id);
if (!email) throw new Error('APPROVER_NOT_FOUND');
await this.mailer.send(email, 'Approval required');
```

المكسب caller مش عارف graph وquery تقدر تجيب field مباشرة. trade-off abstraction/query مخصوصة. `request.ownerName` وصول مباشر طبيعي ومش محتاج wrapper.

## Before vs After وفي NestJS

Before ORM eager loading وشكل entities داخل use case. After read interface تصف الاحتياج وتمنع N+1. راقب إن repository ما تتحولش لعشرات methods عشوائية؛ queries الخاصة ممكن تتجمع في read model.

## تمرين

عالج `order.customer.account.billingAddress.country.taxRate` من غير `order.getTaxRate()` اللي بس يخبي السلسلة.

## Solution

اعمل `TaxPolicy.rateFor(order, destination)` أو query/read model حسب المصدر. tax rate غالبًا policy خارج Order ومتغيرة حسب jurisdiction، مش delegate على entity.

## الخلاصة

قلّل معرفة caller بالـgraph، لكن حل boundary الحقيقي بدل ما تداري السلسلة وراء method سطحية.

