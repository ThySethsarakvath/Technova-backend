# University social platform backend

One Spring Boot application targeting Java 21. The temporary package name is `edu.campus.backend`. The starter includes Spring MVC, WebSocket, Security, Validation, JPA, Flyway and the PostgreSQL driver. There are no application endpoints or domain tables yet.

## Build and verify

Run from this directory with a JDK on your path. If Java discovery fails, set `JAVA_HOME` to the JDK installation directory for the current shell. The wrapper downloads Maven and dependencies on the first run.

```powershell
.\mvnw.cmd verify
```

On macOS or Linux use `sh mvnw verify`. The context test uses in-memory H2 with Flyway disabled. PostgreSQL is unnecessary for this test.

## Run with PostgreSQL

Use a dedicated development database. Supply the following through your IDE or shell environment and keep credentials out of source control.

| Environment variable | Value |
| --- | --- |
| `SPRING_DATASOURCE_URL` | JDBC URL such as `jdbc:postgresql://localhost:5432/campus_dev` |
| `SPRING_DATASOURCE_USERNAME` | Development database role |
| `SPRING_DATASOURCE_PASSWORD` | Password for that role |

Run `.\mvnw.cmd spring-boot:run`. Flyway can create its history table at startup. Put future migrations under `src/main/resources/db/migration`. Hibernate validates the schema.

Spring Security's default protection is active. The generated password is omitted from logs. No user registration or application login flow has been implemented.
