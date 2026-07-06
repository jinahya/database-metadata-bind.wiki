# Testing and Build

## Standard Build

```sh
./mvnw clean test
```

Main sources compile for Java 17. Tests are configured for Java 25, and the Maven Enforcer configuration requires JDK 25 or newer for the build. Maven must be 3.6.3 or newer.

## Unit Tests

Surefire excludes `*IT.java` by default. The regular test suite includes model tests and in-memory database tests.

In-memory database coverage in the checked-out source includes:

| Database | Test class | JDBC URL |
| --- | --- | --- |
| DuckDB | `Memory_Duckdb_Test` | `jdbc:duckdb:` |
| H2 | `Memory_H2_Test` | `jdbc:h2:mem:test` |
| HSQLDB | `Memory_Hsql_Test` | `jdbc:hsqldb:mem:test` |
| SQLite | `Memory_Sqlite_Test` | `jdbc:sqlite::memory:` |

There are also focused H2-based integration-style tests in the regular test source tree, including `Context_ComparingInSpecifiedOrder_Test` and `Context_DirectMetadataMapping_IT`. Files ending in `*IT.java` are excluded by Surefire unless the Failsafe profile is used.

## Integration Tests

Integration tests are run through the `failsafe` profile.

```sh
./mvnw -Pfailsafe verify
```

To run the generic external database integration test, pass a JDBC URL, user, and password.

```sh
./mvnw \
  -Pfailsafe \
  -Dit.test=ExternalIT \
  -Durl='jdbc:...' \
  -Duser='...' \
  -Dpassword='...' \
  clean test-compile failsafe:integration-test
```

The external tests also accept a `catalog` system property in the test source.

## Testcontainers Profiles

The project defines separate profiles that add Testcontainers dependencies and test source directories. Use the base `testcontainers` profile together with one database-specific profile.

| Profile | Adds tests from |
| --- | --- |
| `testcontainers` | `src/test/java-testcontainers` |
| `testcontainers-db2` | `src/test/java-testcontainers-db2` |
| `testcontainers-mariadb` | `src/test/java-testcontainers-mariadb` |
| `testcontainers-mssqlserver` | `src/test/java-testcontainers-mssqlserver` |
| `testcontainers-mysql` | `src/test/java-testcontainers-mysql` |
| `testcontainers-oracle-free` | `src/test/java-testcontainers-oracle-free` |
| `testcontainers-oracle-xe` | `src/test/java-testcontainers-oracle-xe` |
| `testcontainers-postgresql` | `src/test/java-testcontainers-postgresql` |

Example:

```sh
./mvnw -Pfailsafe,testcontainers,testcontainers-postgresql verify
```

## Container Images In Source

| Database | Image |
| --- | --- |
| DB2 | `ibmcom/db2:latest` |
| MariaDB | `mariadb:latest` |
| MySQL | `mysql:8` |
| Oracle Free | `gvenzl/oracle-free:slim-faststart` |
| Oracle XE | `gvenzl/oracle-xe:latest-faststart` |
| PostgreSQL | `postgres:latest` |
| SQL Server | `mcr.microsoft.com/mssql/server:2022-latest` |

Docker must be available for Testcontainers profiles.

## Quality And Reports

The Maven build configures:

* Java 17 main compilation and Java 25 test compilation;
* Maven Enforcer checks for dependency convergence, JDK 25+, and Maven 3.6.3+;
* Error Prone and NullAway as compiler annotation processors;
* JSpecify annotations for nullness;
* Mockito's subclass mock maker for tests through `src/test/resources/mockito-extensions/org.mockito.plugins.MockMaker`;
* JaCoCo report generation;
* Maven Javadoc, JXR, Checkstyle, and PMD reporting plugins;
* Apache License 2.0 checks through `license-maven-plugin`.
