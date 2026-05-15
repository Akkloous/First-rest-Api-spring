# First REST API Spring

## Description
This is a REST API application built with Spring Boot.
It allows you to create, read, update and delete products.

---

## Technologies Used
- Java
- Spring Boot
- Spring Data JPA
- H2 Database
- Swagger UI

---

## How to Run
1. Clone the repository
2. Open in IntelliJ
3. Run `FirstRestApiSpringApplication.java`
4. App starts on `http://localhost:8080`

---

## API Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/v1/products | Create a product |
| GET | /api/v1/products | Get all products |
| GET | /api/v1/products/{id} | Get product by id |
| PUT | /api/v1/products/{id} | Update a product |
| DELETE | /api/v1/products/{id} | Delete a product |

---

## Use Cases

### 1. Create a Product
**Method:** POST  
**URL:** `http://localhost:8080/api/v1/products`  
**Body:**
```json
{
    "name": "Alan"
}
```
**Response:** 201 Created
```json
{
    "id": 5,
    "name": "Alan"
}
```
![Create Product](screenshots/post.png)

---

### 2. Get All Products
**Method:** GET  
**URL:** `http://localhost:8080/api/v1/products`  
**Response:** 200 OK
```json
[
    {
        "id": 5,
        "name": "Alan"
    }
]
```
![Get All Products](screenshots/get-all.png)

---

### 3. Get Product by ID
**Method:** GET  
**URL:** `http://localhost:8080/api/v1/products/1`  
**Response:** 200 OK
```json
{
    "id": 5,
    "name": "Alan"
}
```
![Get Product by ID](screenshots/get-one.png)

---

### 4. Update a Product
**Method:** PUT  
**URL:** `http://localhost:8080/api/v1/products/1`  
**Body:**
```json
{
    "name": "Alan Antony",
    "id": 5
}
```
**Response:** 200 OK
```json
{
    "id": 5,
    "name": "Alan Antony"
}
```
![Update Product](screenshots/put.png)

---

### 5. Delete a Product
**Method:** DELETE  
**URL:** `http://localhost:8080/api/v1/products/1`  
**Response:** 204 No Content

![Delete Product](screenshots/delete.png)

---

### 6. Product Not Found Error
**Method:** GET  
**URL:** `http://localhost:8080/api/v1/products/999`  
**Response:** 404 Not Found
```json
{
    "message": "Product with 999 not found"
}
```
![Not Found Error](screenshots/error.png)

---

### 7. H2 Database Console
**URL:** `http://localhost:8080/console`  
**JDBC URL:** `jdbc:h2:mem:testdb`

![H2 Console](screenshots/h2.png)

---

## Swagger UI
**URL:** `http://localhost:8080/swagger-ui/index.html`

![Swagger UI](screenshots/swagger.png)