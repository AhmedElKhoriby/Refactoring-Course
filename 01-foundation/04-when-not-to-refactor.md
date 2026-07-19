# Topic 4 — إمتى ما نعملش Refactoring؟

## الفكرة

ما تعملش Refactoring لما مفيش قيمة متوقعة، أو مفيش safety net كفاية لكود عالي الخطورة، أو الكود هيتشال قريب، أو المطلوب emergency fix لازم يخرج بأقل scope. “أنا مش عاجبني الشكل” مش business case.

## مثال tricky

```ts
// protocol قديم لشريك واحد، ثابت من 4 سنين وهيتوقف الشهر الجاي
export function legacyPartnerCode(x: number) {
  if (x === 1) return 'A7';
  if (x === 2) return 'B2';
  if (x === 9) return 'XZ';
  return '00';
}
```

الأسماء ضعيفة والـmagic values واضحة، لكن rewrite دلوقتي ممكن يكسر contract غير موثّق ومفيش تغيير مطلوب. الصح غالبًا: وثّق إن الكود legacy، راقب الاستخدام، واحذفه مع إيقاف التكامل.

## قرار هندسي

استخدم الأربع أسئلة دي:

1. إيه التغيير المتوقع اللي الـrefactoring هيسهّله؟
2. قد إيه احتمال regression وأثره؟
3. عندي tests أو طريقة مقارنة outputs؟
4. هل الكود عمره المتبقي يبرر الاستثمار؟

لو لازم تصلّح production bug، اعمل characterization test للحالة، أصلح أقل مساحة، وبعد استقرار الحادث قرر التنضيف.

## Final Code

أحيانًا أفضل final code هو نفس الكود مع توثيق قرار:

```ts
/** Partner protocol v1. Do not reinterpret codes; integration retires 2026-08-31. */
export function legacyPartnerCode(x: number) {
  if (x === 1) return 'A7';
  if (x === 2) return 'B2';
  if (x === 9) return 'XZ';
  return '00';
}
```

Before vs After هنا مش design جديد؛ هي معرفة أوضح ومخاطر أقل. ده context-dependent، ومش معناه إن الكود بقى ممتاز.

في NestJS كبير، خلي بالك من providers قديمة عليها reflection أو consumers مش ظاهرين. ابحث في runtime logs والعقود قبل ما تعيد تشكيل API عامة.

## تمرين

اختار: formatter قبيح لكنه ثابت، payment method طويلة بتتغير أسبوعيًا، وdeprecated endpoint هيتشال بعد أسبوعين. رتّب أولوية refactoring وفسّر.

## Solution

غالبًا payment أولًا مع tests؛ formatter يتساب إلا لو بيتغير؛ deprecated endpoint يتراقب ويتحذف في موعده. الترتيب يتغير لو risk أو usage مختلف.

## الخلاصة

عدم عمل Refactoring قرار هندسي محترم لما التكلفة والمخاطر أكبر من القيمة.

