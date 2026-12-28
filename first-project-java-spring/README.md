# First-Project-Java-Spring

Author: Hlib Kramarenko, 76984

## Description

This is my first Spring Boot application. It has one controller with two pages:

- `/` returns simple text. The method uses `@ResponseBody`, so the text goes directly to the browser.
- `/greeting` returns an HTML page (view) with a greeting and a picture. The name comes from the `name` parameter in the address. If there is no name, the page shows "Hello, World!".

## Technologies

- Java 21 (the project is compiled for Java 17)
- Spring Boot 3.5.16
- Spring Web
- Thymeleaf
- Lombok (added as a dependency)
- Maven

## How to run

1. Open this folder in IntelliJ IDEA and wait for Maven.
2. Set the project SDK to Java 21.
3. Run `FirstProjectJavaSpringApplication`.
4. Open http://localhost:8080/

## Use cases

### 1. Text from the controller

http://localhost:8080/

![Text from the controller](screenshots/hello.png)

### 2. Page with a greeting

http://localhost:8080/greeting?name=Vistula

![Greeting page](screenshots/greeting.png)
