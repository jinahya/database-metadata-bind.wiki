# database-metadata-bind

`database-metadata-bind` is a Java library that binds `java.sql.DatabaseMetaData` `ResultSet` rows to typed Java
objects.

All 26 `DatabaseMetaData` methods that return a `ResultSet` are bound. The entry point is
`com.github.jinahya.database.metadata.bind.Context`, which wraps a `DatabaseMetaData` instance and exposes, for each of
those methods, a `List<T>`-returning `get...` method and a `Consumer<? super T>`-accepting `forEach...` method.

The library deliberately stays thin. It does not create schemas, parse SQL text, or normalize database products into a
single metadata dialect — it makes JDBC metadata visible as typed Java objects while preserving what the driver
actually reported.

## Project Snapshot

| Item | Value |
| --- | --- |
| Maven coordinates | `io.github.jinahya:database-metadata-bind` |
| Latest release | `4.5.1` |
| Current source version | `4.5.2-SNAPSHOT` |
| Package | `com.github.jinahya.database.metadata.bind` |
| Automatic module name | `com.github.jinahya.database.metadata.bind` |
| Java main source/target | `17` |
| Java test source/target | `25` |
| Build JDK requirement | JDK `25` or newer (enforced) |
| Maven requirement | Maven `3.6.3` or newer (enforced) |
| Parent POM | `io.github.jinahya:jinahya-parent:1.0.9` |
| License | Apache License 2.0 |

## Dependencies

The library carries one mandatory compile dependency and three optional ones:

| Dependency | Scope | Needed for |
| --- | --- | --- |
| `org.jspecify:jspecify` | `compile` | `@NullMarked` / `@Nullable` nullness annotations |
| `jakarta.validation:jakarta.validation-api` | `provided`, `optional` | The Jakarta Validation constraints declared on binding types |
| `jakarta.xml.bind:jakarta.xml.bind-api` | `provided`, `optional` | Marshalling binding types to/from XML |
| `jakarta.json.bind:jakarta.json.bind-api` | `provided`, `optional` | Serializing binding types to/from JSON |

`jakarta.validation-api` and `jakarta.json.bind-api` are version-managed by
`jakarta.platform:jakarta.jakartaee-bom:11.0.0`; `jakarta.xml.bind-api` is managed by
`org.glassfish.jaxb:jaxb-bom:4.0.5`. Because all three are `provided` and `optional`, they are not pulled into your
build transitively; add whichever you actually use. Nothing in `Context` or the binding of result sets requires them at
runtime.

## Installation

Check Maven Central for released versions.

```xml
<dependency>
  <groupId>io.github.jinahya</groupId>
  <artifactId>database-metadata-bind</artifactId>
  <version><!-- released version --></version>
</dependency>
```

## Basic Usage

```java
try (var connection = dataSource.getConnection()) {
    var context = Context.from(connection);

    var catalogs = context.getCatalogs();
    var schemas = context.getSchemas();
    var tables = context.getTables(null, null, "%", null);

    for (var table : tables) {
        var columns = context.getColumns(
                table.getTableCat(),
                table.getTableSchem(),
                table.getTableName(),
                "%"
        );

        var primaryKeys = context.getPrimaryKeys(
                table.getTableCat(),
                table.getTableSchem(),
                table.getTableName()
        );
    }
}
```

`Context.from(Connection)` calls `Connection.getMetaData()`. When you already hold a `DatabaseMetaData`, use
`Context.of(DatabaseMetaData)`.

```java
var context = Context.of(connection.getMetaData());
```

The constructor `Context(DatabaseMetaData)` is `protected` — it exists for subclasses, not for direct instantiation.
Use one of the two static factories.

## Two Shapes For Every Lookup

Each bound method comes in two forms: one that returns a `List`, and one that hands each row to a `Consumer` as it is
read.

```java
List<Table> tables = context.getTables(null, null, "%", null);   // materializes every row
context.forEachTable(null, null, "%", null, table -> { ... });   // one row at a time
```

Both read the same result set and bind the same objects; they differ in *when* you see each row.

**Use `get...`** for results you expect to be small — catalogs, schemas, table types, the columns of a single table. It
is the simpler call, and the list is yours to keep.

**Use `forEach...`** when either applies:

* **The sweep may be large.** `getAllColumns()` builds a `List` of every column in the database before it returns;
  `forEachColumn(...)` never holds more than the row you are looking at.
* **You need a driver extension that is not a simple scalar.** See
  [[Model Notes]] for why locator-valued unknown columns are only readable inside the callback.

The consumer is a `java.util.function.Consumer`, so it cannot throw a checked exception; JDBC calls made inside it must
wrap `SQLException`.

## Nulls And Patterns

The API follows `DatabaseMetaData` conventions exactly; it does not reinterpret arguments before passing them to the
driver.

* `null` arguments keep the JDBC driver's original meaning, usually "do not narrow by this value" or "not applicable".
  Parameters that may be `null` are annotated `@Nullable`; the rest are not.
* Pattern parameters such as `schemaPattern`, `tableNamePattern`, and `columnNamePattern` are passed through verbatim.
* Result properties that JDBC may report as SQL `NULL` are exposed as wrapper types or nullable strings.
* Result-set columns the driver returns but the library does not map are preserved in
  `MetadataType.getUnknownColumns()`.

## Wiki Pages

* [[API Reference]] — `Context` factories, every bound method, match-all sweeps, string-list helpers, bound types.
* [[Model Notes]] — binding mechanics, unknown columns, nullness, column-label constants, validation constraints,
  relationships, and ordering.
* [[XML and JSON Binding]] — marshalling bound records with Jakarta XML Binding and Jakarta JSON Binding.
* [[Testing and Build]] — build requirements, unit and memory-database tests, Testcontainers profiles, helper scripts.
* [[External Integration Tests]] — running `ExternalIT` against a database reachable over a JDBC URL.
* [[Known Issues]] — open maintainer items and driver-specific quirks.

## External Links

* Repository: https://github.com/jinahya/database-metadata-bind
* Javadoc: https://javadoc.io/doc/io.github.jinahya/database-metadata-bind
* Maven Central: https://central.sonatype.com/artifact/io.github.jinahya/database-metadata-bind
