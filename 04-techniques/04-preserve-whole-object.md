# Topic 4 — Preserve Whole Object

## التقنية

بدل ما caller يفك object ويبعت كذا value، ابعت الـobject كاملة لما الدالة فعلًا محتاجة المفهوم كله. بتقلل parameter churn، لكن تزود coupling.

## Bad Code

```ts
const allowed = canApprove(user.role, user.departmentId, user.approvalLimit, request);
```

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

## Before vs After وفي NestJS

Before caller عارف تفاصيل callee. After callee تملك الاستخراج. متبعتش Request object كاملة لـlogger أو external client لو محتاج id فقط؛ ده كشف وحساسية زيادة.

## تمرين

قرر هل `sendInvoice(customer.email, customer.locale, invoice)` تتحول لـ`sendInvoice(customer, invoice)`.

## Solution

لو sender مسئول فعلًا عن recipient preferences فـinterface صغيرة `InvoiceRecipient` مناسبة. لو client خارجي محتاج email فقط، احتفظ بالقيمة الصريحة عند boundary.

## الخلاصة

Preserve Whole Object يقلل knowledge في caller، لكن راقب coupling وكشف البيانات.

