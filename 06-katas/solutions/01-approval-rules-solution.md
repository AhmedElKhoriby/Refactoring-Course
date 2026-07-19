# Solution — Kata 1: Approval Rules

## Approach

نثبت behavior، نسطّح orchestration بـGuard Clauses، ونستخرج policy pure. Polymorphism مش مبررة لثلاث rules صغيرة موجودة في مكان واحد.

```ts
function canApprove(user: User, request: ApprovalRequest): boolean {
  switch (user.role) {
    case 'ADMIN':
      return true;
    case 'MANAGER':
      return user.departmentId === request.departmentId &&
        request.amount <= user.approvalLimit;
    case 'OWNER':
      return user.id === request.ownerId && request.amount <= 1000 && !request.flagged;
  }
}

export class ApprovalService {
  constructor(private repo: any, private audit: any) {}

  async approve(request: ApprovalRequest, user: User) {
    if (request.status !== 'PENDING') throw new Error('STATUS');
    if (!user.active) throw new Error('INACTIVE_USER');
    if (!canApprove(user, request)) throw new Error('NOT_ALLOWED');

    request.status = 'APPROVED';
    await this.repo.save(request);
    await this.audit.write({
      action: 'APPROVED', requestId: request.id, actorId: user.id,
    });
    return request;
  }
}
```

أضف unit tests مباشرة لـ`canApprove` لو صدّرتها كـdomain API، أو غطها من public service. ما غيرناش mutation ولا order لأنهم observable. تحسين لاحق محتمل: typed repositories؛ مش مطلوب للـkata.

