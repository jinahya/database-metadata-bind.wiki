# Known Issues

Two separate things are tracked here: **driver quirks**, which you may hit when using the library, and **library
items**, which the maintainer is working through.

Library items are summarized from `_TODOS.asciidoc` in the repository, whose header records `Last checked: 2026-08-17,
against git HEAD 216185a`. Identifiers (`P-NNN`) are stable: once an issue is resolved its number is retired and never
reused. `doc/issues.md` is an older analysis dated `2026-02-04` and describes a comparator API
(`comparingInSpecifiedOrder(UnaryOperator, Comparator)`) that no longer exists — prefer `_TODOS.asciidoc`.

## Driver Quirks

These are defects in JDBC drivers, not in this library. The library reports what the driver returned; the metadata
walkthrough in the test suite is what surfaced most of them.

| Product | Issue |
| --- | --- |
| HSQLDB | [#1743 — `getColumns()` returns non-null `SOURCE_DATA_TYPE` for non-DISTINCT/non-REF columns](https://sourceforge.net/p/hsqldb/bugs/1743/) |
| MariaDB | [CONJ-1156 — `getTables` not ordered as specified](https://jira.mariadb.org/browse/CONJ-1156) |
| MariaDB | [CONJ-1158 — `getFunctions` result not properly ordered](https://jira.mariadb.org/browse/CONJ-1158) |
| MariaDB | [CONJ-1159 — `getClientInfoProperties` not ordered correctly](https://jira.mariadb.org/browse/CONJ-1159) |
| MySQL | [#113970 — `getTables` produces duplicate rows](https://bugs.mysql.com/bug.php?id=113970) |
| PostgreSQL | [pgjdbc#3127 — `getFunctionColumns` result has duplicates](https://github.com/pgjdbc/pgjdbc/issues/3127) |
| SQL Server | [mssql-jdbc#2321 — `getProcedures` not ordered as specified](https://github.com/microsoft/mssql-jdbc/issues/2321) |

Only the HSQLDB entry is currently listed in the repository's `LINKS.md`; the rest are recorded here from the project's
history.

Practical consequences:

* **Do not assume result order.** `Context` preserves whatever the driver returned. If you need the JDBC-documented
  order, sort the list yourself.
* **Do not assume rows are distinct.** Bound types do not override `equals()`/`hashCode()`, so deduplicating a
  duplicate-producing driver's output means comparing the fields you care about.

## Library Items — Medium

### P-003 · `getValue` label matching disagrees with the binder on case

The binder normalizes result-set labels with `toUpperCase(Locale.ROOT)` and stores unknown columns under those keys.
`MetadataType.getValue(Class, String)` compares with exact `equals` on both paths, so `getValue(type, "type_cat")`
matches no field *and* misses the upper-cased unknown-column entry, returning an empty `Optional` silently.

**Workaround:** pass upper-case labels, or the `COLUMN_LABEL_*` constants.

### P-004 · `Column.isNullableValid()` never runs

The method carries no `@AssertTrue`, unlike the sibling scope-null validators in the same class and unlike
`VersionColumn.isPseudoColumnValid()`, which does. A Bean Validation provider therefore never calls it and an
out-of-range `NULLABLE` passes silently. The same gap affects `Column.isIsAutoincrementValid()`,
`Column.isIsGeneratedcolumnValid()`, and the `SOURCE_DATA_TYPE` predicates on `Column` and `Attribute`.

**Workaround:** check those value enumerations yourself against the `COLUMN_VALUE_*` constants if you rely on them.

### P-005 · `getLabels` merges duplicate and case-variant labels

Labels are collected into a `HashSet`, so a driver returning duplicate column labels, or labels differing only in case,
collapses them into one and the set no longer matches the column count. Resolving this changes `bind` logic, so it is
being folded into the P-029 rework.

### P-006 / P-007 · Relationship annotations are lossy and unread at runtime

`_ChildOf` / `_ParentOf` carry a single `Class<?>` with no role discriminator, so distinct relationships collapse into
one indistinguishable edge — `CrossReference` relates a PK table *and* an FK table; `ImportedKey` and `ExportedKey`
reverse the roles of the same `Table` edge; `SuperTable` relates a table to a supertable. Conditional edges (a
`SCOPE_*` table, valid only when `DATA_TYPE == REF`) cannot be expressed at all.

An annotation inventory confirmed `_ColumnLabel` is the only annotation main code reads reflectively. The relationship
annotations are documentation. The open decision is whether to add `role()`/`when()` attributes or to formally document
them as lossy and informational.

### P-008 · JAXB `@XmlSchema` lacks prefix binding and qualification

`package-info.java` sets only `namespace` on `@XmlSchema`: there is no `xmlns = @XmlNs(prefix = "dmb", ...)`, so JAXB
emits generated prefixes (`ns1`, `ns2`, …), and there is no `elementFormDefault`, so it defaults to `UNQUALIFIED`
despite the documentation calling the binding namespace-qualified.

**Impact:** the XML this library produces today is namespaced at the root but not element-qualified. Do not depend on a
specific prefix.

### P-029 · Invariant result-set metadata re-derived per row

`bind(...)` is called once per row and opens by re-reading the result set's labels and copying the label-to-field map,
both of which are constant for the lifetime of the result set. Measured against HSQLDB binding
`getColumns(null, null, "%", "%")` (1019 rows, 24 columns), `ResultSet#getMetaData()` and
`ResultSetMetaData#getColumnCount()` were each called 1019 times where 1 would do.

### P-032 · Validity of non-scalar unknown-column values differs by API family

`bind` stores the reference `ResultSet.getObject(String)` returned rather than reading the value. For a `Blob`, `Clob`,
`Array`, or `SQLXML` extension column, that reference is a locator whose usability depends on which API family you
entered through — the `forEach...` family sees it with the result set open and the cursor on the producing row, while
the `get...` family sees it only after the result set has been closed.

This is documented behavior today (see [[Model Notes]]); the open item is to state it as a contract and test it.

### P-033 · `getValue` bypasses the binding-field cache

`MetadataType.getValue` calls `ContextUtils.getBindingFields(getClass())` directly, which walks the class hierarchy,
clones each `getDeclaredFields()` array, calls `setAccessible(true)` on every annotated field, and builds a fresh
`HashMap` — on every invocation. The memoizing cache exists but is `private static` inside `Context`, out of reach.
Measured on `Column` (24 labeled fields) at 1.56 µs per call over 200,000 calls.

**Workaround:** do not call `getValue` in a hot loop; read the typed getter instead.

## Library Items — Low

| Id | Item |
| --- | --- |
| P-010 | Vacuous assertions in `Context.bind` |
| P-011 | Duplicate Javadoc blocks in `Context` |
| P-012 | Empty placeholder utility classes (`MetadataTypeUtils` and others) |
| P-013 | Inconsistent utility constructor visibility |
| P-014 | Copy-pasted class Javadoc on `MetadataTypeConstants` |
| P-015 | `@AssertTrue` in `VersionColumn` sits above the Javadoc block rather than the declaration, breaking Javadoc association |
| P-016 | `VersionColumn.bufferLength` annotations disagree with `BestRowIdentifier` |
| P-017 | Unconsumed `COLUMN_VALUES_*` constants |
| P-018 | Commented-out nullability annotations left in `Column` / `ProcedureColumn` |
| P-019 | `UDT.attributes_` is a dead field |
| P-020 | `Table.importedKeys` / `exportedKeys` are dead fields |
| P-021 | `UDT.remarks` missing nullability annotations |
| P-022 | `CrossReference` re-declares all 14 key columns instead of extending `PortedKey`, and diverges from it — notably it carries no `@NotBlank` where `PortedKey` does |
| P-023 | Inert base marker annotations (`_Nullable` / `_Reserved` / `_NotUsed`) |
| P-024 | `@_ChildOfNone` is misleadingly named |
| P-025 | Nullable marker Javadoc inaccurate |
| P-026 | Copyright years inconsistent across files |
| P-027 | `getBindingFields` Javadoc contradicts the code |
| P-028 | Over-exposed visibility on `JakartaXmlBindingConstants` |
| P-030 | Unmapped-field warnings logged once per row instead of once per result set, producing `N × R` identical lines |
| P-031 | Value coercion decided per row by exception control flow rather than once per column |
| P-034 | The array-cloning statement in front of an assertion in `ContextUtils.getBindingFields` runs even with assertions disabled |
| P-035 | `AbstractMetadataType.unknownColumns` lazy initialization is a non-volatile check-then-act — two concurrent `getUnknownColumns()` calls on a fresh instance can each create a map, and a concurrent write against the loser is lost |

Of these, **P-030** is the one most likely to be visible to a user: expect repeated `unmapped field` warnings in logs
for types whose specification columns a driver does not return (`ClientInfoProperty` on several drivers, for example).

## Also In The Repository

`_TODOS.asciidoc` additionally tracks non-defect work — test coverage, build hygiene, CI, and a pending decision on
whether to ship a `module-info.java` (the jar currently declares only an `Automatic-Module-Name`). Related design
analyses live in `_EQUALS.asciidoc`, `_COMPARABLE.asciidoc`, `_VALIDATION.asciidoc`, `_RELATIONSHIPS.asciidoc`, and
`_BINDING.asciidoc`.
