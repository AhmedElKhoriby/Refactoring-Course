# Mixed Challenge 1 — Registration Flow

## السيناريو

الـendpoint دي شغالة، والمطلوب قريبًا إضافة registration من admin من غير welcome email. قبل أي feature، قيّم التصميم الحالي.

```ts
async register(dto: any) {
  if (!dto.email || !dto.email.includes('@')) throw new Error('BAD_EMAIL');
  if (!dto.password || dto.password.length < 8) throw new Error('BAD_PASSWORD');
  const exists = await this.db.user.findFirst({ where: { email: dto.email.toLowerCase() } });
  if (exists) throw new Error('EMAIL_EXISTS');
  dto.email = dto.email.toLowerCase();
  dto.password = await bcrypt.hash(dto.password, 10);
  const user = await this.db.user.create({ data: dto });
  await this.mail.send(user.email, 'Welcome');
  return user;
}
```

## مهمتك

1. صنّف المشاكل: bad code، smells، technical debt، design problem، أو preference.
2. اكتب observable behavior والـfailure order.
3. اقترح خطوات صغيرة تجهز للـfeature من غير تنفيذها.
4. اكتب Jest tests للحالات الحرجة.
5. اذكر refactoring مغرية لكنك هترفضها وليه.

## قيود

- error codes وترتيبها ثابت.
- ممنوع تغيير hashing cost أو شكل response.
- admin feature مش جزء من الحل الحالي.

## Solution — بعد المحاولة

ابدأ typed input وcharacterization tests، استخرج normalization/validation مع الحفاظ على الترتيب، ومتعملش mutation للـDTO لو ده مش contract مقصود. خلي orchestration واضحة. تجهيز `RegistrationSource` أو policy بسيطة قد يكون مبررًا فقط وقت إضافة admin؛ event bus/outbox أو aggregate كامل سابق لأوانه هنا.

