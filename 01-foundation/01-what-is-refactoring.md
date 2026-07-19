# Topic 1 — يعني إيه Refactoring؟

## الكورس هيمشي إزاي؟

المحتوى كله متاح من البداية. وأنت بتذاكر تفاعليًا، اقرأ المثال وحاول تجاوب قبل قسم `Solution`، وبعدها ابعت reasoning بتاعك للـreview. تقدر في أي وقت تكمل القراءة أو تفتح الحل من غير أي قفل.

## الفكرة ببساطة

`Refactoring` هو تغيير **التركيب الداخلي** للكود من غير تغيير **السلوك الخارجي الملحوظ**.

- Rename لدالة مبهمة مع تحديث callers: غالبًا Refactoring.
- تقسيم function كبيرة مع ثبات النتائج والـside effects: Refactoring.
- إضافة notification جديدة: Feature.
- تغيير نتيجة غلط: Bug Fix.
- تحسين performance قد يغيّر timing أو ordering: Optimization/behavior change، مش تلقائيًا Refactoring.

الفكرة موجودة لأن التصميم بيتآكل مع تغيّر requirements. بدل rewrite كبيرة وخطيرة، بنحسن التصميم بخطوات صغيرة. لكن “أنضف” مش معناها أحسن لو زودنا abstractions من غير ألم حقيقي.

## Bad Code؟ ولا كود مقبول؟

```ts
type RequestStatus = 'PENDING' | 'APPROVED' | 'REJECTED';

interface ApprovalRequest {
  id: string;
  ownerEmail: string;
  status: RequestStatus;
}

class ApprovalService {
  constructor(
    private readonly requestRepository: RequestRepository,
    private readonly auditRepository: AuditRepository,
    private readonly mailer: Mailer,
  ) {}

  async approveRequest(requestId: string, actorId: string): Promise<void> {
    const r = await this.requestRepository.findById(requestId);
    if (!r) throw new Error('REQUEST_NOT_FOUND');
    if (r.status !== 'PENDING') throw new Error('REQUEST_CANNOT_BE_APPROVED');

    r.status = 'APPROVED';
    await this.requestRepository.save(r);
    await this.auditRepository.insert({
      action: 'REQUEST_APPROVED', entityId: r.id, actorId, createdAt: new Date(),
    });
    await this.mailer.send(
      r.ownerEmail,
      'Request approved',
      `Your request ${r.id} was approved`,
    );
  }
}
```

الكود مش كارثي. فيه اسم `r` غامض، وفيه أكتر من concern، لكن function خطية وواضحة. قبل refactoring لازم نعرف: هل workflow بتكبر؟ هل notification بتتغير؟ هل الـpartial failure مقبول؟ وهل فيه tests؟

## وقفة تشخيص اختيارية

جاوب قبل ما تنزل للحل:

1. إيه الـobservable behavior اللي لازم يفضل ثابت؟
2. إيه المشكلة الحقيقية، وإيه مجرد preference؟
3. هل تغيير ترتيب `save` و`audit` و`send` Refactoring آمن؟
4. إيه أصغر خطوة مفيدة؟
5. إزاي تختبر behavior الحالي؟

## Safety Tests

```ts
it('saves, audits, then sends the existing message', async () => {
  const request = { id: 'r1', ownerEmail: 'owner@test.com', status: 'PENDING' as const };
  requestRepository.findById.mockResolvedValue(request);

  await service.approveRequest('r1', 'u1');

  expect(requestRepository.save).toHaveBeenCalledWith(
    expect.objectContaining({ status: 'APPROVED' }),
  );
  expect(auditRepository.insert).toHaveBeenCalledWith(
    expect.objectContaining({ action: 'REQUEST_APPROVED', entityId: 'r1', actorId: 'u1' }),
  );
  expect(mailer.send).toHaveBeenCalledWith(
    'owner@test.com', 'Request approved', 'Your request r1 was approved',
  );
  expect(requestRepository.save.mock.invocationCallOrder[0])
    .toBeLessThan(auditRepository.insert.mock.invocationCallOrder[0]);
  expect(auditRepository.insert.mock.invocationCallOrder[0])
    .toBeLessThan(mailer.send.mock.invocationCallOrder[0]);
});

it.each([
  [null, 'REQUEST_NOT_FOUND'],
  [{ id: 'r1', status: 'APPROVED' }, 'REQUEST_CANNOT_BE_APPROVED'],
])('preserves rejection behavior', async (found, error) => {
  requestRepository.findById.mockResolvedValue(found);
  await expect(service.approveRequest('r1', 'u1')).rejects.toThrow(error);
  expect(requestRepository.save).not.toHaveBeenCalled();
});
```

