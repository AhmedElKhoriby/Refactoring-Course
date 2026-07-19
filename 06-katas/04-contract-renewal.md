# Kata 4 — Contract Renewal

المستوى: متوسط → صعب  
الوقت المقترح: 100–140 دقيقة

## Requirements

- الأنواع: `MONTHLY`, `ANNUAL`, `GOVERNMENT`.
- monthly: fee 5% وnotice 7 أيام.
- annual: fee 2% وnotice 30 يوم.
- government: مفيش fee، notice 60 يوم، ولازم compliance approval.
- العقود المصرية عليها VAT 14% على renewal fee فقط؛ الحكومية معفاة.
- ما ينفعش renew لعقد cancelled أو قبل notice window.
- عند النجاح: payment ثم save ثم audit، بنفس الترتيب الحالي.

## Legacy Code

```ts
export class ContractRenewalService {
  constructor(private payments: any, private contracts: any, private audit: any, private clock: any) {}

  async renew(c: any, actorId: string) {
    if (c.status === 'CANCELLED') throw new Error('CANCELLED');
    let days = 0; let rate = 0;
    if (c.type === 'MONTHLY') { days = 7; rate = 0.05; }
    else if (c.type === 'ANNUAL') { days = 30; rate = 0.02; }
    else if (c.type === 'GOVERNMENT') {
      days = 60; rate = 0;
      if (!c.complianceApproved) throw new Error('COMPLIANCE_REQUIRED');
    }
    const now = this.clock.now();
    const earliest = new Date(c.endDate); earliest.setUTCDate(earliest.getUTCDate() - days);
    if (now < earliest) throw new Error('TOO_EARLY');
    let fee = Math.round(c.amountMinor * rate);
    if (c.country === 'EG' && c.type !== 'GOVERNMENT') fee += Math.round(fee * 0.14);
    await this.payments.charge(c.customerId, fee);
    c.endDate = new Date(c.endDate); c.endDate.setUTCFullYear(c.endDate.getUTCFullYear() + 1);
    await this.contracts.save(c);
    await this.audit.write({ action: 'RENEWED', contractId: c.id, actorId, fee });
    return { contract: c, fee };
  }
}
```

## Existing Tests

```ts
it.each([
  ['MONTHLY', 5700], // 100000 * 5% + 14% VAT
  ['ANNUAL', 2280],
  ['GOVERNMENT', 0],
])('calculates EG %s fee', async (type, fee) => {
  const c = contract({ type, country: 'EG', complianceApproved: true, amountMinor: 100000 });
  const { service, payments, contracts, audit } = setup(new Date('2026-12-01'));
  await expect(service.renew(c, 'u1')).resolves.toEqual({ contract: c, fee });
  expect(payments.charge).toHaveBeenCalledWith(c.customerId, fee);
  expect(payments.charge.mock.invocationCallOrder[0]).toBeLessThan(contracts.save.mock.invocationCallOrder[0]);
  expect(contracts.save.mock.invocationCallOrder[0]).toBeLessThan(audit.write.mock.invocationCallOrder[0]);
});

it('requires government compliance', async () => {
  const { service } = setup(new Date('2026-12-01'));
  await expect(service.renew(contract({ type: 'GOVERNMENT', complianceApproved: false }), 'u1'))
    .rejects.toThrow('COMPLIANCE_REQUIRED');
});

it('rejects before notice window', async () => {
  const { service } = setup(new Date('2026-01-01'));
  await expect(service.renew(contract({ type: 'ANNUAL', endDate: new Date('2026-12-31') }), 'u1'))
    .rejects.toThrow('TOO_EARLY');
});
```

`contract()` و`setup()` test builders عادية مطلوب منك تكملها بالقيم الافتراضية والـJest mocks.

## Constraints والمهمة

- حافظ على error precedence وترتيب I/O والـrounding.
- خلّي القواعد قابلة للاختبار والتغيير، وإنت اختار شكل التصميم وبرره.
- أضف tests للـcancelled، non-EG، end-of-month/leap-year، وفشل payment.
- ما تصلحش transaction/outbox ضمن الـkata؛ سجّلها كـrisk.

## تسليمك

ابعت implementation والtests وPR description تشرح فيها boundaries والـtrade-offs من غير الاكتفاء بأسماء patterns. المراجعة حسب [PR Review Rubric](./PR_REVIEW_RUBRIC.md).

الحل في [solutions/04-contract-renewal-solution.md](./solutions/04-contract-renewal-solution.md).
