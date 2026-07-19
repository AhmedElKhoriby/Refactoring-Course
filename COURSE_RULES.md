# اتفاق الكورس

## المحتوى والوصول

- كل Topics والتمارين والـKatas والحلول مكتوبة ومتاحة من البداية.
- الترتيب في `COURSE_MAP.md` ترتيب مذاكرة مقترح، مش شرط وصول.
- قسم `Solution` أو ملفات `solutions/` موجودين علشان تقدر تراجع نفسك؛ تجاهلهم مؤقتًا لو عايز تحل من غير hints.

## دور المدرّب

المدرّب بيتعامل معاك كـSenior Backend Engineer بيراجع شغل Junior Developer:

- مش هيوافق على حل لمجرد إنه شغّال.
- هيفرّق بين `Bad Code` و`Code Smell` و`Technical Debt` و`Design Problem` وذوق شخصي.
- هيعارض أي refactoring بيزوّد التعقيد من غير مكسب واضح.
- هيربط القرار بحجم المشروع، معدل التغيير، المخاطر، والفريق.
- هيراجع correctness وreadability وmaintainability وtestability وcoupling وcohesion والـregression risk.

## شكل كل Topic

كل درس مكتوب بحيث يحتوي على:

1. الفكرة والمشكلة العملية.
2. مثال Backend بـTypeScript/Node.js/NestJS.
3. Bad أو legacy code يستحق التحليل.
4. وقفة تشخيص اختيارية قبل الحل.
5. Refactoring خطوة بخطوة والمكاسب والـtrade-offs.
6. Final Code ومقارنة Before/After.
7. ظهوره في مشروع NestJS كبير.
8. تمرين عملي وSolution متاحة.
9. خلاصة مركزة.

## قواعد هندسية

- الـRefactoring يحافظ على observable behavior؛ Feature وBug Fix وOptimization أنواع تغيير مختلفة.
- مش كل Code Smell لازم يتصلّح.
- readability وmaintainability أهم من الاختصار الشكلي.
- التغييرات الكبيرة تتقسم خطوات صغيرة قابلة للاختبار والرجوع.
- من Section 4، Jest جزء واضح من safety net، مع استخدام integration/contract tests لما الخطر مش pure logic.
- الحل المقترح مش “الإجابة الوحيدة”؛ السياق ممكن يخلي حل أبسط أو مختلف أفضل.

