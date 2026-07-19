# Topic 6 — Mutable Data

## الفكرة

لما object تتعدل من أماكن كتير، النتيجة تعتمد على ترتيب غير واضح وinvariants ممكن تتكسر مؤقتًا. Mutation مش شر مطلق؛ المهم ownership وحدود التغيير.

## Bad Code

```ts
function applyDiscount(order: Order) { order.total *= 0.9; }
function addTax(order: Order) { order.total *= 1.14; }
function finalize(order: Order) { order.status = 'FINAL'; order.total = Math.round(order.total); }
```

مين ينادي إيه الأول؟ وإعادة `applyDiscount` تعمل إيه؟

## الخطوات والـFinal Code

```ts
function priceOrder(order: Readonly<Order>): PricedOrder {
  const discounted = order.customerType === 'VIP' ? order.subtotal * 0.9 : order.subtotal;
  return { ...order, total: Math.round(discounted * 1.14), status: 'FINAL' };
}
```

جمعنا invariant في transition واحدة ورجعنا value جديدة. trade-off allocations أكتر ونسخ object؛ غير مؤثر غالبًا، لكن hot loops محتاجة قياس. Entity داخل transaction ممكن تستخدم controlled mutation كويس.

## Before vs After وفي NestJS

Before ترتيب callers جزء مخفي من contract. After input ثابت وoutput واضح. متعدّلش DTO shared بين Pipes/Interceptors من غير اتفاق؛ استخدم transformed object واضحة.

## تمرين

حوّل function بتعمل `user.roles.push(role)` و`updatedAt=` لـtransition تمنع duplicate role.

## Solution

`assignRole(user, role, now)` تتحقق من الوجود وترجع `{...user, roles:[...user.roles,role], updatedAt:now}` أو نفس user حسب contract. اختبر idempotency.

## الخلاصة

المشكلة مش mutation نفسها؛ المشكلة mutation بلا owner أو invariant أو ترتيب واضح.

