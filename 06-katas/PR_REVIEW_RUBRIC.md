# Senior PR Review Rubric للـCoding Katas

لما تبعت حل Kata، المراجعة مش هتقارنه بالـsolution file حرفيًا. هتبدأ بفهم approach بتاعك، وبعدها التقييم ده:

| المحور | أسئلة المراجعة |
|---|---|
| Correctness | هل كل requirements والـedge cases متحققة؟ هل error precedence وside effects ثابتة؟ |
| Readability | هل أسماء الـdomain والـcontrol flow مفهومة من غير شرح خارجي؟ |
| Maintainability | هل تغيير rule واحدة localized، ولا هينتشر؟ هل الـabstractions لها سبب؟ |
| Testability | هل tests تحمي behavior والحدود، ولا private implementation؟ |
| Coupling | هل dependencies ظاهرة ومحدودة؟ هل framework/ORM تسرب للـdomain بلا داعي؟ |
| Cohesion | هل كل function/module تجمع حاجات بتتغير لنفس السبب؟ |
| Over-engineering | هل أضفت patterns/classes/generics لمشكلة متخيلة؟ هل حل أبسط كان كفاية؟ |
| Regressions | إيه السلوك اللي ممكن يكون اتغير ضمنيًا: ordering، errors، timing، mutation، queries؟ |

## شكل الـreview اللي هتاخده

1. **ملخص approach بتاعك** علشان نتأكد إننا فاهمينه صح.
2. **اللي عملته كويس** بأمثلة محددة من الكود.
3. **المشاكل حسب severity:** blocker، مهم، تحسين اختياري.
4. **افتراضات محتاجة challenge** وأي over-engineering أو under-engineering.
5. **Possible regressions** والtests الناقصة.
6. **اقتراح أصغر next step** بدل rewrite لحلك.
7. بعد النقاش، **Experienced Engineer Approach** ومقارنة trade-offs، مش إعلان “حل وحيد صحيح”.

## قبل التسليم

- [ ] كل existing tests خضرا وأضافت tests للحالات الناقصة.
- [ ] كتبت السلوك اللي حافظت عليه.
- [ ] شرحت اختيار design واحد ورفض بديل واحد على الأقل.
- [ ] فرّقت بين refactoring وأي bug fix اكتشفته.
- [ ] ذكرت risk واحدة باقية بدل ادعاء إن التصميم مثالي.

