# نقل مشروع المخزن إلى اللابتوب

## 1. فك ضغط المشروع

نزّل ملف `store-spring-step-01.zip` وفك ضغطه في مكان ثابت، مثل:

```text
Documents\store-spring
```

## 2. إنشاء مستخدم وقاعدة بيانات في pgAdmin

1. افتح pgAdmin واتصل بالسيرفر بالمستخدم `postgres`.
2. افتح Query Tool على قاعدة بيانات `postgres`.
3. شغّل:

```sql
CREATE USER store WITH PASSWORD 'store';
CREATE DATABASE store OWNER store;
```

لو ظهر خطأ يقول إن المستخدم أو قاعدة البيانات موجودين أصلًا، لا تحذف شيئًا؛ تحقق أولًا من وجود قاعدة بيانات `store`.

## 3. الاتصال بقاعدة البيانات بالمستخدم store

1. في pgAdmin اضغط بزر الفأرة الأيمن على `Servers` ثم اختر `Register` ثم `Server`.
2. في تبويب `General` اكتب الاسم: `Store Local`.
3. في تبويب `Connection` اكتب:
   - Host name/address: `localhost`
   - Port: `5432`
   - Maintenance database: `store`
   - Username: `store`
   - Password: `store`
4. اضغط `Save` ثم اتصل بالسيرفر الجديد.

## 4. تشغيل schema.sql مرة واحدة

1. افتح `Store Local` ثم `Databases` ثم `store`.
2. اضغط بزر الفأرة الأيمن على `store` واختر `Query Tool`.
3. افتح ملف `database\schema.sql` من داخل مجلد المشروع.
4. اضغط `F5` للتنفيذ.

لا تشغّل الملف مرة ثانية؛ لأن الجداول ستكون موجودة وسيظهر خطأ.

## 5. التحقق

من داخل قاعدة بيانات `store` افتح:

```text
Schemas > public > Tables
```

يجب أن تجد:

- `categories`
- `suppliers`
- `products`

ويمكنك تشغيل الاستعلام التالي في Query Tool:

```sql
select 'categories' as table_name, count(*) from categories
union all
select 'suppliers', count(*) from suppliers
union all
select 'products', count(*) from products;
```

النتيجة المتوقعة: صفان في كل جدول.

## ملحوظة عن نقل باقي المشروع

الملف المضغوط الحالي يحتوي خطوة قاعدة البيانات فقط. عند اكتمال مشروع Spring، الأفضل نقل الكود عبر GitHub باستخدام `git clone` أول مرة ثم `git pull` بعد كل تحديث، لأن التسليم نفسه يحتاج رابط Repository وكل خطوة في Commit مستقل.
