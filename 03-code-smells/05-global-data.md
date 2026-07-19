# Topic 5 — Global Data

## الفكرة

Global mutable data أي كود يقدر يقراها ويغيرها، فمصدر السلوك يبقى صعب التتبع والtests تأثر على بعضها. في backend concurrent، current user أو tenant global كارثة محتملة.

## Bad Code

```ts
let currentTenantId: string;
export const setTenant = (id: string) => { currentTenantId = id; };
export const usersTable = () => `${currentTenantId}_users`;
```

requestين متوازيين ممكن يبدّلوا القيمة.

## الخطوات والـFinal Code

```ts
interface RequestContext { tenantId: string; actorId: string }

class UserRepository {
  findById(context: RequestContext, id: string) {
    return this.db.user.findFirst({ where: { id, tenantId: context.tenantId } });
  }
}
```

نقلنا ownership للسياق الصريح. trade-off parameter بيتنقل عبر layers. NestJS request-scoped provider أو AsyncLocalStorage ممكن يقلل التمرير، لكنه dependency مخفية نسبيًا ولازم lifecycle tests.

## Before vs After وفي NestJS

Before race condition واختبارات order-dependent. After كل request لها context. config ثابتة read-only مش نفس خطورة mutable global؛ فرق بينهم.

## تمرين

بدّل global `featureFlags` القابلة للتعديل بتصميم testable.

## Solution

اعمل `FeatureFlagReader` dependency ترجع snapshot/read، وfake لكل test. لو flags تتحدث runtime، encapsulate update وatomic snapshot بدل export object mutable.

## الخلاصة

اقفل mutation وحدد owner وlifetime. Global القراءة الثابتة أقل خطرًا من state قابل للتغيير.

