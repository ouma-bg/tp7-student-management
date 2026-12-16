# Student Management API

Academic lab: layered student management API with Spring Boot, Spring Data JPA and MySQL.

## What this project demonstrates

StudentController delegates to StudentService and StudentRepository. The application explicitly scans the com.example packages. MySQL studentdb is required. Swagger UI is available at /swagger-ui.html.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-validation`
- `mysql-connector-j`
- `springdoc-openapi-starter-webmvc-ui`
- `spring-boot-devtools`
- `spring-boot-starter-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [pom.xml](pom.xml) | Build and dependency definitions |
| [src/main/java/](src/main/java/) | Application source |
| [src/main/resources/application.properties](src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from the repository root. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.
