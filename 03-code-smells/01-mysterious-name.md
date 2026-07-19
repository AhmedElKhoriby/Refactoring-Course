# Topic 1 — Mysterious Name

## الفكرة

الاسم الغامض بيجبر القارئ يشغّل الكود في دماغه علشان يعرف النية. الاسم الجيد يعبّر عن business meaning، مش implementation مؤقتة. ده Code Smell، مش bug.

## Bad Code

```ts
function process(u: User, x: number, f: boolean) {
  if (f && u.r === 'A') return x * 0.8;
  return x;
}
```

قبل الحل: `x` مبلغ ولا كمية؟ `f` إيه؟ `process` بتعمل إيه؟ من غير domain context مينفعش نخترع أسماء.

## دورك قبل الإجابة

اطلب أقل معلومات domain محتاجها، وبعدها اقترح أسماء للدالة والـparameters والشرط. صنّف: أنهي اسم bad، وأنهي اختصار ممكن يكون مقبول لو scope أصغر؟ هل تغيير `u.r` محتاج تعديل domain model ولا rename محلية فقط؟

## Senior Review لreasoning

- **صح:** ما اخترعتش معنى قبل سؤال الـdomain owner، وسمّيت النية مش الـtype.
- **ناقص:** غيرت `process` فقط وسيبت booleans/role codes مبهمة.
- **افتراض غلط:** الاسم الأطول دائمًا أوضح؛ التكرار والحشو يضروا برضه.
- **روائح مرتبطة:** boolean `f` قد يشير لـPrimitive Obsession، و`u.r` قد يكشف Data Clump أو mapping سيئة.

## الخطوات والـFinal Code

بعد معرفة إن دي renewal discount:

```ts
function calculateRenewalPrice(
  user: User,
  basePrice: number,
  isEarlyRenewal: boolean,
): number {
  const qualifiesForDiscount = isEarlyRenewal && user.role === 'ADMIN';
  return qualifiesForDiscount ? basePrice * 0.8 : basePrice;
}
```

غيّرنا names فقط ثم استخرجنا condition. السلوك ثابت. الـtrade-off أسماء أطول، لكن scope العام يبررها. `i` في loop سطرين مش mysterious بالضرورة.

## تحليل الخطوات

Rename Function كشف الهدف لكل callers؛ مكسبه موضوعي لأن API داخلية مستخدمة. Rename Parameters خفّض decoding مقابل signature أطول. Extract `qualifiesForDiscount` شرح “ليه” الشرط، لكنه context-dependent: لو الشرط سطر بسيط غير متكرر قد يكون الاسم noise. دي clarity improvements، مش Bug Fix.

## Before vs After وفي NestJS

Before أي caller لازم يعرف التفاصيل. After signature بتحكي contract. في controllers وDTOs، rename ممكن يكون external API change؛ استخدم mapping/deprecation بدل rename أعمى.

## تمرين

أعد تسمية `doIt(d, t)` اللي بتسجل failed login attempt، من غير تغيير route payload.

## Solution

اسم مناسب `recordFailedLoginAttempt(userId, occurredAt)`. لو JSON fields فعلًا `d` و`t`، سيب wire DTO أو استخدم decorators وحوّلهم لأسماء داخلية واضحة.

## الخلاصة

اطلب domain knowledge قبل التسمية. وضوح النية أهم من قصر الاسم.
