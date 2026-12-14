# Store database setup

Verified on 2026-12-13 in Muse's workspace.

## Create the user and database

Run this in pgAdmin Query Tool while connected as `postgres`:

```sql
CREATE USER store WITH PASSWORD 'store';
CREATE DATABASE store OWNER store;
```

Then connect to the new `store` database as user `store` and run `database/schema.sql` once.

## Verified result

- Tables created: `categories`, `suppliers`, `products`
- Seed rows: 2 categories, 2 suppliers, 2 products
- Products:
  - Lenovo IdeaPad 5 — price 32000, stock 6, category Laptops, supplier Delta Computers
  - USB-C hub — price 850, stock 40, category Accessories, supplier Nile Tech

## Spring datasource for the next step

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/store
spring.datasource.username=store
spring.datasource.password=store
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
```
