# Exercise 16 - First two Spring Framework apps

Author: Hlib Kramarenko, 76984

This repository has two projects. Each project has its own README with a description, technologies and screenshots:

1. [first-project-java-spring](first-project-java-spring/README.md) - simple Spring MVC app with Thymeleaf
2. [First-Rest-Api-Spring](First-Rest-Api-Spring/README.md) - REST API with Swagger and H2 database

Both apps use port 8080, so run only one at a time.

## Why does ProductService work with an empty ProductRepository?

`ProductRepository` extends `JpaRepository`, so it inherits the methods `save`, `findById`, `findAll` and `deleteById`. When the app starts, Spring Data JPA creates an object that implements this interface and gives it to `ProductService`. Hibernate then makes the SQL queries for us.
