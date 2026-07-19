# Solution — Kata 4: Contract Renewal

الاختلاف له 3 أبعاد متكررة، فـpolicy objects مناسبة، لكن plain records/functions كفاية من غير Nest providers.

```ts
interface RenewalPolicy {
  noticeDays: number;
  feeRate: number;
  validate(contract: Contract): void;
}

const policies: Record<ContractType, RenewalPolicy> = {
  MONTHLY: { noticeDays: 7, feeRate: 0.05, validate() {} },
  ANNUAL: { noticeDays: 30, feeRate: 0.02, validate() {} },
  GOVERNMENT: {
    noticeDays: 60,
    feeRate: 0,
    validate(c) { if (!c.complianceApproved) throw new Error('COMPLIANCE_REQUIRED'); },
  },
};

function renewalFee(c: Contract, policy: RenewalPolicy): number {
  const fee = Math.round(c.amountMinor * policy.feeRate);
  return c.country === 'EG' && c.type !== 'GOVERNMENT'
    ? fee + Math.round(fee * 0.14)
    : fee;
}

async renew(c: Contract, actorId: string) {
  if (c.status === 'CANCELLED') throw new Error('CANCELLED');
  const policy = policies[c.type];
  policy.validate(c);
  const earliest = new Date(c.endDate);
  earliest.setUTCDate(earliest.getUTCDate() - policy.noticeDays);
  if (this.clock.now() < earliest) throw new Error('TOO_EARLY');
  const fee = renewalFee(c, policy);
  await this.payments.charge(c.customerId, fee);
  const nextEnd = new Date(c.endDate);
  nextEnd.setUTCFullYear(nextEnd.getUTCFullYear() + 1);
  c.endDate = nextEnd;
  await this.contracts.save(c);
  await this.audit.write({ action: 'RENEWED', contractId: c.id, actorId, fee });
  return { contract: c, fee };
}
```

المخاطر الباقية: payment ينجح وsave يفشل؛ محتاجة idempotency/saga أو تصميم دفع مختلف، وده behavior architecture خارج refactoring الحالي.

