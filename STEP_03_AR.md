# الخطوة 3: CRUD الأقسام (Categories)

قبل ما تبدأ: وقّف المشروع لو لسه شغال بـ **Ctrl + C** في PowerShell.

## إيه اللي اتعمل في الخطوة دي؟

نفس نمط مثال Eventia بتاع الكورس (controller / service / repository + DTOs):

- `repository/CategoryRepository.java`: فيه `existsByNameIgnoreCase` عشان قاعدة "مفيش قسمين بنفس الاسم".
- `repository/ProductRepository.java`: هيستخدم بعدين في المنتجات، ودلوقتي بيتحسب بيه عدد منتجات القسم وقيمة مخزونه، وبيتمنع مسح قسم لسه فيه منتجات.
- `service/CategoryService.java`: منطق الـ CRUD كله هنا، مش في الـ controller.
- `web/CategoryController.java`: endpoints تحت `/api/categories`.
- `web/dto/CreateCategoryRequest.java`: الاسم مطلوب وبحد أقصى 60 حرف.
- `web/dto/CategoryDto.java`: اللي بيرجع للمستخدم: `id` و`name` و`productCount` و`totalStockValue` (المحسوب المطلوب: مجموع السعر × الكمية لكل منتج في القسم).
- `web/GlobalExceptionHandler.java` + `web/dto/ErrorResponse.java`: بيحوّلوا الأخطاء لردود واضحة: 400 للـ validation ومعاه الـ fields، و404 لو الـ id مش موجود، و409 لو الاسم مكرر أو القسم لسه فيه منتجات.
- `exception/`: `CategoryNotFoundException` و`DuplicateNameException` و`ConflictException`.

لسه ما اتعملش: Suppliers وProducts وsell/restock والـ Postman. دي الخطوات اللي بعد كده.

## التركيب والتشغيل

فك ضغط `store-spring-step-03.zip` في `G:\matrial\SL\project` (الملف جواه فولدر `store-spring` فهيندمج مع المشروع)، أو انسخ محتواه بنفس طريقة robocopy لو فكيته في مكان تاني. ما تمسحش فولدر `postgresql19`.

ملحوظة: `server.port` بقى **8081** في `application.properties` لأن Port 8080 مستخدم عندك من NI ApplicationWebServer.

من داخل فولدر المشروع شغّل:

```powershell
.\mvnw.cmd spring-boot:run
```

## التجربة

افتح في المتصفح:

```text
http://localhost:8081/api/categories
```

المفروض تشوف القسمين الجاهزين، وكل واحد معاه `productCount` و`totalStockValue`:
- Laptops: منتج واحد، قيمته 32000 × 6 = 192000
- Accessories: منتج واحد، قيمته 850 × 40 = 34000

أو من PowerShell تاني (والمشروع شغال):

```powershell
curl.exe http://localhost:8081/api/categories
curl.exe http://localhost:8081/api/categories/1
curl.exe http://localhost:8081/api/categories/999
```

آخر واحد المفروض يرجع **404** برسالة واضحة.

تجربة الإضافة والتكرار والـ validation (استخدم ملف JSON عشان علامات التنصيص في PowerShell ما تلخبطش):

```powershell
'{"name":"Monitors"}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/categories -H "Content-Type: application/json" --data "@body.json"
```

المفروض يرجع **201**. شغّل نفس الأمر تاني، المفروض يرجع **409** لأن الاسم بقى موجود.

```powershell
'{"name":""}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/categories -H "Content-Type: application/json" --data "@body.json"
```

المفروض يرجع **400** ومعاه `fields` فيها `name`.

مسح قسم لسه فيه منتجات (المفروض **409**):

```powershell
curl.exe -i -X DELETE http://localhost:8081/api/categories/1
```

لو أي حاجة طلعت مختلفة، ابعت نص الرد أو الخطأ زي ما هو وما تغيّرش حاجة؛ هنصلّحها خطوة بخطوة.