## Refactoring خطوة بخطوة

### 1. Rename Variable

`r` بقت `request`. ده تحسين موضوعي لأن scope فيه استخدامات متعددة والاسم الجديد يزيل decoding ذهني. مفيش trade-off مهم غير طول بسيط.

### 2. Extract Guard

استخرجنا العثور والتحقق في method اسمها يعبّر عن contract. ده مفيد لو نفس requirement هتستخدم أو workflow هتكبر؛ لو الدالة ستفضل صغيرة، ممكن تكتفي بالrename.

### 3. Extract Notification Message

فصلنا بناء المحتوى pure عن I/O. ما غيّرناش ترتيب save/audit/send، وما قدمناش event bus أو outbox لأن ده تغيير معماري وسلوك failure مختلف.

## Final Code

```ts
class ApprovalService {
  constructor(
    private readonly requestRepository: RequestRepository,
    private readonly auditRepository: AuditRepository,
    private readonly mailer: Mailer,
  ) {}

  async approveRequest(requestId: string, actorId: string): Promise<void> {
    const request = await this.findPendingRequest(requestId);
    request.status = 'APPROVED';

    await this.requestRepository.save(request);
    await this.recordApproval(request.id, actorId);
    await this.sendApprovalNotification(request);
  }

  private async findPendingRequest(requestId: string): Promise<ApprovalRequest> {
    const request = await this.requestRepository.findById(requestId);
    if (!request) throw new Error('REQUEST_NOT_FOUND');
    if (request.status !== 'PENDING') throw new Error('REQUEST_CANNOT_BE_APPROVED');
    return request;
  }

  private recordApproval(requestId: string, actorId: string): Promise<void> {
    return this.auditRepository.insert({
      action: 'REQUEST_APPROVED', entityId: requestId, actorId, createdAt: new Date(),
    });
  }

  private sendApprovalNotification(request: ApprovalRequest): Promise<void> {
    return this.mailer.send(
      request.ownerEmail,
      'Request approved',
      `Your request ${request.id} was approved`,
    );
  }
}
```

## Before vs After

| Before | After |
|---|---|
| workflow والتفاصيل في مستوى واحد | public method بتحكي خطوات الـuse case |
| `r` محتاجة تفسير | `request` واضحة |
| message جوه orchestration | notification لها boundary واضحة |
| أقل indirection | private methods أكتر؛ محتاجة أسماء قوية |

النتيجة context-dependent. لو دي function ثابتة وصغيرة، Rename فقط ممكن يكون أفضل. كمان partial failure لسه موجود: save ممكن ينجح وaudit أو email يفشل. حل ده بـtransaction/outbox مش Refactoring بسيط، ومحتاج requirements صريحة.

## في مشروع NestJS كبير

غالبًا هتلاقي نفس workflow موزع بين Controller وService وRepository وevent handlers. خلي Controller للـtransport، والService للـorchestration، والdomain rules قابلة للاختبار. متحولش كل private method لـProvider؛ provider جديدة محتاجة سبب تغيير واستقلال حقيقي.

## تمرين

أضف Characterization Tests لحالة فشل `auditRepository.insert`، وبعدها اقترح refactoring واحدة فقط تحسّن وضوح الكود من غير تغيير failure behavior.

## Solution — بعد المحاولة

اختبر إن `save` حصل، وإن `mailer.send` لم يحصل لما audit تفشل، وإن نفس error يطلع. Refactoring مناسبة: استخراج `recordApproval` أو rename واضح. تشغيل audit وmail بـ`Promise.all` مش حل لأنه يغيّر behavior.

## الخلاصة

- Refactoring يغيّر structure ويحافظ على observable behavior.
- ترتيب الـside effects والerrors جزء من behavior.
- Code Smell دعوة للتحقيق، مش حكم تلقائي.
- أقل تغيير مفيد وآمن غالبًا أحسن من redesign واسع.

