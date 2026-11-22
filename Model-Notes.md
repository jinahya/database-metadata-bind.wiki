# Model Notes

## MetadataType

Every bound result class implements `MetadataType`, which extends `Serializable` and declares two members:

```java
<T> Optional<T> getValue(Class<T> type, String label);   // default method
Map<String, Object> getUnknownColumns();
```

`getValue` looks the label up among the `_ColumnLabel`-annotated fields of the instance's runtime class (and its
superclasses) first, then among the unknown columns. Matching is exact and case-sensitive; use the `COLUMN_LABEL_*`
constants or upper-case labels.

## Binding Behavior

`Context` binds a row by:

1. reading the result set's column labels and upper-casing them (`Locale.ROOT`);
2. locating the fields annotated with the internal `_ColumnLabel` annotation for the target type;
3. assigning result values to those fields by label;
4. storing every remaining result-set column in the instance's unknown columns.

A field whose label is absent from the result set is left unset, so a driver that omits a specification column does not
fail the bind. This is not logged by default; set the system property
`com.github.jinahya.database.metadata.bind.logUnmappedFields=true` to log each such field at `WARNING` (it is read once,
when `Context` is loaded).

Each row's columns are read once each, left to right in result-set order — the access pattern `java.sql.ResultSet`
documents as portable. Some drivers require it: Oracle streams `LONG` columns (`COLUMN_DEF` in `getColumns`) and closes
the stream once a later column is read.

A value is read with `ResultSet.getObject(label)` and assigned directly. If the driver returned a type not assignable
to the field (a `BigDecimal` for an `Integer` field, say), the value already read is converted exactly: a number or
numeric string to `Short`, `Integer`, or `Long` with no truncation or overflow, and `0`/`1` (as
`ResultSet.getBoolean` documents) or `true`/`false` to `Boolean`. Only a value none of these covers is read again, with
`ResultSet.getObject(label, fieldType)`; if that fails too, a `RuntimeException` is thrown carrying the label, value,
and field. Bound fields are always wrapper types, never primitives, so a SQL `NULL` never becomes a silent `0`/`false`.

Reflection metadata (the label-to-field map per class) is computed once per class and cached.

## Unknown Columns

An *unknown column* is a column present in the driver's result set for which the bound type declares no field — a
vendor extension beyond what the JDBC specification defines for that method.

```java
Map<String, Object> unknownColumns = value.getUnknownColumns();
```

The returned map is an unmodifiable view, never `null`, keyed by upper-cased label. Values are exactly what
`ResultSet.getObject(String)` returned, so their runtime types are constrained only by the driver.

Two consequences are worth planning around.

**Unknown columns are excluded from the serialized form**, and from the XML and JSON bindings. `getObject` may return
values that are not `Serializable` at all — `Array`, `Blob`, `Clob`, `Ref`, `RowId`, `SQLXML`, and `Struct` are each
declared without it — and Java serialization aborts the whole object graph on the first such value rather than skipping
it. Retaining them would make serializing a metadata type succeed or fail depending on which driver produced it. Read
what you need out of the map before serializing; a deserialized instance has an empty unknown-columns map.

**Locator values are only usable while the result set is open.** If a driver returns a `Blob`, `Clob`, `Array`, or
`SQLXML`, the object is a locator, not a value. The `forEach...` methods invoke your consumer with the result set open
and the cursor still on that row, so a locator can be read there:

```java
context.forEachTable(null, null, "%", null, table -> {
    var value = table.getUnknownColumns().get("SOME_VENDOR_COLUMN");
    if (value instanceof Clob clob) {
        // readable here, and only here
    }
});
```

The `get...` methods return only after the result set has been closed, so any such locator is already dead by the time
the list reaches you. Scalar values — strings, numbers, booleans — are unaffected and behave identically in both
families.

## Column Label Constants

