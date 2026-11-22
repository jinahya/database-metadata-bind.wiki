# Testing and Build

## Standard Build

```sh
./mvnw clean test
```

Main sources compile with `--release 17`; test sources compile with `--release 27`, so the build JDK must be 27+ even
though the produced artifact targets 17. The Maven Enforcer configuration checks only for a JDK of `25` or newer and
Maven `3.6.3` or newer; on JDK 25 or 26 the build fails at test compilation with `release version 27 not supported`.

The project inherits from `io.github.jinahya:jinahya-parent:1.1.4` and uses the Maven wrapper (`./mvnw`); no separately
installed Maven is required.

## Unit Tests

```sh
./mvnw test
```

Surefire excludes `**/*IT.java`, so only `*Test` classes run. `trimStackTrace` is off, so failures print full traces.

The test suite covers three layers:

* **Per-type model tests** — `TableTest`, `ColumnTest`, `PrimaryKeyTest`, and one per bound type, plus shared
  `MetadataTypeAssert` / `AbstractMetadataTypeAssert` assertions. Each inherits a serialization test asserting that
  labeled fields survive a round trip while unknown columns are dropped.
* **Binding and coverage tests** — `Context_Binding_Test`, `Context_MetadataCoverage_Test`,
  `Context_DirectMetadataMapping_Test`, `Context_DerivedAllMethods_Test`, `Context_DerivedOfMethods_Test`,
  `Context_ComparingInJdbcOrder_Test`, `ContextUtilsTest`, and `ReflectionTest`.
* **Format tests** — `__JakartaXmlBinding_Test`, `__JakartaJsonBinding_Test`, and the Jakarta Validation helpers.
* **API-surface tests** — `Context_NavigationApiSurface_Test` pins which navigation methods are public, and
  `Context_BindingPlan_Test` asserts the binder reads result-set metadata once per result set rather than per row.

## In-Memory Database Tests

Three embedded databases run in the ordinary test phase — no Docker required.

| Database | Test class | JDBC URL |
| --- | --- | --- |
| H2 | `Memory_H2_Test` | `jdbc:h2:mem:test` |
| HSQLDB | `Memory_Hsql_Test` | `jdbc:hsqldb:mem:test` |
| SQLite | `Memory_Sqlite_Test` | `jdbc:sqlite::memory:` |

Each extends `Memory_$_Test`, which runs `ContextMetadataWalkthrough` against the connection. The walkthrough is the
project's central integration harness — see below — and writes every fetched collection to `target/` as XML and JSON.

## The Metadata Walkthrough

`ContextMetadataWalkthrough` is shared by the memory tests, the Testcontainers tests, and the external tests. Against
one connection it:

* calls every bound `Context` method, both the `get...` and the matching `forEach...` form, and asserts the two agree;
* drills down per row — for each `Table` it fetches best row identifiers (every documented scope × nullable
  combination), column privileges, columns, imported/exported keys, index info (both `unique` values, with
  `approximate = true`), primary keys, pseudo columns, table privileges, and version columns; for each `Function`, `Procedure`,
  and `UDT` it fetches the corresponding child rows; and it exercises `getCrossReference` across the first two tables;
* runs every match-all sweep (`getAll...`) and every string-list helper;
* validates each bound instance with a Jakarta Validation provider and logs the violations found as warnings, since not
  every driver follows the specification;
* checks that driver-returned rows match the JDBC-documented order via the internal `comparingInJdbcOrder(...)`
  factories.

A `SQLException` from a metadata method — typically `SQLFeatureNotSupportedException` — is a driver limitation: it is
counted and logged as a warning rather than aborting the run, so a driver that does not implement a method still yields
results for the rest. Any other failure (an `AssertionError` or `RuntimeException` from binding or verification, or a
failure to write the artifacts) is a defect in the library or the harness: those are collected and thrown together at
the end of the run. The run returns an `attempted` / `succeeded` / `failed` tally.

Exact index statistics (`approximate = false`) are exercised only on the test suite's own fixture tables, not on every
discovered table: on Oracle each such call runs `DBMS_STATS` server-side, and sweeping a whole catalog that way
exhausts the session's cursors (`ORA-01000`).

## Integration Tests

Integration tests run through the `failsafe` profile, which binds `maven-failsafe-plugin` to `integration-test` and
`verify`.

```sh
./mvnw -Pfailsafe verify
```

## Testcontainers Profiles

