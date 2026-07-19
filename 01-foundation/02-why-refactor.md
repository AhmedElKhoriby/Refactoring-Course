# Topic 2 — ليه بنعمل Refactoring؟

## الفكرة والمشكلة

بنعمل Refactoring علشان نقلّل تكلفة التغيير الجاي. المكسب مش إن الكود “شكله حلو”، لكن إن المهندس يقدر يفهمه ويعدّله ويختبره من غير ما يكسر أجزاء بعيدة. ساعات المكسب يبقى إزالة duplication، وساعات كشف business rule كانت مدفونة، وساعات تجهيز مكان لإضافة feature قريبة.

الـ Refactoring مش مجاني: بياخد وقت review واختبار، وممكن يعمل regression. عشان كده لازم نربطه بألم حقيقي أو تغيير متوقع، مش بذوق شخصي.

## Bad Code: صلاحيات المستخدم

```ts
function canEditContract(user: User, contract: Contract): boolean {
  if (user.role === 'ADMIN') return true;
  if (user.role === 'MANAGER' && contract.departmentId === user.departmentId) return true;
  if (user.role === 'OWNER' && contract.ownerId === user.id && contract.status !== 'SIGNED') return true;
  return false;
}

function canDeleteContract(user: User, contract: Contract): boolean {
  if (user.role === 'ADMIN') return true;
  if (user.role === 'MANAGER' && contract.departmentId === user.departmentId) return true;
  return false;
}
```

## قبل ما تشوف الحل

جاوب الأول: إيه المعرفة المتكررة، مش السطور المتكررة بس؟ لو قاعدة `MANAGER` اتغيرت، كام مكان لازم يتعدل؟ وهل `ADMIN` و`MANAGER` فعلًا نفس concept في edit وdelete؟ اقترح أصغر refactoring، وبعدها اذكر abstraction أكبر شايف إنها **مش** مبررة دلوقتي.

## هراجع reasoning بتاعك إزاي؟

- **صح لو:** ربطت التكرار بخطر اختلاف قواعد الصلاحيات، مش بمجرد تقليل السطور.
- **ناقص لو:** تجاهلت إن edit وdelete ليهم أسباب تغيير مختلفة.
- **افتراض غلط شائع:** إن `PermissionEngine<Action, Resource>` أفضل تلقائيًا لأنه “قابل للتوسع”.
- **التصنيف:** ده `Code Smell` قابل للتحقيق؛ يبقى `Technical Debt` لو الاختلاف سبّب bugs فعلًا. شكل الـbraces أو arrow functions مجرد preference.

## Refactoring خطوة بخطوة

1. سمّينا القواعد المشتركة بدل ما نكرر شروط خام.
2. سبنا الاختلاف بين edit وdelete واضح؛ ما عملناش abstraction عامة قبل ما نحتاجها.
3. ثبّتنا النتائج باختبارات قبل النقل.

```ts
const isAdmin = (user: User) => user.role === 'ADMIN';

const managesDepartment = (user: User, contract: Contract) =>
  user.role === 'MANAGER' && user.departmentId === contract.departmentId;

function canEditContract(user: User, contract: Contract): boolean {
  if (isAdmin(user) || managesDepartment(user, contract)) return true;
  return user.role === 'OWNER' && contract.ownerId === user.id && contract.status !== 'SIGNED';
}

function canDeleteContract(user: User, contract: Contract): boolean {
  return isAdmin(user) || managesDepartment(user, contract);
}
```

## تحليل كل خطوة

| الخطوة | إيه اتغير؟ | ليه؟ | التحسين | الـtrade-off | الحكم |
|---|---|---|---|---|---|
| `isAdmin` | سمّينا شرط role | كشف النية | قراءة أسرع | indirection صغير | مفيد لو الشرط متكرر؛ غير كده preference |
| `managesDepartment` | جمعنا role + department | دي معرفة واحدة بتتكرر | source of truth واحدة | helper تعتمد على كائنين | أفضل موضوعيًا مع التكرار الحالي |
| إبقاء دالتين public | ما عملناش generic action engine | الاختلاف حقيقي | قواعد كل action واضحة | شوية duplication هيكلية | context-dependent ومقصود |

## Before vs After

| Before | After |
|---|---|
| شروط business متكررة | القاعدة المشتركة ليها اسم ومكان واحد |
| تعديل قاعدة المدير في مكانين | تعديل واحد |
| القراءة محتاجة تفكيك boolean expressions | النية ظاهرة |
| مفيش abstraction | فيه helpers صغيرة، يعني قفزة إضافية أثناء القراءة |

في NestJS كبير، التكرار ده غالبًا ينتشر بين Guards وServices وResolvers. الحل مش SharedUtil ضخم؛ الأفضل policy قريبة من domain ومعاها tests.

## تمرين

عندك `canApproveInvoice` و`canRejectInvoice` وفيهم نفس قاعدة المدير. اكتب refactoring صغير من غير ما تعمل permission framework عام، واكتب 3 Jest cases تحافظ على السلوك.

## Solution — افتحه بعد المحاولة

استخرج `canManageInvoice(user, invoice)` فقط، وسيب شروط approve/reject المختلفة في دوالها. اختبر admin، manager من نفس القسم، وmanager من قسم مختلف. أي `PermissionEngine<TAction>` هنا غالبًا over-engineering.

## الخلاصة

قيمة الـ Refactoring هي تقليل تكلفة ومخاطر التغيير، مش عدد السطور ولا “نضافة” شكلية. اربط كل تعديل بسبب واضح، وادفع أقل تكلفة تصميم تحقق المكسب.
