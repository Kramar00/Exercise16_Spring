# Exercise 16 - First two Spring Framework apps

Author: Hlib Kramarenko, 76984

## 1. first-project-java-spring

Simple Spring MVC app with Thymeleaf.

- http://localhost:8080/ - returns plain text (`@ResponseBody`)
- http://localhost:8080/greeting?name=Vistula - returns the `greeting.html` view

## 2. First-Rest-Api-Spring

REST API for products with Swagger, Spring Data JPA and H2 database.

| Method | URL | Status |
|---|---|---|
| POST | /api/v1/products | 201 |
| GET | /api/v1/products | 200 |
| GET | /api/v1/products/{id} | 200 or 404 |
| PUT | /api/v1/products/{id} | 200 or 404 |
| DELETE | /api/v1/products/{id} | 204 or 404 |

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- API docs: http://localhost:8080/v3/api-docs
- H2 console: http://localhost:8080/console (JDBC URL: `jdbc:h2:mem:testdb`, user: `sa`, empty password)

## Why does ProductService work with an empty ProductRepository?

`ProductRepository` extends `JpaRepository`, so it inherits the methods `save`, `findById`, `findAll` and `deleteById`. When the app starts, Spring Data JPA creates an object that implements this interface and gives it to `ProductService`. Hibernate then makes the SQL queries for us.

## How to run

Open one project folder in IntelliJ IDEA, wait for Maven, and run the class with the `main` method. Both apps use port 8080, so run only one at a time.
