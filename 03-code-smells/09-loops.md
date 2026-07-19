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

## Refactoring والـFinal Code

```ts
const emails = [...new Set(
  users
    .filter(user => user.active)
    .map(user => user.email.trim().toLowerCase()),
)];
```

المراحل ظاهرة وSet أزال O(n²) من `includes`. trade-off intermediate arrays؛ dataset صغير مناسب. streaming ملايين records يستفيد من loop واحدة وSet واضح.

## Before vs After وفي NestJS

Before mutation وdeduplication مختلطين. After intent pipeline. في data access، الأفضل أحيانًا filtering في SQL مش تحميل الكل ثم pipeline في Node.

## تمرين

حوّل loop بتحسب مجموع invoices المدفوعة لـpipeline، ثم اشرح إمتى تفضل SQL `SUM`.

## Solution

`invoices.filter(i => i.status==='PAID').reduce((sum,i)=>sum+i.total,0)`. استخدم DB aggregation لو البيانات كبيرة وموجودة أصلًا في DB، مع مراعاة Money precision.

## الخلاصة

اختار الشكل اللي يوضح transformation ويحترم حجم البيانات والأداء؛ مفيش أفضلية أخلاقية لـmap على for.

