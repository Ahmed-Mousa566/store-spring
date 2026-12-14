# الخطوة 2: هيكل مشروع Spring والـ Entities

دي خطوة محضّرة مسبقًا، ما تنفذهاش قبل ما تخلّص خطوة الداتابيز على اللابتوب.

## قبل ما تبدأ

1. اعمل اتصال **Store Local** في pgAdmin بالمستخدم `store` على Database اسمها `store`.
2. شغّل `database/schema.sql` مرة واحدة بس من Query Tool على Database `store`.
3. اتأكد إن الجداول `categories` و`suppliers` و`products` موجودة، وكل جدول فيه صفين.

لو أي خطوة من دول لسه ما خلصتش، كمّلها الأول وابعت Screenshot، وما تشغّلش المشروع قبلها؛ لأن `ddl-auto=validate` هيوقف التشغيل لو الجداول مش موجودة.

## إيه اللي في الخطوة دي؟

- `pom.xml`: نفس إصدارات وDependencies مثال Eventia بتاع الكورس (Spring Boot 4.1.2 وJava 21)، بس باسم مشروعنا `store`.
- `StoreApplication.java`: نقطة بداية تشغيل المشروع.
- `model/Category.java`: يقابل جدول `categories`، و`name` طوله 60 زي `schema.sql`.
- `model/Supplier.java`: يقابل جدول `suppliers`، و`phone` طوله 20 و`city` طوله 60.
- `model/Product.java`: يقابل جدول `products`؛ و`category_id` و`supplier_id` بقوا علاقتين `@ManyToOne`، و`price` و`stock` أرقام صحيحة إجبارية.
- `application.properties`: بيتصل بـ Database `store` على `localhost:5432`، و`ddl-auto=validate` يعني Spring هيتأكد إن الـ Entities مطابقة للجداول ومش هيعدّل الداتابيز.
- `.gitignore`: مهم جدًا؛ بيستبعد فولدر `postgresql19` اللي جواه برنامج PostgreSQL على اللابتوب، عشان ما يترفعش مع الكود على GitHub.

لسه ما اتعملش: Repositories وServices وControllers وDTOs والـ CRUD والبيع والتوريد وPostman. دي الخطوات اللي بعد كده، كل Entity لوحدها.

## التشغيل بعد فك الضغط

فك ضغط `store-spring-step-02.zip` في الفولدر اللي فوق فولدر المشروع على اللابتوب:

```text
G:\matrial\SL\project
```

الملف المضغوط جواه فولدر اسمه `store-spring` أصلًا، فكده هيندمج مع فولدر المشروع الموجود بدل ما يعمل فولدر `store-spring` جوه `store-spring`.

وافق على استبدال الملفات اللي بنفس الاسم لو ظهر سؤال، وما تمسحش فولدر `postgresql19`.

من داخل فولدر المشروع شغّل:

```powershell
.\mvnw.cmd spring-boot:run
```

أول تشغيل هيحتاج Java 21 وإنترنت عشان Maven ينزّل الـ Dependencies. لو المشروع قام من غير Error، يبقى الـ Mapping مطابق للجداول. لو ظهر Error، ابعت Screenshot أو نص الخطأ وما تغيّرش حاجة؛ هنصلّحه خطوة بخطوة.

ملحوظة: الخطوة دي اتجهزت بنفس نمط مثال Eventia واتقارنت عمود بعمود مع `schema.sql`، لكنها ما اتشغّلتش فعليًا في مساحة شغل Muse لأنه مفيهاش Java؛ أول تشغيل حقيقي هيكون على اللابتوب.
