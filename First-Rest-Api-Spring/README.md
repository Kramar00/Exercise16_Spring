# First-Rest-Api-Spring

Author: Hlib Kramarenko, 76984

## Description

This is a REST API for products. It has no frontend. The client can create, read, update and delete products. The data is saved in the H2 database, which works in memory, so it is empty after every restart.

| Method | URL | What it does | Status |
|---|---|---|---|
| POST | /api/v1/products | create a product | 201 |
| GET | /api/v1/products | find all products | 200 |
| GET | /api/v1/products/{id} | find one product | 200 or 404 |
| PUT | /api/v1/products/{id} | update a product | 200 or 404 |
| DELETE | /api/v1/products/{id} | delete a product | 204 or 404 |

## Technologies

- Java 21 (the project is compiled for Java 17)
- Spring Boot 3.5.16
- Spring Web
- Spring Data JPA and Hibernate
- H2 Database
- Swagger UI (springdoc-openapi 2.9.0)
- Spring Boot DevTools
- Maven

## Main classes

- `ProductController` - receives HTTP requests and sends responses
- `ProductService` - contains the logic of the application
- `ProductRepository` - saves and reads data from the database
- `Product` - the entity, it is a table in the database
- `ProductRequest`, `UpdateProductRequest`, `ProductResponse` - data in requests and responses
- `ProductMapper` - changes a request into a product and a product into a response
- `ProductExceptionAdvisor` - returns status 404 and a message when the product does not exist
- `OldProductRepository` - the old version with a HashMap, it is not used now

## How to run

1. Open this folder in IntelliJ IDEA and wait for Maven.
2. Set the project SDK to Java 21.
3. Run `FirstRestApiSpringApplication`.
4. Open http://localhost:8080/swagger-ui/index.html

H2 console: http://localhost:8080/console (JDBC URL: `jdbc:h2:mem:testdb`, user: `sa`, empty password)

## Use cases

### 1. Swagger UI with all endpoints

![Swagger UI](screenshots/swagger.png)

### 2. Create a product (POST)

![Create a product](screenshots/post.png)

### 3. Update a product (PUT)

![Update a product](screenshots/put.png)

### 4. The updated product in the H2 database

![Product in the database](screenshots/database.png)

### 5. Delete a product (DELETE)

![Delete a product](screenshots/delete.png)

### 6. The product does not exist

![Product not found](screenshots/not-found.png)
