# Solution — Kata 5: Legacy Permissions Module

## Pure Policy

```ts
type Action = 'VIEW' | 'EDIT' | 'DELETE';

export function isAllowed(user: User, action: Action, resource: Resource): boolean {
  if (user.role === 'ADMIN') return true;
  if (action === 'VIEW') {
    return resource.ownerId === user.id || resource.departmentId === user.departmentId;
  }
  if (action === 'EDIT') {
    const editableByOwner = resource.ownerId === user.id && !resource.locked;
    const editableByManager = user.role === 'MANAGER' && resource.departmentId === user.departmentId;
    return editableByOwner || editableByManager;
  }
  return false;
}
```

## Expanded Service

```ts
async checkPermission(request: PermissionRequest): Promise<boolean> {
  const { actorId, tenantId, action, resource: ref } = request;
  const user = await this.users.find(actorId);
  if (!user || user.tenantId !== tenantId || !user.active) {
    await this.audit.denied(actorId, action, ref.id, 'USER');
    return false;
  }

  const resource = await this.resources.find(ref.type, ref.id);
  if (!resource || resource.tenantId !== tenantId) {
    await this.audit.denied(actorId, action, ref.id, 'RESOURCE');
    return false;
  }

  const allowed = isAllowed(user, action, resource);
  if (!allowed) await this.audit.denied(actorId, action, ref.id, 'POLICY');
  return allowed;
}

/** @deprecated استخدم checkPermission */
check(userId: string, action: string, resourceType: string, resourceId: string, tenantId: string) {
  if (!['VIEW', 'EDIT', 'DELETE'].includes(action)) {
    // حافظ على legacy behavior: unknown action تصل للpolicy وتترفض.
  }
  return this.checkPermission({
    actorId: userId,
    tenantId,
    action: action as Action,
    resource: { type: resourceType, id: resourceId },
  });
}
```

## Migration Plan

1. Expand: ضيف العقد الجديدة والadapter والtests.
2. ضيف counter/log للنداءات القديمة من غير sensitive data.
3. Migrate: controllers ثم GraphQL ثم jobs، package/module واحد في كل PR.
4. ثبت صفر calls للقديم خلال release window وابحث static عن `.check(` المقصودة.
5. Contract: احذف القديم والmetric والcast الخاص بالlegacy.

ما قدمناش Guard عالمي لأن callers تشمل jobs وGraphQL؛ قرار integration منفصل. وما عملناش caching لأن query count الحالي behavior مطلوب ومشكلة invalidation غير محلولة.

