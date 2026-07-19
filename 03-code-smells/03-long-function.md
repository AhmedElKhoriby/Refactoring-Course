# Topic 3 — Long Function

## الفكرة

الطول علامة، لكن المشكلة الحقيقية غالبًا مراحل متعددة، مستويات abstraction مخلوطة، أو local state صعب تتبعه. function طويلة خطية وواضحة ممكن تكون أحسن من 15 helper مبهم.

## Bad Code

```ts
async generateReport(filters: Filters) {
  const rows = await this.sales.find(filters);
  let total = 0;
  const items = [];
  for (const row of rows) {
    const net = row.price * row.quantity - row.discount;
    total += net;
    items.push({ label: `${row.sku} - ${row.name}`, net });
  }
  items.sort((a, b) => b.net - a.net);
  return { generatedAt: new Date(), total, items };
}
```

## دورك قبل الإجابة

قسّم الدالة لمراحل بلغتك: I/O، mapping، aggregation، sorting، presentation. أنهي local state أصعب في التتبع؟ هل طولها الحالي وحده كفاية للحكم؟ واذكر حالة أداء تخليك ترفض pipeline المقترحة.

## Senior Review

- **صح:** حددت mixed abstraction وmutable accumulator، مش line count فقط.
- **ناقص:** تجاهلت إن `label` formatting concern مختلفة عن net calculation.
- **افتراض غلط:** methods أقصر أو `map/reduce` أنظف تلقائيًا.
- **روائح مرتبطة:** Mutable Data في `total/items`، وLoops، وربما Feature Envy لو الحساب يقرأ تفاصيل SaleRow كثيرة.

## الخطوات والـFinal Code

```ts
const toReportItem = (row: SaleRow): ReportItem => ({
  label: `${row.sku} - ${row.name}`,
  net: row.price * row.quantity - row.discount,
});

async generateReport(filters: Filters) {
  const rows = await this.sales.find(filters);
  const items = rows.map(toReportItem).sort((a, b) => b.net - a.net);
  return {
    generatedAt: new Date(),
    total: items.reduce((sum, item) => sum + item.net, 0),
    items,
  };
}
```

فصلنا mapping عن orchestration وأزلنا mutable accumulator. لكن sorting mutates array الجديدة وده مقبول هنا. trade-off: reduce pass إضافي؛ لو ملايين rows، الأداء يغيّر القرار.

## تحليل الخطوات

Extract `toReportItem` فصل transformation pure وحسّن الاختبار مقابل قفزة اسمية؛ مبرر لأن concept واضح. `map` أزال mutation المشتركة لكنه خصص array. `reduce` للtotal وضح aggregation، لكن pass إضافي يجعل الحكم context-dependent. لم نستخرج `sortItems` لأن اسمه لن يضيف معنى حاليًا.

## Before vs After وفي NestJS

Before مراحل calculation/formatting متشابكة. After pure unit سهلة الاختبار. في service كبيرة استخرج حسب business steps، مش `part1/part2`.

## تمرين

قسّم checkout function فيها validate stock، calculate، reserve، save، notify. حدد إيه pure وإيه I/O.

## Solution

استخرج `calculateOrder` pure، وخلي orchestration مرتبة: validate/reserve/save/notify حسب العقد. متفصلش كل repository call في method بلا اسم business.

## الخلاصة

قلّل الحمل الذهني ووحّد مستوى abstraction؛ عدد السطور مؤشر مش قانون.
