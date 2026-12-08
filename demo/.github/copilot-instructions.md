# Copilot Instructions

## Project shape
- This is a small Java 17 Spring Boot 4.2.1-SNAPSHOT web application built with Maven.
- Keep application code under `src/main/java/com/example/demo/`; package roots use `com.example.demo` (see `DemoApplication.java`).
- `DemoApplication` is currently the only application class and is the Spring Boot entry point and component-scan root.
- Runtime configuration belongs in `src/main/resources/application.properties`; only `spring.application.name=demo` is configured today.
- `src/main/resources/static/` and `src/main/resources/templates/` are present but empty. Do not add framework structure until a feature requires it.

## Dependency and framework conventions
- Use Spring MVC classes and annotations from `spring-boot-starter-webmvc`; keep the project classpath on Spring Boot rather than adding a competing web stack.
- `pom.xml` declares Lombok and explicit Lombok annotation-processing paths for both main and test compilation. IDE annotation-processing support may be needed when using Lombok-generated methods.
- Tests use JUnit 5 with Spring Boot's test support via `spring-boot-starter-webmvc-test`; start with `@SpringBootTest` for application-context tests.
- Preserve the Maven parent and plugin configuration unless intentionally changing the Spring Boot baseline.
- The POM uses Spring snapshot repositories and the `4.2.1-SNAPSHOT` parent. Resolving dependencies can require network access to `repo.spring.io/snapshot`.

## Build and run workflow
- Run Maven from the repository root; the Maven Wrapper is pinned to Maven 3.10.2.
- Windows: `./mvnw.cmd` works in PowerShell or use `mvnw.cmd` directly. Unix-style shells: `./mvnw`.
- Start the app with `./mvnw.cmd spring-boot:run` on Windows or `./mvnw spring-boot:run` elsewhere.
- Run all tests with `./mvnw.cmd test` or `./mvnw test`.
- Build a jar with `./mvnw.cmd package` or `./mvnw package`; add `clean` before a package when stale output is suspected.
- The executable entry point is `com.example.demo.DemoApplication`.

## Tests and Docker Compose
- Add new tests beside production packages under `src/test/java/com/example/demo/` and use JUnit 5 `@Test` methods.
- The existing smoke test is `DemoApplicationTests.contextLoads()`; expand it with feature-specific tests rather than replacing the context-load check without reason.
- `compose.yaml` currently contains `services: {}`. The runtime dependency `spring-boot-docker-compose` is enabled, but no external service is configured yet.
- Do not claim Docker Compose integration or an external database is available until services are actually added to `compose.yaml`.

## Change guidance
- Add controllers, services, and models in `com.example.demo` subpackages only when implementing actual application behavior; no established package conventions exist beyond the root.
- When adding HTTP endpoints, favor Spring MVC conventions and update tests near `src/test/java/com/example/demo/`.
- Check `pom.xml`, `application.properties`, `DemoApplication.java`, and `compose.yaml` together when diagnosing startup or dependency issues.
