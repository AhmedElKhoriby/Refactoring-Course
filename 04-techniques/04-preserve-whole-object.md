# Topic 4 — Preserve Whole Object

## التقنية

بدل ما caller يفك object ويبعت كذا value، ابعت الـobject كاملة لما الدالة فعلًا محتاجة المفهوم كله. بتقلل parameter churn، لكن تزود coupling.

## Bad Code

```ts
const allowed = canApprove(user.role, user.departmentId, user.approvalLimit, request);
```

## قبل الحل

مين المفروض يعرف إن `canApprove` محتاجة fields الثلاثة: caller ولا callee؟ هل تمرير User كاملة يكشف بيانات حساسة أو يربط policy بـORM model؟ اقترح حل كامل وحل بinterface ضيقة.

## Senior Review

- **صح:** قللت knowledge في caller وناقشت coupling.
- **ناقص:** مررت object ضخمة لمجرد تقليل parameters.
- **افتراض غلط:** Preserve Whole Object عكس Encapsulation؛ أحيانًا هي بتحسن encapsulation، وأحيانًا توسع surface.
- **بتعالج:** Long Parameter List وFeature Envy وData Clumps.

## Final Code

```ts
const allowed = canApprove(user, request);

function canApprove(user: User, request: ApprovalRequest): boolean {
  return user.role === 'MANAGER' &&
    user.departmentId === request.departmentId &&
    request.amount <= user.approvalLimit;
}
```

قبل النقل، characterization tests لكل rule. بعد النقل، callers أبسط وتغيير User fields محلي. trade-off `canApprove` تقدر توصل لأي field؛ استخدم interface ضيقة لو User ضخمة:

```ts
type Approver = Pick<User, 'role' | 'departmentId' | 'approvalLimit'>;
```

## تحليل الخطوات

تمرير `User` نقل field selection للـpolicy فcallers أقل معرفة؛ مقابل access أوسع. `Approver` interface ضيقة تحمي coupling وتوضح contract، لكن تضيف type mapping. الاختيار سياقي: داخل domain واحد User مناسبة، وعبر boundary ضيقة أفضل.

## Jest Safety Net

```ts
it.each([
  [{ role: 'MANAGER', departmentId: 'd1', approvalLimit: 1000 }, 1000, true],
  [{ role: 'MANAGER', departmentId: 'd2', approvalLimit: 1000 }, 500, false],
])('preserves approval decisions', (user, amount, expected) => {
  expect(canApprove(user as Approver, { departmentId: 'd1', amount } as Request))
    .toBe(expected);
});
```

الـtest مرتبطة بالقرار، مش بشكل parameters؛ لذلك تفضل خضرا قبل وبعد Preserve Whole Object.

## Before vs After وفي NestJS

Before caller عارف تفاصيل callee. After callee تملك الاستخراج. متبعتش Request object كاملة لـlogger أو external client لو محتاج id فقط؛ ده كشف وحساسية زيادة.

## تمرين

قرر هل `sendInvoice(customer.email, customer.locale, invoice)` تتحول لـ`sendInvoice(customer, invoice)`.

## Solution

لو sender مسئول فعلًا عن recipient preferences فـinterface صغيرة `InvoiceRecipient` مناسبة. لو client خارجي محتاج email فقط، احتفظ بالقيمة الصريحة عند boundary.

## الخلاصة

Preserve Whole Object يقلل knowledge في caller، لكن راقب coupling وكشف البيانات.
