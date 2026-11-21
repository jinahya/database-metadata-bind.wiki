# Known Issues

Two separate things are tracked here: **driver quirks**, which you may hit when using the library, and **library
items**, which the maintainer is working through.

Library items are tracked as GitHub issues; identifiers (`P-NNN`) appear in issue titles and are stable, so a
number is retired once resolved and never reused. `doc/issues.md` is an older analysis dated `2026-02-04` describing a
comparator API (`comparingInSpecifiedOrder(UnaryOperator, Comparator)`) that no longer exists — disregard it.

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
| Oracle | `getFunctions`, `getFunctionColumns`, `getProcedures` and `getProcedureColumns` are ordered by schema and name, ignoring the package Oracle reports as the catalog |
| SQLite | `getCrossReference` returns no rows for a foreign key the same driver reports through `getImportedKeys` and `getExportedKeys` |
| Oracle | `getIndexInfo(..., approximate = false)` runs `DBMS_STATS.GATHER_TABLE_STATS` server-side and can exhaust the session's cursors (`ORA-01000`) over a large sweep |

Only the HSQLDB entry is currently listed in the repository's `LINKS.md`; the rest are recorded here from the project's
history.

The SQLite case was confirmed against `SQLite JDBC 3.53.2.0` across three argument shapes, including the `""` form and
a `null` foreign table, so it is not a `null`-versus-empty-string question on the caller's side. The same discrepancy
was observed on MySQL, MariaDB and Oracle Free but has not been diagnosed there; PostgreSQL, H2 and HSQLDB return the
row normally. On SQLite the equivalent rows remain reachable through `getImportedKeys` / `getExportedKeys`.

The Oracle case is not a cursor leak in this library — every `ResultSet`-returning call in `Context` is inside
try-with-resources. The cursors are consumed server-side by the statistics gathering that exact index statistics
trigger, so it surfaces only when `approximate = false` is requested for many tables in one session. Request
`approximate = true` when sweeping.

Practical consequences:

* **Do not assume result order.** `Context` preserves whatever the driver returned. If you need the JDBC-documented
  order, sort the list yourself.
* **Do not assume rows are distinct.** Bound types do not override `equals()`/`hashCode()`, so deduplicating a
  duplicate-producing driver's output means comparing the fields you care about.

## Library Items — Medium



### P-005 · `getLabels` merges duplicate and case-variant labels

Labels are collected into a set, so a driver returning duplicate column labels, or labels differing only in case,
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


### P-032 · Validity of non-scalar unknown-column values differs by API family

`bind` stores the reference `ResultSet.getObject(String)` returned rather than reading the value. For a `Blob`, `Clob`,
`Array`, or `SQLXML` extension column, that reference is a locator whose usability depends on which API family you
entered through — the `forEach...` family sees it with the result set open and the cursor on the producing row, while
the `get...` family sees it only after the result set has been closed.

This is documented behavior today (see [[Model Notes]]); the open item is to state it as a contract and test it.


## Library Items — Low

| Id | Item |
| --- | --- |
| P-022 | `CrossReference` re-declares all 14 key columns instead of extending `PortedKey`, so the two copies can drift (the `@NotBlank` divergence this once cited has since been reconciled) |
| P-023 | Inert base marker annotations (`_Nullable` / `_Reserved` / `_NotUsed`) |
| P-024 | `@_ChildOfNone` is misleadingly named |

Of these, **P-023** is invisible to users; **P-022** and **P-024** are internal consistency items. None changes behaviour you can observe through the public API.

## Also In The Repository

GitHub issues additionally track non-defect work — test coverage, build hygiene, CI, and a pending decision on
whether to ship a `module-info.java` (the jar currently declares only an `Automatic-Module-Name`). Related design
analyses live in the repository's gitignored maintainer notes (`_EQUALS.asciidoc`, `_COMPARABLE.asciidoc`,
`_VALIDATION.asciidoc`, `_RELATIONSHIPS.asciidoc`, `_BINDING.asciidoc`).
