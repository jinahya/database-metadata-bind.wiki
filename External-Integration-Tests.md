# External Integration Tests

External integration tests run `ExternalIT` against a database reachable through an ordinary JDBC URL. They exist for
users and contributors who want to check this library against a real server/driver pair that the in-memory suite and
the Testcontainers profiles do not cover — a specific vendor build, a cloud-hosted instance, or a driver version you
need to qualify.

## What ExternalIT Does

`AbstractExternalIT` has a single test, `walkthrough()`, which opens a connection from the supplied JDBC properties,
builds a `Context` with `Context.from(connection)`, and runs `ContextMetadataWalkthrough` over it.

That walkthrough calls every bound metadata method in both its `get...` and `forEach...` form, drills down per table,
function, procedure, and UDT, runs every match-all sweep and string-list helper, validates each bound instance with a
Jakarta Validation provider, and checks the driver's row order against the JDBC-documented order. Failures of
individual metadata calls are logged and counted rather than failing the whole class, so an unimplemented method does
not hide results from the rest.

See [[Testing and Build]] for the full description of the walkthrough.

### Generated Artifacts

Each successful collection is written to `target/` in both formats:

```
target/{product}-{product-version}-{driver}-{driver-version}-{name}.xml
target/{product}-{product-version}-{driver}-{driver-version}-{name}.json
```

The prefix is derived from `getDatabaseProductName`, `getDatabaseProductVersion`, `getDriverName`, and
`getDriverVersion`, lower-cased with non-alphanumeric runs collapsed to `-`. Because the prefix encodes the exact
server and driver, artifacts from different runs coexist and are directly diffable.

Avoid Maven's `clean` phase when you want to keep artifacts from previous runs — which is why the commands below use
`test-compile failsafe:integration-test failsafe:verify` rather than `clean verify`. The trailing `failsafe:verify` is
required: `failsafe:integration-test` only records test failures, and it is `failsafe:verify` that makes Maven exit
non-zero on them.

## Profiles

External tests are enabled by combining `failsafe`, the base `external` profile, and one database-specific external
profile.

| Profile | Test sources | `driver.groupId` default | `driver.artifactId` default | `driver.version` default |
| --- | --- | --- | --- | --- |
| `external` | `src/test/java-external` | | | |
| `external-mariadb` | `src/test/java-external-mariadb` | `org.mariadb.jdbc` | `mariadb-java-client` | `${version.mariadb-java-client}` |
| `external-mysql` | `src/test/java-external-mysql` | `com.mysql` | `mysql-connector-j` | `${version.mysql-connector-j}` |
| `external-oracle` | `src/test/java-external-oracle` | `com.oracle.database.jdbc` | `ojdbc11` | `${version.com.oracle.ojdbc}` |
| `external-postgresql` | `src/test/java-external-postgresql` | `org.postgresql` | `postgresql` | `${version.postgresql}` |

The base `external` profile contributes the shared `AbstractExternalIT`. Each database-specific profile contributes a
concrete `ExternalIT` subclass and the JDBC driver dependency.

The driver coordinates are Maven properties and may be overridden:

| Property | Meaning |
| --- | --- |
| `driver.groupId` | JDBC driver dependency group id |
| `driver.artifactId` | JDBC driver dependency artifact id |
| `driver.version` | JDBC driver dependency version |

## Required System Properties

`ExternalIT` is annotated `@EnabledIfSystemProperty` on all three of these, matching a non-blank value. If any is
missing or blank, the test is skipped rather than failed.

| Property | Meaning |
| --- | --- |
| `url` | JDBC URL |
| `user` | JDBC user |
| `password` | JDBC password |

## Helper Scripts

`src/test/sh` contains a script per database that starts a Docker container, waits for it to accept connections, and
then runs `ExternalIT` against it — the fastest way to get a real server/driver pair under test.

```sh
./src/test/sh/_external-postgresql.sh
./src/test/sh/_external.sh          # all four, with a PASS/FAIL summary
```

