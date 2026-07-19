# Topic 2 — Maintainability & Readability over Brevity

## الفكرة

الكود المختصر مش بالضرورة أوضح. الهدف إن القارئ يفهم business intent ويغيّر rule بأمان. أحيانًا expression طويلة مناسبة، وأحيانًا أسماء وسيطة تمنع أخطاء.

## Bad Code

```ts
const ok = u.r === 'A' || u.r === 'M' && u.d === x.d && !x.l || u.id === x.o && x.s !== 'X';
```

الكود قصير لكن precedence والأسماء مخبيين القاعدة.

## قبل ما تشوف الحل

اكتب الجملة business باللغة العادية قبل الكود. هل المشكلة في قصر السطر، ولا الأسماء، ولا الـprecedence، ولا كلهم؟ حدد test cases تفصل بين manager locked وowner cancelled.

## مراجعة reasoning

- **صح لو:** بدأت بفهم rule مش بإضافة variables عشوائية.
- **ناقص لو:** حسّنت formatting وسيبت أسماء `u/x`.
- **افتراض غلط:** كل one-liner bad code، أو كل explicit variable أفضل.
- **التصنيف:** الغموض هنا maintainability problem؛ اختيار ternary مقابل if قد يبقى preference بعد وضوح rule.

## الخطوات والـFinal Code

```ts
const isAdmin = user.role === 'ADMIN';
const isManagerOfDepartment =
  user.role === 'MANAGER' && user.departmentId === contract.departmentId;
const isEditableByOwner =
  user.id === contract.ownerId && contract.status !== 'CANCELLED';

const canEdit = isAdmin || (isManagerOfDepartment && !contract.isLocked) || isEditableByOwner;
```

غيّرنا الأسماء الأول، وبعدها قسمنا expression حسب concepts. المكسب وضوح الـprecedence واللغة. السعر variables أكتر؛ ده مقبول لو scope صغير والقواعد مهمة. لو condition بسيطة جدًا، extraction ممكن تبقى noise.

## تحليل الخطوات

Rename كشف domain vocabulary من غير behavior change؛ ده أفضل موضوعيًا هنا. Extract Variables أعطى كل rule اسمًا، لكنه يزيد vertical space وscope؛ فائدته context-dependent حسب تعقيد الشرط. الأقواس الصريحة تحمي precedence حتى لو القارئ يعرف JavaScript، فتكلفتها شبه صفر.

## Before vs After وفي NestJS

Before review محتاج يفك رموز. After الـdiff في أي rule مفهوم. في Guards وPipes، تجنب clever one-liners خصوصًا مع authorization؛ الخطأ هنا عالي الأثر.

## تمرين

حوّل `return !!(a && (b || c) && !d)` لأسماء domain مناسبة لسياق invoice، من غير تغيير النتيجة.

## Solution

مثال: `hasInvoice`, `hasPaymentMethod`, `hasCredit`, `isSuspended` ثم `canCharge = hasInvoice && (hasPaymentMethod || hasCredit) && !isSuspended`. اختبر truth table للحالات المهمة.

## الخلاصة

حسّن وقت الفهم والتعديل، مش score الاختصار. الاسم الجيد جزء من التصميم.