Docker-backed tests live in separate source trees enabled by profiles. Use the base `testcontainers` profile plus one
database-specific profile.

| Profile | Test source directory | Test class |
| --- | --- | --- |
| `testcontainers` | `src/test/java-testcontainers` | `TestContainers_$_IT` (abstract base) |
| `testcontainers-db2` | `src/test/java-testcontainers-db2` | `TestContainers_Db2_IT` |
| `testcontainers-mariadb` | `src/test/java-testcontainers-mariadb` | `TestContainers_MariaDB_IT` |
| `testcontainers-mssqlserver` | `src/test/java-testcontainers-mssqlserver` | `TestContainers_SQLServer_IT` |
| `testcontainers-mysql` | `src/test/java-testcontainers-mysql` | `TestContainers_MySQL_IT` |
| `testcontainers-oracle-free` | `src/test/java-testcontainers-oracle-free` | `TestContainers_OracleFree_IT` |
| `testcontainers-oracle-xe` | `src/test/java-testcontainers-oracle-xe` | `TestContainers_OracleXE_IT` |
| `testcontainers-postgresql` | `src/test/java-testcontainers-postgresql` | `TestContainers_PostgreSQL_IT` |

```sh
./mvnw -Pfailsafe,testcontainers,testcontainers-postgresql verify
```

The base profile imports `org.testcontainers:testcontainers-bom:2.0.5`; each database profile adds the matching
Testcontainers module and JDBC driver.

`TestContainers_$_IT` runs `docker images` in `@BeforeAll` and *skips* (rather than fails) the class when Docker is not
available, so these profiles degrade gracefully on a machine without a daemon.

### Container Images

| Database | Image |
| --- | --- |
| DB2 | `icr.io/db2_community/db2:latest` |
| MariaDB | `mariadb:latest` |
| MySQL | `mysql:lts` |
| Oracle Free | `container-registry.oracle.com/database/free:latest-lite` |
| Oracle XE | `gvenzl/oracle-xe:latest-faststart` |
| PostgreSQL | `postgres:latest` |
| SQL Server | `mcr.microsoft.com/mssql/server:2025-latest` |

## Helper Scripts

`src/test/sh` holds POSIX shell wrappers so each profile can be run without remembering the argument list.

| Script | Runs |
| --- | --- |
| `_testcontainers.sh` | every Testcontainers profile in turn |
| `_testcontainers-<db>.sh` | one profile: `./mvnw -Pfailsafe,testcontainers,testcontainers-<db> clean verify` |
| `_external.sh` | every external-database script in turn |
| `_external-<db>.sh` | starts a Docker container, waits for readiness, then runs `ExternalIT` against it |

```sh
./src/test/sh/_testcontainers-postgresql.sh
./src/test/sh/_testcontainers.sh          # all databases, with a PASS/FAIL summary
```

The aggregate scripts deliberately do **not** use `set -e` across the loop, so one unavailable engine does not hide the
others' results. Each profile's full output is tee'd to `tmp/testcontainers-<db>.log` — outside `target/`, which each
profile's `clean verify` deletes — (or `target/external-<db>.log`, since the external scripts do not clean), and a pass/fail summary is printed at the end; the script exits non-zero if any profile
failed.

The external scripts are covered in more detail on [[External Integration Tests]].

## Quality And Reports

The build configures:

* Java 17 main compilation and Java 27 test compilation, with `-Xlint` enabled;
* Lombok on the annotation processor path (Error Prone and NullAway are listed there too but not enabled: the JSpecify
  annotations are documentation, not a compiler-enforced contract);
* Maven Enforcer checks for dependency convergence, JDK 25+, and Maven 3.6.3+;
* an `Automatic-Module-Name` manifest entry of `com.github.jinahya.database.metadata.bind` (there is no
  `module-info.java` yet);
* JSpecify annotations for nullness;
* Mockito's subclass mock maker, through `src/test/resources/mockito-extensions/org.mockito.plugins.MockMaker`;
* Apache License 2.0 header checks via `license-maven-plugin`;
* JaCoCo coverage reporting;
* Javadoc, JXR, Checkstyle, and PMD reporting plugins (PMD pinned to a release that reads the build JDK's class files).

CI runs on GitHub Actions (`.github/workflows/maven.yml`) for pushes and pull requests against `develop`, on Temurin
JDK 27, executing `./mvnw -B verify` plus a SonarCloud analysis and a dependency-graph submission.
