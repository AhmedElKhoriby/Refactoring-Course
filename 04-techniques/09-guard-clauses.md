# Topic 9 — Replace Nested Conditional with Guard Clauses

## التقنية

اخرج الحالات الاستثنائية بدري علشان الـhappy path يبقى مسطح. أهم خطر هو تغيير error precedence لما أكتر من شرط غلط.

## Bad Code

```ts
function approve(user: User, request: Request) {
  if (request.status === 'PENDING') {
    if (user.active) {
      if (user.limit >= request.amount) return 'APPROVED';
      throw new Error('LIMIT');
    }
    throw new Error('INACTIVE');
  }
  throw new Error('STATUS');
}
```

## Tests والـFinal Code

```ts
it.each([
  [{ status: 'DONE' }, inactiveUser, 'STATUS'],
  [{ status: 'PENDING' }, inactiveUser, 'INACTIVE'],
])('preserves first error', (request, user, code) => {
  expect(() => approve(user as User, request as Request)).toThrow(code);
});
```

```ts
function approve(user: User, request: Request) {
  if (request.status !== 'PENDING') throw new Error('STATUS');
  if (!user.active) throw new Error('INACTIVE');
  if (user.limit < request.amount) throw new Error('LIMIT');
  return 'APPROVED';
}
```

الـhappy path واضح والنesting اختفى. trade-off returns/throws متعددة. لو nested structure بتشرح decision tree حقيقية، التسطيح مش لازم أفضل.

## NestJS وBefore vs After

في Guards، حافظ على نوع HttpException وترتيب validation علشان external behavior. متحولش كل clause لـmethod بلا معنى.

## تمرين

سطّح checkout فيه missing cart، empty cart، blocked user، وsuccess، مع الحفاظ على أول error.

## Solution

رتب clauses بنفس ترتيب القديم: cart existence، items، user status، ثم execute. اكتب combined-invalid case يثبت precedence.

## الخلاصة

Guard Clauses تبرز normal flow؛ اختبر ترتيب الأخطاء قبل الحركة.