Each bound type publishes the JDBC column labels it binds as `public static final String COLUMN_LABEL_*` constants, and
publishes documented column values as `COLUMN_VALUE_*` constants where the specification enumerates them.

```java
Table.COLUMN_LABEL_TABLE_NAME               // "TABLE_NAME"
Table.COLUMN_VALUE_REF_GENERATION_SYSTEM    // "SYSTEM"
IndexInfo.COLUMN_LABEL_TYPE                 // "TYPE"
ImportedKey.COLUMN_LABEL_DEFERRABILITY      // "DEFERRABILITY", inherited from PortedKey
```

Types with the largest constant sets are `Column` (24 labels, 12 values), `Attribute` (21), `ProcedureColumn`
(20 labels, 6 values), `TypeInfo` (18 labels, 7 values), and `FunctionColumn` (17). `ImportedKey` and `ExportedKey`
inherit their 14 labels and deferrability values from the package-private `PortedKey` superclass.

## Nullness

The package is annotated with JSpecify `@NullMarked`, and nullable values are explicitly marked `@Nullable` in source.
JSpecify is the library's only mandatory compile dependency.

Nullness follows the specification: a value is `@Nullable` where the `DatabaseMetaData` documentation says "may be
null", and non-null otherwise. A driver that deviates — omitting a column, or reporting `NULL` where the specification
does not allow it — can still leave a non-null value `null`, so code that must tolerate such drivers should check.

Practical implications:

* catalog and schema values may be `null`;
* remarks, default values, generated-column flags, and driver-dependent metadata may be `null`;
* JDBC integer and boolean values are exposed as wrapper types wherever a database or driver may report SQL `NULL`;
* ported-key catalog, schema, and key-name accessors are nullable.

Two documentation-only annotation families record *why* a field is nullable or unused: `@_NullableBySpecification`
marks fields the JDBC specification itself declares nullable, and `@_NotUsedBySpecification` /
`@_ReservedBySpecification` mark result columns the specification declares unused or reserved. They are internal
markers, not part of the public API.

## Validation Constraints

Binding types carry Jakarta Validation constraints — `@NotBlank`, `@Positive`, and `@AssertTrue` on `protected`
predicate methods — expressing constraints the JDBC specification states about result values. Like the XML and JSON
annotations, they describe the types; the library never validates on its own, so a constraint never rejects a row
during binding. The API is `provided` and `optional`, so the constraints are inert unless you put a Bean Validation
provider on the classpath and validate. A violation then tells you where a driver deviates from the specification.

A constraint is applied only where the specification states the rule unambiguously.

```java
try (var factory = Validation.buildDefaultValidatorFactory()) {
    Set<ConstraintViolation<Column>> violations = factory.getValidator().validate(column);
}
```

Cross-field constraints are expressed as `@AssertTrue` predicate methods:

| Type | Constraint |
| --- | --- |
| `Attribute` | `SCOPE_CATALOG`, `SCOPE_SCHEMA`, and `SCOPE_TABLE` are `null` unless `DATA_TYPE` is `REF` |
| `Column` | the same three REF-scope rules |
| `IndexInfo` | when `TYPE` is `tableIndexStatistic`, `NON_UNIQUE` is false and `INDEX_QUALIFIER`, `INDEX_NAME`, `COLUMN_NAME`, and `ASC_OR_DESC` are `null` while `ORDINAL_POSITION` is zero |
| `VersionColumn` | `PSEUDO_COLUMN` is one of the documented values |

Field-level constraints are sparser: `@NotBlank` on required name columns (`Table.tableName`/`tableType`,
`Column.tableName`/`columnName`/`typeName`, `IndexInfo.tableName`, and the primary- and foreign-key table/column names
on `PortedKey`, inherited by `ImportedKey` and `ExportedKey`), plus `@Positive` on `Column.ordinalPosition`.