Each script prints the exact `./mvnw` command it is about to run, removes its container on exit (including on
`Ctrl+C`), and can be tuned through environment variables.

| Script | `IMAGE` | `PORT` | `DATABASE` / `SERVICE` | user | `PASSWORD` | `WAIT_SECONDS` |
| --- | --- | --- | --- | --- | --- | --- |
| `_external-mariadb.sh` | `mariadb:11.4` | `3307` | `metadata_bind` | `MARIADB_USER=root` | `metadata_bind` | `60` |
| `_external-mysql.sh` | `mysql:8.4` | `3308` | `metadata_bind` | `MYSQL_USER=root` | `metadata_bind` | `60` |
| `_external-oracle.sh` | `gvenzl/oracle-free:23-slim` | `1521` | `SERVICE=FREEPDB1` | `ORACLE_USER=metadata_bind` | `metadata_bind` | `180` |
| `_external-postgresql.sh` | `postgres:17` | `5432` | `metadata_bind` | `POSTGRES_USER=metadata_bind` | `metadata_bind` | `60` |

`HOST` (default `127.0.0.1`), `URL`, `MVN`, `CONTAINER_NAME`, and `PLATFORM` (for running an `amd64` image under
emulation) can be overridden the same way.

```sh
IMAGE=postgres:15 PORT=5433 ./src/test/sh/_external-postgresql.sh
```

The aggregate `_external.sh` keeps going after a failure, writes each run's output to `target/external-<db>.log`, and
exits non-zero if any run failed.

## Running By Hand

### MariaDB

```sh
./mvnw \
  -Pfailsafe,external,external-mariadb \
  -Dit.test=ExternalIT \
  -Durl='jdbc:mariadb://{address}:{port}/{database}' \
  -Duser='{user}' \
  -Dpassword='{password}' \
  test-compile failsafe:integration-test failsafe:verify
```

### MySQL

```sh
./mvnw \
  -Pfailsafe,external,external-mysql \
  -Dit.test=ExternalIT \
  -Durl='jdbc:mysql://{address}:{port}/{database}?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC' \
  -Duser='{user}' \
  -Dpassword='{password}' \
  test-compile failsafe:integration-test failsafe:verify
```

With a different Connector/J version:

```sh
./mvnw \
  -Pfailsafe,external,external-mysql \
  -Ddriver.version='{driver-version}' \
  ...
```

With the legacy Connector/J coordinates:

```sh
./mvnw \
  -Pfailsafe,external,external-mysql \
  -Ddriver.groupId='mysql' \
  -Ddriver.artifactId='mysql-connector-java' \
  -Ddriver.version='8.0.33' \
  ...
```

### Oracle

```sh
./mvnw \
  -Pfailsafe,external,external-oracle \
  -Dit.test=ExternalIT \
  -Durl='jdbc:oracle:thin:@//{address}:{port}/{service}' \
  -Duser='{user}' \
  -Dpassword='{password}' \
  test-compile failsafe:integration-test failsafe:verify
```

Oracle JDBC coordinates vary by driver generation and Java baseline. Override `driver.artifactId` and `driver.version`
to test another OJDBC line:

```sh
./mvnw \
  -Pfailsafe,external,external-oracle \
  -Ddriver.artifactId='{ojdbc-artifact}' \
  -Ddriver.version='{driver-version}' \
  ...
```

The POM predefines `version.ojdbc6`, `version.ojdbc8`, `version.ojdbc10`, and `version.ojdbc11` properties for this
purpose.

### PostgreSQL

```sh
./mvnw \
  -Pfailsafe,external,external-postgresql \
  -Dit.test=ExternalIT \
  -Durl='jdbc:postgresql://{address}:{port}/{database}' \
  -Duser='{user}' \
  -Dpassword='{password}' \
  test-compile failsafe:integration-test failsafe:verify
```

## Databases Without An External Profile

Only the four profiles above ship a concrete `ExternalIT`. For DB2 and SQL Server, use the corresponding
Testcontainers profile instead — see [[Testing and Build]].
