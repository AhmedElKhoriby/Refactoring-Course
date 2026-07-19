# Kata 1 — Approval Rules

المستوى: سهل → متوسط  
الوقت المقترح: 45–75 دقيقة

## Requirements

نظام طلبات شراء عنده القواعد الحالية دي:

- الطلب لازم يكون `PENDING`.
- `ADMIN` يوافق على أي مبلغ.
- `MANAGER` يوافق داخل قسمه لحد `approvalLimit`.
- `OWNER` يوافق على طلبه الشخصي لحد 1,000، بشرط الطلب مش flagged.
- الرفض يرجع أول reason بالترتيب: `STATUS` ثم `INACTIVE_USER` ثم صلاحيات الدور.
- عند النجاح: احفظ الطلب الأول، وبعدها اكتب Audit Log.
- ممنوع تغيير error codes أو ترتيب الـside effects.

## Legacy Code

```ts
type Role = 'ADMIN' | 'MANAGER' | 'OWNER';
type Status = 'PENDING' | 'APPROVED' | 'REJECTED';

interface User {
  id: string;
  role: Role;
  active: boolean;
  departmentId: string;
  approvalLimit: number;
}

interface ApprovalRequest {
  id: string;
  ownerId: string;
  departmentId: string;
  amount: number;
  flagged: boolean;
  status: Status;
}

export class ApprovalService {
  constructor(private repo: any, private audit: any) {}

  async approve(r: ApprovalRequest, u: User) {
    if (r.status !== 'PENDING') throw new Error('STATUS');
    if (!u.active) throw new Error('INACTIVE_USER');
    let ok = false;
    if (u.role === 'ADMIN') ok = true;
    else if (u.role === 'MANAGER') {
      if (u.departmentId === r.departmentId) {
        if (r.amount <= u.approvalLimit) ok = true;
      }
    } else if (u.role === 'OWNER') {
      if (u.id === r.ownerId && r.amount <= 1000 && !r.flagged) ok = true;
    }
    if (!ok) throw new Error('NOT_ALLOWED');
    r.status = 'APPROVED';
    await this.repo.save(r);
    await this.audit.write({ action: 'APPROVED', requestId: r.id, actorId: u.id });
    return r;
  }
}
```

## Existing Jest Tests

```ts
describe('ApprovalService', () => {
  const request = (x = {}): ApprovalRequest => ({
    id: 'r1', ownerId: 'u1', departmentId: 'd1', amount: 500,
    flagged: false, status: 'PENDING', ...x,
  });
  const user = (x = {}): User => ({
    id: 'u1', role: 'OWNER', active: true, departmentId: 'd1',
    approvalLimit: 1000, ...x,
  });

  it.each([
    [user({ role: 'ADMIN' }), request({ amount: 99_999 })],
    [user({ role: 'MANAGER' }), request({ amount: 1000 })],
    [user({ role: 'OWNER' }), request({ amount: 1000 })],
  ])('approves valid cases', async (actor, req) => {
    const repo = { save: jest.fn().mockResolvedValue(undefined) };
    const audit = { write: jest.fn().mockResolvedValue(undefined) };
    await new ApprovalService(repo, audit).approve(req, actor);
    expect(req.status).toBe('APPROVED');
    expect(repo.save).toHaveBeenCalledTimes(1);
    expect(audit.write).toHaveBeenCalledWith({ action: 'APPROVED', requestId: 'r1', actorId: 'u1' });
    expect(repo.save.mock.invocationCallOrder[0]).toBeLessThan(audit.write.mock.invocationCallOrder[0]);
  });

  it('preserves error precedence', async () => {
    const service = new ApprovalService({ save: jest.fn() }, { write: jest.fn() });
    await expect(service.approve(request({ status: 'REJECTED' }), user({ active: false })))
      .rejects.toThrow('STATUS');
  });

  it.each([
    [user({ role: 'MANAGER', departmentId: 'other' }), request(), 'NOT_ALLOWED'],
    [user({ role: 'OWNER' }), request({ amount: 1001 }), 'NOT_ALLOWED'],
    [user({ role: 'OWNER' }), request({ flagged: true }), 'NOT_ALLOWED'],
  ])('rejects invalid approval', async (actor, req, error) => {
    const service = new ApprovalService({ save: jest.fn() }, { write: jest.fn() });
    await expect(service.approve(req, actor)).rejects.toThrow(error);
  });
});
```

## Constraints

- حافظ على public method signature والـerror strings.
- ممنوع إضافة framework أو dependency.
- ما تحولش كل role لـclass إلا لو تقدر تبرر التكلفة.
- أضف tests لأي behavior اكتشفته ومش مغطى.
- اعمل خطوات صغيرة وكل خطوة tests خضرا.

## مهمتك

Refactor الكود لتحسين readability وmaintainability مع الحفاظ الكامل على behavior. اكتب في PR description: smells اللي لقيتها، ليه اخترت techniques معينة، وإيه اللي رفضت تعمله لأنه over-engineering.

مراجعة تسليمك هتتم حسب [PR Review Rubric](./PR_REVIEW_RUBRIC.md). ما تفتحش الحل المقترح قبل المحاولة لو عايز التحدي كامل.

الحل المقترح متاح في [solutions/01-approval-rules-solution.md](./solutions/01-approval-rules-solution.md).
