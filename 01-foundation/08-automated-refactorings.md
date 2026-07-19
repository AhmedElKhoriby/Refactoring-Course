# Topic 8 — Automated Refactorings

## الفكرة

الـIDE والـcompiler يقدروا يعملوا Rename، Extract، Move، وChange Signature بدقة أعلى من search/replace، لأنهم فاهمين symbols والـtypes. لكنهم مش فاهمين كل runtime contract.

## مثال خطر

```ts
export class CreateUserDto {
  @Expose({ name: 'full_name' })
  fullName!: string;
}

const auditField = 'fullName';
```

Rename للـproperty إلى `name` ممكن يحدّث TypeScript references، لكنه مش لازم يحدّث string في audit أو external JSON `full_name`. Compile الأخضر مش إثبات كامل.

## Workflow آمن

1. شغّل tests وtypecheck قبل التغيير.
2. استخدم Rename Symbol مش replace نصي.
3. راجع diff: decorators، strings، templates، migrations، config.
4. شغّل unit + integration/contract tests المناسبة.
5. اعمل commit صغير.

```ts
export class CreateUserDto {
  @Expose({ name: 'full_name' })
  name!: string;
}

const AUDIT_USER_NAME_FIELD = 'name';
```

الكود النهائي صحيح فقط لو قرارنا كان تغيير audit key الداخلي مع الحفاظ على wire name. لو external contract كمان لازم يتغير، دي migration مش automated refactoring.

## Before vs After

- Automated tool يقلّل missed static references.
- review والtests يغطوا dynamic/runtime references.
- trade-off: ثقة زائدة في automation ممكن تكون أخطر من تعديل يدوي واعي.

في NestJS فتّش عن DI string tokens، route paths، validation messages، Swagger schema، database column names، وevent names.

## تمرين

اكتب checklist لإعادة تسمية `UserService.get()` إلى `findById()` في NestJS monorepo، وفيه REST وGraphQL وevents.

## Solution

Rename Symbol، `rg` للاسم القديم والstrings، typecheck لكل packages، unit tests، REST/GraphQL contract tests، event consumer check، ومراجعة generated docs. اسم method داخلي لا يستلزم تغيير route أو event.

## الخلاصة

Automation ممتازة في التغييرات اللي الأدوات تقدر تثبتها. الـruntime contracts والنية الهندسية مسئوليتك إنت.

