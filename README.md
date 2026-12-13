# Exercise 16 - First Two Spring Framework Apps

This repository contains two Spring Boot applications built with Spring Boot 4.2.0, Java 25 and Maven.

| Folder | Task | Description |
| --- | --- | --- |
| `first-project-java-spring` | Task 1 | First Spring MVC controller with `@ResponseBody` and a Thymeleaf view |
| `first-rest-api-spring` | Task 2 | Product REST API with Swagger UI, exception handling, H2 database and Spring Data JPA |

## Requirements

- Java 25 or newer
- No local Maven installation is needed, each project ships with the Maven Wrapper

## Task 1 - First-Project-Java-Spring

Dependencies: Spring Web, Lombok, Thymeleaf.

```bash
cd first-project-java-spring
./mvnw spring-boot:run
```

| URL | Result |
| --- | --- |
| `http://localhost:8080/` | Plain text `Hello Vistula, in my first Spring controller.` returned through `@ResponseBody` |
| `http://localhost:8080/greeting?name=Vistula` | `greeting.html` view rendered by Thymeleaf with the name and an image |

`HelloController` is annotated with `@Controller`, so by default every method returns the name of a view. The `hello()` method is additionally annotated with `@ResponseBody`, which tells Spring to write the returned `String` directly into the HTTP response body instead of resolving a template. The `greeting()` method has no `@ResponseBody`, so the returned `"greeting"` is resolved to `templates/greeting.html`.

### Screenshots

`GET /` returns plain text through `@ResponseBody`:

![Hello endpoint](screenshots/task1-hello.png)

`GET /greeting?name=Vistula` renders the Thymeleaf view with the image:

![Greeting view](screenshots/task1-greeting.png)

## Task 2 - First-Rest-Api-Spring

Dependencies: Spring Web, H2 Database, Spring Data JPA, Spring Boot DevTools, springdoc-openapi (Swagger UI).

```bash
cd first-rest-api-spring
./mvnw spring-boot:run
```

### Project structure

```
pl.edu.vistula.firstrestapispring
├── FirstRestApiSpringApplication
├── product
│   ├── api
│   │   ├── ProductController
│   │   ├── request
│   │   │   ├── ProductRequest
│   │   │   └── UpdateProductRequest
│   │   └── response
│   │       └── ProductResponse
│   ├── domain
│   │   └── Product
│   ├── repository
│   │   └── ProductRepository
│   ├── service
│   │   └── ProductService
│   └── support
│       ├── ProductExceptionAdvisor
│       ├── ProductExceptionSupplier
│       ├── ProductMapper
│       └── exception
│           └── ProductNotFoundException
└── shared
    └── api
        └── response
            └── ErrorMessageResponse
```

### Endpoints

| Method | Path | Status | Description |
| --- | --- | --- | --- |
| POST | `/api/v1/products` | 201 Created | Create a product |
| GET | `/api/v1/products/{id}` | 200 OK / 404 Not Found | Find a product by id |
| GET | `/api/v1/products` | 200 OK | Find all products |
| PUT | `/api/v1/products/{id}` | 200 OK / 404 Not Found | Update a product |
| DELETE | `/api/v1/products/{id}` | 204 No Content / 404 Not Found | Delete a product |

Example request body:

```json
{
  "name": "Laptop"
}
```

Example error response:

```json
{
  "message": "Product with 5 not found"
}
```

### Useful links

| URL | Description |
| --- | --- |
| `http://localhost:8080/swagger-ui/index.html` | Swagger UI |
| `http://localhost:8080/v3/api-docs` | OpenAPI documentation in JSON |
| `http://localhost:8080/console` | H2 console, JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password |

### Screenshots

Swagger UI with all endpoints:

![Swagger UI](screenshots/task2-swagger-ui.png)

POST `/api/v1/products` returns `201 Created`:

![Create product](screenshots/task2-post-create.png)

GET `/api/v1/products/1` returns `200 OK`:

![Find product by id](screenshots/task2-get-by-id.png)

GET `/api/v1/products/99` for a product that does not exist returns `404 Not Found` with a clear message:

![Product not found](screenshots/task2-get-not-found.png)

PUT `/api/v1/products/2` updates the product and returns `200 OK`:

![Update product](screenshots/task2-put-update.png)

DELETE `/api/v1/products/3` returns `204 No Content`:

![Delete product](screenshots/task2-delete.png)

DELETE `/api/v1/products/3` again returns `404 Not Found`:

![Delete product not found](screenshots/task2-delete-not-found.png)

GET `/api/v1/products` returns all remaining products:

![Find all products](screenshots/task2-get-all.png)

OpenAPI documentation in JSON at `/v3/api-docs`:

![OpenAPI docs](screenshots/task2-api-docs.png)

H2 console after creating three products, updating the second one and deleting the third one:

![H2 console](screenshots/task2-h2-console.png)

### Request flow

1. `ProductController` receives the HTTP request. `@RequestBody` converts the JSON body into a `ProductRequest` object and `@PathVariable` binds the `{id}` part of the path to the `id` parameter.
2. `ProductService` contains the business logic. It uses `ProductMapper` to convert the request into a `Product` entity and `ProductRepository` to store or read it.
3. The saved entity is mapped back to a `ProductResponse`, wrapped in a `ResponseEntity` together with the HTTP status and returned to the client.
4. When a product does not exist, `ProductExceptionSupplier` provides a `ProductNotFoundException`. `ProductExceptionAdvisor`, annotated with `@ControllerAdvice`, catches it and returns `404 Not Found` with an `ErrorMessageResponse` instead of a generic `500 Internal Server Error`.

### Stereotype annotations

- `@Component` marks a generic Spring managed bean, used by `ProductMapper`.
- `@Controller` and `@RestController` mark web controllers. `@RestController` combines `@Controller` and `@ResponseBody`.
- `@Service` marks the business logic layer, used by `ProductService`.
- `@Repository` marks the persistence layer, used by `ProductRepository`, and translates persistence exceptions into Spring exceptions.
- `@Indexed` is a meta annotation present on `@Component`. It lets Spring build a compile time index of candidate components to speed up classpath scanning.

### Why does an empty ProductRepository interface work?

`ProductRepository` extends `JpaRepository<Product, Long>`. `JpaRepository` inherits from `ListCrudRepository`, `CrudRepository`, `PagingAndSortingRepository` and `QueryByExampleExecutor`, which already declare methods such as `save`, `findById`, `findAll` and `deleteById`. At startup Spring Data JPA detects the interface and creates a proxy implementation at runtime, backed by `SimpleJpaRepository`, which uses the JPA `EntityManager` and Hibernate to execute the SQL queries. This proxy is registered as a bean and injected into `ProductService`, so the service can call all these methods even though we never wrote their implementation.
