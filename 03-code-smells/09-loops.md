# Topic 9 — Loops

## الفكرة

الـloop مش Bad Code. الرائحة تظهر لما loop تجمع filtering وmapping وaggregation وmutation بشكل صعب. Pipeline ممكن توضح المراحل، لكن chain طويلة أو متعددة passes ممكن أسوأ.

## Bad Code

```ts
const emails: string[] = [];
for (const user of users) {
  if (user.active) {
    const email = user.email.trim().toLowerCase();
    if (!emails.includes(email)) emails.push(email);
  }
}
```

## دورك قبل الإجابة

حدد مراحل filter/normalize/deduplicate، واحسب تقريبًا تعقيد `includes`. هل pipeline هتخصص arrays وسيطة؟ اختار بين pipeline وloop محسنة لسياق 100 مستخدم وسياق 10 ملايين record.

## Senior Review

- **صح:** ناقشت readability **والأداء** وsource of data.
- **ناقص:** استبدلت loop بـreduce مع accumulator mutable أعقد.
- **افتراض غلط:** functional syntax أنضف تلقائيًا، أو loop أسرع دائمًا من غير قياس.
- **روائح مرتبطة:** Mutable Data وLong Function؛ لو البيانات في DB فالمشكلة قد تكون boundary/query design.

## Refactoring والـFinal Code

```ts
const emails = [...new Set(
  users
    .filter(user => user.active)
    .map(user => user.email.trim().toLowerCase()),
)];
```

المراحل ظاهرة وSet أزال O(n²) من `includes`. trade-off intermediate arrays؛ dataset صغير مناسب. streaming ملايين records يستفيد من loop واحدة وSet واضح.

## تحليل الخطوات

Filter وmap سمّوا pipeline ضمنيًا، وSet حسّن uniqueness algorithm. التحسين في التعقيد موضوعي، أما اختيار syntax فسياقي. نقل filtering إلى SQL قد يكون أفضل معماريًا لو users لم تُحمّل بعد، لكنه behavior/performance change يحتاج integration tests.

## Before vs After وفي NestJS

Before mutation وdeduplication مختلطين. After intent pipeline. في data access، الأفضل أحيانًا filtering في SQL مش تحميل الكل ثم pipeline في Node.

## تمرين

حوّل loop بتحسب مجموع invoices المدفوعة لـpipeline، ثم اشرح إمتى تفضل SQL `SUM`.

## Solution

`invoices.filter(i => i.status==='PAID').reduce((sum,i)=>sum+i.total,0)`. استخدم DB aggregation لو البيانات كبيرة وموجودة أصلًا في DB، مع مراعاة Money precision.

## الخلاصة

اختار الشكل اللي يوضح transformation ويحترم حجم البيانات والأداء؛ مفيش أفضلية أخلاقية لـmap على for.