Several predicate methods exist in source but are **not** annotated, so no provider runs them —
`Column.isNullableValid()`, `Column.isIsAutoincrementValid()`, `Column.isIsGeneratedcolumnValid()`, and the
`SOURCE_DATA_TYPE` predicates on `Column` and `Attribute`. They are `protected` extension points: a subclass may
override one and annotate it if your application wants that rule enforced. The `SOURCE_DATA_TYPE` rule in particular
stays unannotated because it is ambiguous — the result set cannot tell a user-generated `REF` from a system-generated
one.

The project's own test suite validates every bound instance it fetches during its metadata walkthrough, which is how
several driver deviations were found. Violations are logged as warnings, not failures, since not every driver follows
the specification.

## Relationships

Internal `@_ParentOf` / `@_ChildOf` annotations document how metadata records relate. They are documentation markers;
nothing reads them at runtime and no navigation methods are generated from them. The `Table`-scoped navigation methods
that do exist are written by hand and are public — see [[API Reference]]; the table below is the modelled hierarchy,
not a description of them.

| Parent | Children |
| --- | --- |
| `Catalog` | `Schema`, `Table`, `Procedure`, `Function`, `UDT` |
| `Schema` | `Table`, `Procedure`, `Function`, `UDT` |
| `Table` | `Column`, `ColumnPrivilege`, `TablePrivilege`, `PrimaryKey`, `ImportedKey`, `ExportedKey`, `CrossReference`, `IndexInfo`, `BestRowIdentifier`, `VersionColumn`, `PseudoColumn`, `SuperTable` |
| `Procedure` | `ProcedureColumn` |
| `Function` | `FunctionColumn` |
| `UDT` | `SuperType`, `Attribute` |

`@_ChildOfNone` additionally marks the types that can be fetched without any parent context: `Catalog`, `Schema`,
`Table`, `Procedure`, `Function`, `UDT`, `TableType`, `TypeInfo`, and `ClientInfoProperty`.

## Ordering

`Context` preserves the order the driver returns; it never re-sorts a result set.

Types whose `DatabaseMetaData` method documents a result order also carry a `comparingInJdbcOrder(...)` factory that
reproduces that documented order. **These factories are package-private** — they exist so the test suite can check
whether a driver honors the specified order, and are not callable from application code.

Their design is still worth knowing, because it explains what the tests assert:

* String-keyed types take `(Context, Comparator<? super String>)`; numeric-only types (`BestRowIdentifier`, `TypeInfo`)
  take `(Context)` alone. Both throw `SQLException`.
* `null` ordering follows the wrapped `DatabaseMetaData`: `nullsAreSortedAtStart`/`nullsAreSortedAtEnd` describe
  absolute positions and are applied regardless of direction, while `nullsAreSortedLow`/`nullsAreSortedHigh` describe
  the value domain and depend on the sort direction.
* Non-`null` string collation is entirely the caller's — the library imposes no case-folding or collation policy. There
  are deliberately no no-argument factories for string-keyed types, because `naturalOrder()` is not database collation.
* The order is *partial*: distinct rows can compare equal, since the JDBC-specified order does not key on every bound
  column. Suitable for sorting a `List`, not as a `TreeSet`/`TreeMap` key.
* `ImportedKey` and `ExportedKey` delegate to `PortedKey.comparingPk` / `comparingFk` respectively.
* No comparators exist for `SuperTable`, `SuperType`, or `VersionColumn` — the specification documents no order for
  those methods.

## Equality

Bound types override `toString()` (listing their column-label fields) but deliberately do **not** override `equals()`
or `hashCode()`. Two rows with identical column values are distinct objects. Identity semantics are not added without
an explicit design decision, since JDBC metadata rows have no reliable natural key across drivers.

## Scope Of The Library

The library does not create schemas, introspect SQL text, or normalize database products into a single metadata
dialect. It keeps JDBC metadata visible as typed Java objects while preserving JDBC driver behavior — including
behavior that deviates from the specification.
