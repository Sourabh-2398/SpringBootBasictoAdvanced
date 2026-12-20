# Spring Boot: Basic to Advanced

A student and course management API that builds on the basics with a real database, error handling, caching and monitoring.

## Features covered

- **REST CRUD** for students and courses (`GET`, `POST`, `PUT`, `DELETE`)
- **Spring Data JPA** with an H2 database stored in `./data/`, plus custom finder queries (`/search`, `/by-email`, `/with-course`)
- **DTOs** that keep entities out of the API
- **Global exception handling** with `@ControllerAdvice` and a custom `ResourceNotFoundException`
- **Caching** with Spring Cache and Ehcache (`ehcache.xml`)
- **Actuator** health and metrics endpoints
- **Controller tests** with MockMvc

## How to run

Requires Java 17+.

```bash
./mvnw spring-boot:run
```

| URL | What |
|---|---|
| `GET  http://localhost:8080/api/students` | List students |
| `POST http://localhost:8080/api/students` | Create a student (JSON body) |
| `GET  http://localhost:8080/api/students/search?name=...` | Search by name |
| `GET  http://localhost:8080/api/courses` | List courses |
| `http://localhost:8080/h2-console` | Browse the database (JDBC URL `jdbc:h2:file:./data/learningdb`, user `sa`, no password) |
| `http://localhost:8080/actuator/health` | Health check |

## Structure (`src/main/java/com/springdemo/springbasictoadvanced/`)

| Folder | Contents |
|---|---|
| `Controller/` | `StudentController`, `CourseController` |
| `service/` | Business logic and `@Cacheable` methods |
| `repository/` | Spring Data JPA interfaces with derived queries |
| `entity/` | `Student`, `Course`, `Order` JPA entities and their relationships |
| `dto/` | Request and response objects |
| `exception/` | `GlobalExceptionHandler`, `ResourceNotFoundException` |

**Exercise:** add `@Valid` validation to the create-student request and return a 400 with a clear message when the email is missing.
