# Topic 5 — Split Phase

## التقنية

لما function تعمل مرحلتين مختلفتين—زي parsing ثم execution—افصلهم بعقد بيانات واضح. ده يساعد Long Function وخلط pure logic مع I/O.

## Bad Code

```ts
async importCsv(csv: string) {
  for (const line of csv.split('\n').slice(1)) {
    const [email, role] = line.split(',');
    if (!email.includes('@')) throw new Error('INVALID_EMAIL');
    await this.users.insert({ email: email.trim(), role: role.trim() as Role });
  }
}
```

فشل آخر صف يسيب partial writes، وparsing مربوط بالـDB.

## قبل الحل

ارسم phase boundaries والـdata contract بينهم. هل الحفاظ على behavior يتطلب partial writes؟ إيه tests للparse وإيه integration tests للpersist؟ وهل الملف كبير لدرجة إن تحميله كله design سيئ؟

## Senior Review

- **صح:** فصلت pure parsing عن I/O وصرّحت بتغيير atomicity إن حصل.
- **ناقص:** قسمت functions لكن سيبت DB call داخل parser.
- **افتراض غلط:** phase separation تعني تحميل كل البيانات في memory.
- **بتعالج:** Long Function، mixed abstraction، وتسهّل الاختبار؛ قد تكشف transaction design problem.

## الخطوات والـFinal Code

```ts
function parseUsersCsv(csv: string): NewUser[] {
  return csv.split('\n').slice(1).filter(Boolean).map(line => {
    const [rawEmail, rawRole] = line.split(',');
    const email = rawEmail.trim();
    const role = rawRole.trim() as Role;
    if (!email.includes('@')) throw new Error('INVALID_EMAIL');
    return { email, role };
  });
}

async importCsv(csv: string) {
  const users = parseUsersCsv(csv);
  await this.users.insertMany(users);
}
```

اختبر parser table-driven وintegration للinsert. behavior اتغير لو القديم كان يسمح partial writes؛ يبقى ده improvement صريح، أو حافظ على loop في phase 2 لو لازم نفس behavior.

## تحليل الخطوات

`parseUsersCsv` أنشأت intermediate model واضحة وحسّنت pure testing مقابل memory allocation. `insertMany` قلل round trips لكنه يغيّر atomicity/performance semantics؛ مش Refactoring محض إلا لو repository يحافظ على نفس العقد. streaming alternative أفضل للملفات الضخمة.

## Before vs After وفي NestJS

الـPipe ممكن parse/validate، والservice تنفذ، لكن large files محتاجة streaming بدل تحميل الكل. context يحكم.

## تمرين

افصل API payload normalization عن database update.

## Solution

`normalizeUpdate(dto): UserPatch` pure، ثم `repository.update(id, patch)`. ثبت semantics بتاعة undefined/null باختبارات.

## الخلاصة

العقد بين المرحلتين هو قلب التقنية؛ وضّح هل الفصل غيّر atomicity.
