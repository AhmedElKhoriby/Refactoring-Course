# Topic 7 — Feature Envy

## الفكرة

Function “بتحسد” object تانية لما تستخدم تفاصيل بياناتها أكتر من بيانات مكانها الحالي. ده يشير إن behavior يمكن يكون أقرب للبيانات، لكن boundaries والـI/O أهم من قاعدة النقل العمياء.

## Bad Code

```ts
class PermissionService {
  canApprove(user: User, request: Request) {
    return user.role === 'MANAGER' &&
      user.departmentId === request.departmentId &&
      request.status === 'PENDING' &&
      request.amount <= user.approvalLimit;
  }
}
```

الدالة بتستخدم User وRequest معًا؛ نقلها بالكامل لأي واحد اختيار مش واضح.

## دورك قبل الإجابة

عدّ البيانات المقروءة من كل object، لكن ما تقفش عند العد. مين يملك `approvalLimit` rule؟ ومين يملك الربط بين department والrequest status؟ اقترح boundary تحافظ على I/O خارج entities.

## Senior Review

- **صح:** نقلت معرفة amount limit فقط، وسيبت policy cross-object واضحة.
- **ناقص:** نقلت كل use case إلى `User.canApprove(request)` من غير مناقشة coupling.
- **افتراض غلط:** behavior لازم يعيش دائمًا داخل entity أو دائمًا داخل service.
- **روائح مرتبطة:** Message Chains لو service تنقب في graph، وPrimitive Obsession للrole/status.

## Refactoring والـFinal Code

استخرج knowledge لكل owner ثم سيب policy اللي بتجمعهم:

```ts
class User {
  canApproveAmount(amount: number) {
    return this.role === 'MANAGER' && amount <= this.approvalLimit;
  }
}

function canApprove(user: User, request: Request): boolean {
  return request.status === 'PENDING' &&
    user.departmentId === request.departmentId &&
    user.canApproveAmount(request.amount);
}
```

المكسب approval limit بقى مع User. trade-off domain entity أغنى. لو User ORM object أو rule تخص use case فقط، policy مستقلة ممكن أنسب.

## تحليل الخطوات

`canApproveAmount` نقلت معرفة user-owned وقللت envy؛ ده مفيد لو rule تعاد. policy الخارجية بقيت تجمع objectين، فحافظت على boundary. الاختيار بين rich entity وpolicy سياقي حسب domain model، وليس حكم OOP جامد.

## Before vs After وفي NestJS

متنقلش repository calls لجوه entity؛ behavior القريب من data مش معناه Active Record إجباري. خلّي application service orchestrate I/O.

## تمرين

`InvoiceService.formatCustomerAddress(customer)` بتقرأ 6 fields. قرر Move Function ولا formatter مستقل.

## Solution

لو address formatting domain behavior ثابت، `customer.mailingAddress()` مناسب. لو formatting حسب locale/channel، `AddressFormatter` بياخد value object أنسب.

## الخلاصة

حط المعرفة قرب البيانات اللي بتحكمها، لكن احترم boundaries وأسباب التغيير.
