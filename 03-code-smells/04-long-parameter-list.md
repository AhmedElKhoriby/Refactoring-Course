# Topic 4 — Long Parameter List

## الفكرة

parameters كتير بتصعّب القراءة وتبديل القيم، وبتكشف إن بيانات بتتحرك كمجموعة. الحل ممكن Parameter Object أو Preserve Whole Object، لكن object عام ضخم يخبي dependencies.

## Bad Code

```ts
createUser(name: string, email: string, role: string, departmentId: string,
  locale: string, timezone: string, actorId: string) { /* ... */ }
```

## الخطوات والـFinal Code

اجمع بيانات نفس المفهوم، وسيب context منفصل:

```ts
interface NewUser {
  name: string;
  email: string;
  role: Role;
  departmentId: string;
  locale: string;
  timezone: string;
}

createUser(input: NewUser, actorId: string) { /* ... */ }
```

المكسب call sites أوضح وTypeScript يمنع تبديل strings. الـtrade-off إن إضافة field بقت سهلة لدرجة إن object قد تتحول dumping ground. `actorId` فضل منفصل لأنه execution context مش user data.

## Before vs After وفي NestJS

DTO ممكن يقوم بالدور عند boundary، لكن متربطش domain مباشرة بـdecorated HTTP DTO لو ليها callers تانيين. اعمل mapping عند controller.

## تمرين

صمّم parameters لـ`searchReports(start, end, status, owner, page, size, actor)`.

## Solution

`ReportFilters {start,end,status?,ownerId?}` و`Pagination {page,size}`، وactor/context منفصل. لو pagination standard موجودة، أعد استخدامها؛ ما تعملش class behaviorless لكل زوج بلا فائدة.

## الخلاصة

اجمع القيم اللي لها معنى ودورة حياة واحدة، وخلي dependencies المهمة ظاهرة.

