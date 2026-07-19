# Kata 5 — Legacy Permissions Module

المستوى: صعب  
الوقت المقترح: 2–4 ساعات

## Context وRequirements

NestJS module بيخدم REST controllers وGraphQL وbackground jobs. العقد القديم `check(userId, action, resourceType, resourceId, tenantId)` مستخدم في 30 مكان.

- `ADMIN` داخل نفس tenant مسموح له بكل حاجة.
- `VIEW` مسموح لو المستخدم owner أو في نفس department.
- `EDIT` للowner لو resource مش locked، أو manager نفس department.
- `DELETE` للadmin فقط.
- كل denial يتسجل، وكل grant لا يتسجل.
- repository calls الحالية: user ثم resource، مرة واحدة لكل منهم.
- لازم تقدم contract جديدة object-based من غير كسر callers القديمة مرة واحدة.

## Legacy Code

```ts
@Injectable()
export class PermissionsService {
  constructor(private users: UsersRepository, private resources: ResourcesRepository, private audit: AuditService) {}

  async check(userId: string, action: string, resourceType: string, resourceId: string, tenantId: string) {
    const u = await this.users.find(userId);
    if (!u || u.tenantId !== tenantId || !u.active) {
      await this.audit.denied(userId, action, resourceId, 'USER');
      return false;
    }
    const r = await this.resources.find(resourceType, resourceId);
    if (!r || r.tenantId !== tenantId) {
      await this.audit.denied(userId, action, resourceId, 'RESOURCE');
      return false;
    }
    let result = false;
    if (u.role === 'ADMIN') result = true;
    else if (action === 'VIEW') result = r.ownerId === u.id || r.departmentId === u.departmentId;
    else if (action === 'EDIT') result = (r.ownerId === u.id && !r.locked) || (u.role === 'MANAGER' && r.departmentId === u.departmentId);
    else if (action === 'DELETE') result = false;
    if (!result) await this.audit.denied(userId, action, resourceId, 'POLICY');
    return result;
  }
}
```

## Characterization Tests

```ts
it.each([
  ['ADMIN', 'DELETE', true],
  ['USER', 'VIEW', true],
  ['USER', 'EDIT', true],
  ['USER', 'DELETE', false],
])('%s %s => %s', async (role, action, expected) => {
  const { service, audit, users, resources } = setup({
    user: { id: 'u1', role, active: true, tenantId: 't1', departmentId: 'd1' },
    resource: { id: 'r1', ownerId: 'u1', tenantId: 't1', departmentId: 'd1', locked: false },
  });
  await expect(service.check('u1', action, 'CONTRACT', 'r1', 't1')).resolves.toBe(expected);
  expect(users.find).toHaveBeenCalledTimes(1);
  expect(resources.find).toHaveBeenCalledTimes(1);
  expect(audit.denied).toHaveBeenCalledTimes(expected ? 0 : 1);
});

it('does not load resource for invalid user', async () => {
  const { service, resources, audit } = setup({ user: null, resource: null });
  await expect(service.check('missing', 'VIEW', 'CONTRACT', 'r1', 't1')).resolves.toBe(false);
  expect(resources.find).not.toHaveBeenCalled();
  expect(audit.denied).toHaveBeenCalledWith('missing', 'VIEW', 'r1', 'USER');
});
```

## Target Contract

```ts
interface PermissionRequest {
  actorId: string;
  tenantId: string;
  action: 'VIEW' | 'EDIT' | 'DELETE';
  resource: { type: string; id: string };
}

checkPermission(request: PermissionRequest): Promise<boolean>;
```

## Constraints والمهمة

- لازم العقد القديم والجديد يشتغلوا معًا مؤقتًا، وتقدم خطة تنقل الـcallers من غير big-bang release.
- حافظ على audit reasons وquery counts/short-circuiting.
- حسّن قابلية اختبار قواعد الصلاحيات من غير تغيير الـI/O contract.
- متغيرش repositories أو تضيف caching/guards عالمية.
- أضف tests tenant mismatch، inactive user، locked owner، manager other department، unknown action في العقد القديم.
- اكتب migration plan للـ30 caller وmetric تثبت إن القديم لم يعد مستخدمًا.

## تسليمك

ابعت الكود والtests وخطة migration والـrollback، وسجّل أي مخاطر تركتها عمدًا. المراجعة حسب [PR Review Rubric](./PR_REVIEW_RUBRIC.md).

الحل في [solutions/05-legacy-permissions-module-solution.md](./solutions/05-legacy-permissions-module-solution.md).
