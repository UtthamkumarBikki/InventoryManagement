# VIDEO DEMONISTRATION:
https://www.loom.com/share/f20e0538e7ef470d9eb2bb9ad67b85e2?sid=dfe11a2a-efc0-48f6-971d-bd6e60cdcadc



# Inventory Management System (Spring Boot REST API)

A lightweight backend service for managing products and stock levels in a warehouse.  
Built with **Java 17** and **Spring Boot 3.5.x**, connected to **MySQL** (with optional **H2 in-memory DB** for local testing).  
The project comes with interactive API docs powered by **Swagger / springdoc-openapi**.

---

## Features

### Product Operations
- Complete **CRUD** for products with fields:  
  `id`, `name`, `description`, `price`, `stockQuantity`, `lowStockThreshold`
- Input validation:
    - Product name cannot be blank
    - Negative values for price or stock are rejected
    - Meaningful error responses for invalid/missing data

### Stock Handling
- Endpoints to adjust stock levels:
    - `POST /products/{id}/stock/increase`
    - `POST /products/{id}/stock/decrease`
- Prevents decreasing stock below available quantity → returns `400 Bad Request`

### Low Stock Alerts
- `lowStockThreshold` can be configured per product
- Dedicated endpoint:
    - `GET /products/low-stock` → fetches all products falling below threshold

### API Docs
- Swagger UI available at:  
  `http://localhost:8080/swagger-ui.html`
- Try out endpoints directly in the browser without external tools

---

## Tech Stack

- **Java 17**
- **Spring Boot (Web, Data JPA)**
- **MySQL / H2 Database**
- **Lombok**
- **Springdoc OpenAPI (Swagger)**
- **JUnit 5 & Spring Boot Test**

---

## API Endpoints

### Products
- `POST /products` → create new product
- `GET /products` → list all products
- `GET /products/{id}` → fetch product by ID
- `PUT /products/{id}` → update product (via `ProductUpdateDTO`)
- `DELETE /products/{id}` → delete product

### Stock Management
- `POST /products/{id}/stock/increase` → `{ "amount": number }`
- `POST /products/{id}/stock/decrease` → `{ "amount": number }`
    - Returns **400** if reducing more than available

### Low Stock
- `GET /products/low-stock` → view products below threshold

---

Clean REST APIs with validation, error handling, and built-in API documentation.

