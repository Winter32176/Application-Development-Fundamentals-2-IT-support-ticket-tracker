# IT Support Ticket Tracker

Java 21 / Spring Boot 4.2 / PostgreSQL / Gradle Kotlin DSL.

## Local development

Create two separate PostgreSQL databases, `ticket_tracker` and `ticket_tracker_test`, with dedicated login roles that own their respective databases. Set passwords locally; never commit them.

Set DB_URL, DB_USERNAME and DB_PASSWORD in IntelliJ's Run Configuration or your shell. For PostgreSQL integration tests set TEST_DB_URL, TEST_DB_USERNAME and TEST_DB_PASSWORD and activate the test profile using @ActiveProfiles("test"). The .env.example file is a reference, not automatically loaded by Spring Boot.

## Build and tests

If the Gradle wrapper is not present yet, generate it using an installed Gradle distribution (8.14.3 or compatible 9.x):

```powershell
gradle wrapper --gradle-version 8.14.3
.\gradlew.bat compileJava
.\gradlew.bat bootRun
.\gradlew.bat test
.\gradlew.bat jacocoTestReport
.\gradlew.bat clean build
```

The coverage gate is 80% line coverage. The HTML report is in build/reports/jacoco/test/html/index.html. The initial scaffold has no business tests; the coverage gate is intended for the completed application.

## Architecture

Package by feature: ticket and supportperson, with shared exception, security and config packages. Controllers handle HTTP, services implement business rules and transactions, repositories handle persistence. DTOs are separate from entities. Flyway owns schema migrations; Hibernate validates the schema.

## Health

Configured endpoints: /actuator/health, /actuator/health/liveness, /actuator/health/readiness. The final security configuration must allow unauthenticated probe access. Until custom security is implemented, Spring Boot's default security applies.

## Status

Initial configuration only. Entities, migrations, services, controllers, security roles and tests will be implemented during training. Docker Compose and Kubernetes are deferred until the personal-PC deployment phase.
