# الخطوة 5: CRUD المنتجات + sell/restock (Products)

قبل ما تبدأ: وقّف المشروع لو لسه شغال بـ **Ctrl + C** في نافذة PowerShell اللي شغّال فيها، واختار **Y** لو سألك `Terminate batch job`.

## إيه اللي اتعمل في الخطوة دي؟

نفس نمط الأقسام والموردين بالظبط، ودي آخر مجموعة endpoints في المتطلبات:

- `service/ProductService.java`: منطق الـ CRUD والقواعد: مفيش منتجين بنفس الاسم (409)، البيع بأكتر من المخزون ممنوع (409)، والسعر ميتغيّرش أكتر من النص مرة واحدة لا زيادة ولا نقص (409) — المقارنة في الـ service قبل الـ save زي الـ hint.
- `web/ProductController.java`: endpoints تحت `/api/products`، ومعاها `POST /api/products/{id}/sell` و`POST /api/products/{id}/restock`.
- `GET /api/categories/{id}/products` و`GET /api/suppliers/{id}/products`: اتضافوا في CategoryController وSupplierController، ولو الـ id مش موجود بيرجعوا 404.
- `web/dto/CreateProductRequest.java`: الاسم مطلوب، السعر أكبر من صفر، الـ stock صفر أو أكتر، و`categoryId` و`supplierId` مطلوبين — ولو بعت id قسم أو مورد مش موجود بيرجع 404.
- `web/dto/QuantityRequest.java`: الـ quantity من 1 لـ 1000.
- `web/dto/ProductDto.java`: اللي بيرجع للمستخدم، وفيه اسم القسم والمورد جنب الـ ids.
- `exception/ProductNotFoundException.java`: بتتحول لـ 404 في الـ GlobalExceptionHandler.
- `repository/ProductRepository.java`: اتضاف له `existsByNameIgnoreCase`.

لسه ما اتعملش: الـ Postman collection (أو ملف `.http`) ورفع الريبو على GitHub — دي الخطوة الأخيرة.

## التركيب والتشغيل

فك ضغط `store-spring-step-05.zip` في `G:\matrial\SL\project` واختار الاستبدال، وبعدين:

```powershell
cd G:\matrial\SL\project\store-spring
.\mvnw.cmd spring-boot:run
```

المشروع شغال على Port **8081**. سيب نافذة التشغيل شغالة، وجرّب من المتصفح أو PowerShell تاني:

```text
http://localhost:8081/api/products
```

المفروض تشوف Lenovo IdeaPad 5 (سعره 32000، stock 6، قسم Laptops، مورد Delta Computers) وUSB-C hub (سعره 850، stock 40، قسم Accessories، مورد Nile Tech).

## التجربة من PowerShell تاني

```powershell
cd G:\matrial\SL\project\store-spring
curl.exe -i http://localhost:8081/api/products/999
```

المفروض **404**.

```powershell
'{"name":"Mouse","price":500,"stock":10,"categoryId":2,"supplierId":2}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/products -H "Content-Type: application/json" --data "@body.json"
curl.exe -i -X POST http://localhost:8081/api/products -H "Content-Type: application/json" --data "@body.json"
```

الأول **201** (خد بالك من الـ id اللي هيرجع، المفروض 3) والتاني **409** للتكرار. الأوامر اللي جاية مكتوبة على إن الـ id هو 3 — لو رجع رقم تاني، بدّله.

```powershell
'{"name":"Keyboard","price":900,"stock":5,"categoryId":999,"supplierId":2}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/products -H "Content-Type: application/json" --data "@body.json"
'{"name":"Keyboard","price":0,"stock":5,"categoryId":2,"supplierId":2}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/products -H "Content-Type: application/json" --data "@body.json"
```

الأول **404** لأن القسم 999 مش موجود، والتاني **400** ومعاه `fields` فيها `price`.

قاعدة السعر: الـ Mouse سعره 500، فأقصى زيادة مرة واحدة 750 وأقل سعر 250.

```powershell
'{"name":"Mouse","price":900,"stock":10,"categoryId":2,"supplierId":2}' | Out-File -Encoding ascii body.json
curl.exe -i -X PUT http://localhost:8081/api/products/3 -H "Content-Type: application/json" --data "@body.json"
'{"name":"Mouse","price":700,"stock":10,"categoryId":2,"supplierId":2}' | Out-File -Encoding ascii body.json
curl.exe -i -X PUT http://localhost:8081/api/products/3 -H "Content-Type: application/json" --data "@body.json"
```

الأول **409** لأن 900 زيادة أكتر من النص، والتاني **200** والسعر بقى 700.

البيع والتوريد:

```powershell
'{"quantity":4}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/products/3/sell -H "Content-Type: application/json" --data "@body.json"
'{"quantity":999}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/products/3/sell -H "Content-Type: application/json" --data "@body.json"
'{"quantity":0}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/products/3/sell -H "Content-Type: application/json" --data "@body.json"
'{"quantity":5}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/products/3/restock -H "Content-Type: application/json" --data "@body.json"
```

المفروض بالترتيب: **200** والـ stock بقى 6، وبعدين **409** لأنك بتبيع أكتر من المخزون، وبعدين **400** لأن الـ quantity لازم من 1 لـ 1000، وبعدين **200** والـ stock بقى 11.

منتجات القسم والمورد:

```powershell
curl.exe -i http://localhost:8081/api/categories/2/products
curl.exe -i http://localhost:8081/api/suppliers/999/products
```

الأول **200** وفيه USB-C hub والـ Mouse، والتاني **404**.

تنضيف المنتج التجريبي:

```powershell
curl.exe -i -X DELETE http://localhost:8081/api/products/3
curl.exe -i http://localhost:8081/api/products/3
```

الأول **204** والتاني **404**.

لو أي حاجة اختلفت، ابعت نص الرد زي ما هو.
