# الخطوة 6: ملفات التسليم (Postman + README)

دي آخر خطوة في الكود. الـ API نفسه خلص واتجرّب كله على اللابتوب:
الأقسام والموردين والمنتجات وsell/restock ومنتجات القسم والمورد،
بحالات النجاح والخطأ (201 و204 و400 و404 و409).

## إيه اللي اتضاف؟

- `requests.http`: كل الـ 19 endpoint ومعاهم حالة خطأ لكل واحد (40 request).
  بيشتغل من VS Code بإضافة REST Client أو من IntelliJ.
- `postman_collection.json`: نفس الـ requests كـ Postman collection جاهزة للاستيراد،
  ومتغير `baseUrl` مضبوط على `http://localhost:8081`.
- `README.md`: شرح المشروع وطريقة تشغيل الداتابيز والتطبيق وجدول الـ endpoints والقواعد.
- `.gitignore`: اتضاف له `body.json` بتاع تجارب curl.

## التركيب

فك ضغط `store-spring-step-06.zip` في `G:\matrial\SL\project` واختار الاستبدال.
مفيش كود Java جديد، فمش لازم تعيد تشغيل المشروع عشان الخطوة دي.

## اللي فاضل للتسليم

1. ريبو GitHub: المشروع يترفع وكل خطوة في commit لوحدها.
   قبل الرفع نتأكد إن `postgresql19/` و`postgresql/` وملف تثبيت PostgreSQL
   و`target/` و`body.json` بره الـ Git (الـ `.gitignore` مجهزهم).
2. تسجيل الفريق والمشروع في الفورم لما الدكتور ينزله.
3. لينك الريبو + ملف الـ Postman (أو `requests.http`) هما التسليم.
