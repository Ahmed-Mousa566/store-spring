# الخطوة 4: CRUD الموردين (Suppliers)

قبل ما تبدأ: وقّف المشروع لو لسه شغال بـ **Ctrl + C** في نافذة PowerShell اللي شغّال فيها، واختار **Y** لو سألك `Terminate batch job`.

## إيه اللي اتعمل في الخطوة دي؟

نفس نمط الأقسام وEventia بالظبط:

- `repository/SupplierRepository.java`: فيه `existsByNameIgnoreCase` لقاعدة "مفيش موردين بنفس الاسم".
- `service/SupplierService.java`: منطق الـ CRUD، ومنع مسح مورد لسه عنده منتجات.
- `web/SupplierController.java`: endpoints تحت `/api/suppliers`.
- `web/dto/CreateSupplierRequest.java`: الاسم والمدينة مطلوبين، والتليفون اختياري بحد أقصى 20 حرف (الجدول نفسه سامح إنه يكون فاضي).
- `web/dto/SupplierDto.java`: اللي بيرجع للمستخدم.
- `exception/SupplierNotFoundException.java`: بتتحول لـ 404 في الـ GlobalExceptionHandler.
- `repository/ProductRepository.java`: اتضاف له `findBySupplierId` و`existsBySupplierId`.

لسه ما اتعملش: Products وsell/restock ومنتجات القسم/المورد والـ Postman.

## التركيب والتشغيل

فك ضغط `store-spring-step-04.zip` في `G:\matrial\SL\project` واختار الاستبدال، وبعدين:

```powershell
cd G:\matrial\SL\project\store-spring
.\mvnw.cmd spring-boot:run
```

المشروع شغال على Port **8081**. سيب نافذة التشغيل شغالة، وجرّب من المتصفح أو PowerShell تاني:

```text
http://localhost:8081/api/suppliers
```

المفروض تشوف Delta Computers وNile Tech.

## التجربة من PowerShell تاني

```powershell
cd G:\matrial\SL\project\store-spring
curl.exe -i http://localhost:8081/api/suppliers/999
```

المفروض **404**.

```powershell
'{"name":"Cairo Components","phone":"01001234567","city":"Cairo"}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/suppliers -H "Content-Type: application/json" --data "@body.json"
curl.exe -i -X POST http://localhost:8081/api/suppliers -H "Content-Type: application/json" --data "@body.json"
```

الأول **201** والتاني **409** للتكرار.

```powershell
'{"name":"No City Co","phone":"0100"}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:8081/api/suppliers -H "Content-Type: application/json" --data "@body.json"
curl.exe -i -X DELETE http://localhost:8081/api/suppliers/1
```

الأول **400** ومعاه `fields` فيها `city`، والتاني **409** لأن المورد لسه عنده منتج.

لو أي حاجة اختلفت، ابعت نص الرد زي ما هو.
