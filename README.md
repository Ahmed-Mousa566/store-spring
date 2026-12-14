# Store API (10-store)

Java Spring Boot REST API for the store project: categories, suppliers and products,
with full CRUD for each entity plus sell/restock stock operations and
products-by-category / products-by-supplier queries (19 endpoints).

The database schema and seed data come from the course repository
(`project/10-store/schema.sql`); see `database/schema.sql` and `database/REQUIREMENTS.md`.

## Stack

- Java 21, Spring Boot 4.1.2
- Spring Web MVC, Spring Data JPA (Hibernate), Bean Validation
- PostgreSQL
- springdoc-openapi (Swagger UI)

## Database setup

Create the database user and database in pgAdmin (run each statement separately):

```sql
CREATE USER store WITH PASSWORD 'store';
CREATE DATABASE store OWNER store;
```

Then connect to the `store` database and run `database/schema.sql` once.
It creates `categories`, `suppliers` and `products` with two seed rows each.

## Run

```bash
./mvnw spring-boot:run
```

The app runs on port **8081** (8080 was already used on the development laptop)
and validates the entity mapping against the database with
`spring.jpa.hibernate.ddl-auto=validate`, so it fails to start if a mapping is wrong.

- API base: `http://localhost:8081/api`
- Swagger UI: `http://localhost:8081/swagger-ui.html`

## Endpoints

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/categories` | includes `productCount` and `totalStockValue` |
| GET | `/api/categories/{id}` | 404 if missing |
| POST | `/api/categories` | 201, duplicate name 409, blank name 400 |
| PUT | `/api/categories/{id}` | duplicate name 409 |
| DELETE | `/api/categories/{id}` | 204, still has products 409 |
| GET | `/api/categories/{id}/products` | 404 if category missing |
| GET | `/api/suppliers` | |
| GET | `/api/suppliers/{id}` | 404 if missing |
| POST | `/api/suppliers` | 201, duplicate name 409, missing name/city 400 |
| PUT | `/api/suppliers/{id}` | duplicate name 409 |
| DELETE | `/api/suppliers/{id}` | 204, still has products 409 |
| GET | `/api/suppliers/{id}/products` | 404 if supplier missing |
| GET | `/api/products` | includes category/supplier names |
| GET | `/api/products/{id}` | 404 if missing |
| POST | `/api/products` | 201, body has `categoryId` and `supplierId` |
| PUT | `/api/products/{id}` | price cannot change by more than half (409) |
| DELETE | `/api/products/{id}` | 204 |
| POST | `/api/products/{id}/sell` | `quantity` 1–1000, cannot exceed stock (409) |
| POST | `/api/products/{id}/restock` | `quantity` 1–1000 |

Errors return a JSON body with `status`, `error`, `message`, `fields`
(for validation errors) and `timestamp`.

## Business rules

- No two categories, suppliers or products share the same name (409).
- A category or supplier that still has products cannot be deleted (409).
- You cannot sell more than the available stock (409).
- A product price cannot change by more than half in one update (409).
- Category responses compute `productCount` and `totalStockValue`
  (sum of `price × stock`).

## Testing the API

- `requests.http` — every endpoint plus an error case for each (REST Client / IntelliJ).
- `postman_collection.json` — the same requests as a Postman collection
  (variable `baseUrl` = `http://localhost:8081`).
