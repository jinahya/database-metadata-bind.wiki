# API Reference

## Public Surface

The package exports a small public surface. Everything else — `ContextUtils`, `ContextConstants`, `PortedKey`,
`AbstractMetadataType`, the `_ColumnLabel` / `_ChildOf` / `_ParentOf` marker annotations, and every
`comparingInJdbcOrder(...)` factory — is package-private and not part of the supported API.

| Public type | Role |
| --- | --- |
| `Context` | The facade over `java.sql.DatabaseMetaData`. |
| `MetadataType` | The interface every bound record implements. |
| `Attribute`, `BestRowIdentifier`, `Catalog`, `ClientInfoProperty`, `Column`, `ColumnPrivilege`, `CrossReference`, `ExportedKey`, `Function`, `FunctionColumn`, `ImportedKey`, `IndexInfo`, `PrimaryKey`, `Procedure`, `ProcedureColumn`, `PseudoColumn`, `Schema`, `SuperTable`, `SuperType`, `Table`, `TablePrivilege`, `TableType`, `TypeInfo`, `UDT`, `VersionColumn` | The 25 bound record types. |
| `MetadataTypeWrapper` | XML wrapper for a list of bound records. See [[XML and JSON Binding]]. |
| `JakartaXmlBindingConstants` | Holds `NAMESPACE_URI`. |
| `JakartaJsonBindingUtils` | Holds the JSON-B property visibility strategy. |

## Entry Point

```java
Context context = Context.from(connection);              // calls connection.getMetaData()
Context context = Context.of(connection.getMetaData());  // when you already hold the metadata
```

| Factory | Signature |
| --- | --- |
| `Context.of` | `static Context of(DatabaseMetaData metadata)` |
| `Context.from` | `static Context from(Connection connection) throws SQLException` |

`Context(DatabaseMetaData)` is `protected`; subclasses can reach the wrapped instance through the
`protected final DatabaseMetaData metadata` field. `Context` does not close the connection or the metadata — it only
closes the `ResultSet` it opens for each call.

Every metadata method declares `throws SQLException` and propagates whatever the driver throws, including
`SQLFeatureNotSupportedException` for methods a driver does not implement.

## Bound `DatabaseMetaData` Methods

All 26 `ResultSet`-returning methods of `DatabaseMetaData` are bound. Each has a `get...` form returning a `List` and a
`forEach...` form taking a `Consumer`.

| List method | Consumer method | Delegates to `DatabaseMetaData` | Returns |
| --- | --- | --- | --- |
| `getAttributes(catalog, schemaPattern, typeNamePattern, attributeNamePattern)` | `forEachAttribute(..., Consumer)` | `getAttributes` | `List<Attribute>` |
| `getBestRowIdentifier(catalog, schema, table, int scope, boolean nullable)` | `forEachBestRowIdentifier(..., Consumer)` | `getBestRowIdentifier` | `List<BestRowIdentifier>` |
| `getCatalogs()` | `forEachCatalog(Consumer)` | `getCatalogs` | `List<Catalog>` |
| `getClientInfoProperties()` | `forEachClientInfoProperty(Consumer)` | `getClientInfoProperties` | `List<ClientInfoProperty>` |
| `getColumnPrivileges(catalog, schema, table, columnNamePattern)` | `forEachColumnPrivilege(..., Consumer)` | `getColumnPrivileges` | `List<ColumnPrivilege>` |
| `getColumns(catalog, schemaPattern, tableNamePattern, columnNamePattern)` | `forEachColumn(..., Consumer)` | `getColumns` | `List<Column>` |
| `getCrossReference(parentCatalog, parentSchema, parentTable, foreignCatalog, foreignSchema, foreignTable)` | `forEachCrossReference(..., Consumer)` | `getCrossReference` | `List<CrossReference>` |
| `getExportedKeys(catalog, schema, table)` | `forEachExportedKey(..., Consumer)` | `getExportedKeys` | `List<ExportedKey>` |
| `getFunctionColumns(catalog, schemaPattern, functionNamePattern, columnNamePattern)` | `forEachFunctionColumn(..., Consumer)` | `getFunctionColumns` | `List<FunctionColumn>` |
| `getFunctions(catalog, schemaPattern, functionNamePattern)` | `forEachFunction(..., Consumer)` | `getFunctions` | `List<Function>` |
| `getImportedKeys(catalog, schema, table)` | `forEachImportedKey(..., Consumer)` | `getImportedKeys` | `List<ImportedKey>` |
| `getIndexInfo(catalog, schema, table, boolean unique, boolean approximate)` | `forEachIndexInfo(..., Consumer)` | `getIndexInfo` | `List<IndexInfo>` |
| `getPrimaryKeys(catalog, schema, table)` | `forEachPrimaryKey(..., Consumer)` | `getPrimaryKeys` | `List<PrimaryKey>` |
| `getProcedureColumns(catalog, schemaPattern, procedureNamePattern, columnNamePattern)` | `forEachProcedureColumn(..., Consumer)` | `getProcedureColumns` | `List<ProcedureColumn>` |
| `getProcedures(catalog, schemaPattern, procedureNamePattern)` | `forEachProcedure(..., Consumer)` | `getProcedures` | `List<Procedure>` |
| `getPseudoColumns(catalog, schemaPattern, tableNamePattern, columnNamePattern)` | `forEachPseudoColumn(..., Consumer)` | `getPseudoColumns` | `List<PseudoColumn>` |
| `getSchemas()` | `forEachSchema(Consumer)` | `getSchemas()` | `List<Schema>` |
| `getSchemas(catalog, schemaPattern)` | `forEachSchema(catalog, schemaPattern, Consumer)` | `getSchemas(String, String)` | `List<Schema>` |
| `getSuperTables(catalog, schemaPattern, tableNamePattern)` | `forEachSuperTable(..., Consumer)` | `getSuperTables` | `List<SuperTable>` |
| `getSuperTypes(catalog, schemaPattern, typeNamePattern)` | `forEachSuperType(..., Consumer)` | `getSuperTypes` | `List<SuperType>` |
| `getTablePrivileges(catalog, schemaPattern, tableNamePattern)` | `forEachTablePrivilege(..., Consumer)` | `getTablePrivileges` | `List<TablePrivilege>` |
| `getTableTypes()` | `forEachTableType(Consumer)` | `getTableTypes` | `List<TableType>` |
| `getTables(catalog, schemaPattern, tableNamePattern, String[] types)` | `forEachTable(..., Consumer)` | `getTables` | `List<Table>` |
| `getTypeInfo()` | `forEachTypeInfo(Consumer)` | `getTypeInfo` | `List<TypeInfo>` |
| `getUDTs(catalog, schemaPattern, typeNamePattern, int[] types)` | `forEachUDT(..., Consumer)` | `getUDTs` | `List<UDT>` |
| `getVersionColumns(catalog, schema, table)` | `forEachVersionColumn(..., Consumer)` | `getVersionColumns` | `List<VersionColumn>` |

Nullability of the arguments mirrors the JDBC specification. `catalog`, `schemaPattern`/`schema` (except on
`getSuperTables` and `getSuperTypes`, where the specification does not permit `null`), `types`, and the
`getCrossReference` catalog/schema arguments are `@Nullable`; name and pattern arguments are not.

## Match-All Convenience Methods

These sweep the whole database using non-narrowing arguments. They are ordinary calls into the corresponding
`DatabaseMetaData` method with `null` and `%` — nothing is cached or paginated — so they may be expensive, and the
result depends on how the driver interprets pattern parameters.

| List method | Consumer method | Underlying call |
| --- | --- | --- |
| `getAllAttributes()` | `forEachAttribute(Consumer)` | `getAttributes(null, null, "%", "%")` |
| `getAllColumns()` | `forEachColumn(Consumer)` | `getColumns(null, null, "%", "%")` |
| `getAllFunctionColumns()` | `forEachFunctionColumn(Consumer)` | `getFunctionColumns(null, null, "%", "%")` |
| `getAllFunctions()` | `forEachFunction(Consumer)` | `getFunctions(null, null, "%")` |
| `getAllProcedureColumns()` | `forEachProcedureColumn(Consumer)` | `getProcedureColumns(null, null, "%", "%")` |
| `getAllProcedures()` | `forEachProcedure(Consumer)` | `getProcedures(null, null, "%")` |
| `getAllPseudoColumns()` | `forEachPseudoColumn(Consumer)` | `getPseudoColumns(null, null, "%", "%")` |
| `getAllSuperTables()` | `forEachSuperTable(Consumer)` | `getSuperTables(null, "%", "%")` |
| `getAllSuperTypes()` | `forEachSuperType(Consumer)` | `getSuperTypes(null, "%", "%")` |
| `getAllTablePrivileges()` | `forEachTablePrivilege(Consumer)` | `getTablePrivileges(null, null, "%")` |
| `getAllTables()` | `forEachTable(Consumer)` | `getTables(null, null, "%", null)` |
| `getAllUDTs()` | `forEachUDT(Consumer)` | `getUDTs(null, null, "%", null)` |

Note the asymmetry in naming: the list forms are `getAll...`, while the consumer forms reuse the singular
`forEach...` name with a single `Consumer` argument.

Because `getSuperTables` and `getSuperTypes` do not accept a `null` schema pattern, `getAllSuperTables()` and
`getAllSuperTypes()` pass `"%"`. Rows whose schema the driver reports as `null` may therefore be excluded.

## String List Helpers

These call the corresponding `DatabaseMetaData` method and split the comma-separated result.

| `Context` method | Delegates to `DatabaseMetaData` |
| --- | --- |
| `getNumericFunctions()` | `getNumericFunctions` |
| `getSQLKeywords()` | `getSQLKeywords` |
| `getStringFunctions()` | `getStringFunctions` |
| `getSystemFunctions()` | `getSystemFunctions` |
| `getTimeDateFunctions()` | `getTimeDateFunctions` |

The split strips whitespace from each element, drops blank elements, and returns an unmodifiable list. A `null` or
blank string from the driver — which some drivers return despite the specification — yields an empty list, never
`null`.

## Bound Result Types

| Type | Represents | XML root element |
| --- | --- | --- |
| `Attribute` | rows from `getAttributes(...)` | `attribute` |
| `BestRowIdentifier` | rows from `getBestRowIdentifier(...)` | `bestRowIdentifier` |
| `Catalog` | rows from `getCatalogs()` | `catalog` |
| `ClientInfoProperty` | rows from `getClientInfoProperties()` | `clientInfoProperty` |
| `Column` | rows from `getColumns(...)` | `column` |
| `ColumnPrivilege` | rows from `getColumnPrivileges(...)` | `columnPrivilege` |
| `CrossReference` | rows from `getCrossReference(...)` | `crossReference` |
| `ExportedKey` | rows from `getExportedKeys(...)` | `exportedKey` |
| `Function` | rows from `getFunctions(...)` | `function` |
| `FunctionColumn` | rows from `getFunctionColumns(...)` | `functionColumn` |
| `ImportedKey` | rows from `getImportedKeys(...)` | `importedKey` |
| `IndexInfo` | rows from `getIndexInfo(...)` | `indexInfo` |
| `PrimaryKey` | rows from `getPrimaryKeys(...)` | `primaryKey` |
| `Procedure` | rows from `getProcedures(...)` | `procedure` |
| `ProcedureColumn` | rows from `getProcedureColumns(...)` | `procedureColumn` |
| `PseudoColumn` | rows from `getPseudoColumns(...)` | `pseudoColumn` |
| `Schema` | rows from `getSchemas(...)` | `schema` |
| `SuperTable` | rows from `getSuperTables(...)` | `superTable` |
| `SuperType` | rows from `getSuperTypes(...)` | `superType` |
| `Table` | rows from `getTables(...)` | `table` |
| `TablePrivilege` | rows from `getTablePrivileges(...)` | `tablePrivilege` |
| `TableType` | rows from `getTableTypes()` | `tableType` |
| `TypeInfo` | rows from `getTypeInfo()` | `typeInfo` |
| `UDT` | rows from `getUDTs(...)` | `udt` |
| `VersionColumn` | rows from `getVersionColumns(...)` | `versionColumn` |

`ImportedKey` and `ExportedKey` share their column bindings through a package-private `PortedKey` superclass, so their
public `COLUMN_LABEL_*` constants (`PKTABLE_CAT`, `FKCOLUMN_NAME`, `DEFERRABILITY`, and so on) are inherited from it.

All bound types are read-only from the outside: getters are `public`, setters are package-private, and constructors are
`protected`. Instances are produced by `Context` (or by a Jakarta XML/JSON Binding provider), not built by callers.

The reason is the library's one guarantee: a bound instance is a faithful record of a row a driver reported, and it is
meaningful precisely because nothing has edited it. A public setter would let application code produce something
indistinguishable from driver output. This shape is also what obliges the JSON binding to be configured — see
[[XML and JSON Binding]].

## Navigating From A Bound Row

Given a bound `Table`, these retrieve what belongs to it, without your having to unpack its catalog and schema:

| Returns a list | Streams to a consumer |
| --- | --- |
| `getColumnsOf(Table, String)` | `forEachColumnOf(Table, String, Consumer)` |
| `getPrimaryKeysOf(Table)` | `forEachPrimaryKeyOf(Table, Consumer)` |
| `getImportedKeysOf(Table foreignTable)` | `forEachImportedKeyOf(Table, Consumer)` |
| `getExportedKeysOf(Table primaryTable)` | `forEachExportedKeyOf(Table, Consumer)` |
| `getCrossReferenceOf(Table parentTable, Table foreignTable)` | `forEachCrossReferenceOf(Table, Table, Consumer)` |
| `getIndexInfoOf(Table, boolean unique, boolean approximate)` | `forEachIndexInfoOf(Table, boolean, boolean, Consumer)` |
| `getTablePrivilegesOf(Table)` | `forEachTablePrivilegeOf(Table, Consumer)` |
| `getColumnPrivilegesOf(Table, String)` | `forEachColumnPrivilegeOf(Table, String, Consumer)` |
| `getPseudoColumnsOf(Table, String)` | `forEachPseudoColumnOf(Table, String, Consumer)` |
| `getVersionColumnsOf(Table)` | `forEachVersionColumnOf(Table, Consumer)` |
| `getBestRowIdentifierOf(Table, int scope, boolean nullable)` | `forEachBestRowIdentifierOf(Table, int, boolean, Consumer)` |
| `getSuperTablesOf(Table subtable)` | `forEachSuperTableOf(Table, Consumer)` |

**Prefer these to unpacking the row yourself.** They are not sugar. A bound row's `TABLE_CAT` may be `null`, and in
`getColumns(catalog, ...)` a `null` catalog means *do not narrow by catalog* while `""` means *those without a
catalog*. Navigating from a specific row, `""` is correct and `null` is wrong — and the wrong one returns **extra rows
rather than an error**, silently folding in same-named tables from other catalogs. These methods apply that
normalization; passing the fields by hand does not.

They also escape. A row's schema and object names are literal, but several of the arguments they feed are *patterns*
(`schemaPattern`, `tableNamePattern`, ...), where `_` and `%` are wildcards — so passing `A_B` by hand also matches
`AXB`. These methods escape those values with the driver's `getSearchStringEscape()`. A driver that supplies no escape
gets the values unescaped and may return extra rows. Patterns you pass yourself, such as `columnNamePattern`, are
passed through verbatim.

Where a parameter's role is not obvious from the method name, it is named for the role: `getImportedKeysOf` takes the
`foreignTable` (the side holding the foreign key), `getExportedKeysOf` takes the `primaryTable` (the side referenced),
and `getSuperTablesOf` takes the `subtable` (whose supertables are returned).

Two costs to know. Each call is a separate round trip, so `for (t : tables) getColumnsOf(t, "%")` is an N+1 pattern —
when you want everything, one `getAllColumns()` sweep plus in-memory grouping is usually better. And the `get*` form
returns after its result set closes, while the `forEach*` form invokes your consumer with it still open; that
distinction only matters for unknown-column values, and is covered in [[Model Notes]].

Equivalent methods scoped to `Catalog`, `Schema`, `UDT`, `Procedure` and `Function` exist but are currently
package-private, pending a decision on how driver disagreement over catalog and schema support should be handled.

## Example: Table Detail Walk

```java
var context = Context.from(connection);

for (var table : context.getTables(null, null, "%", null)) {
    var columns = context.getColumnsOf(table, "%");
    var primaryKeys = context.getPrimaryKeysOf(table);
    var importedKeys = context.getImportedKeysOf(table);
    var indexes = context.getIndexInfoOf(table, false, false);
}
```

The navigation methods take the bound `table` directly, so its catalog and schema never have to be unpacked and
re-passed — which is where the `null`-versus-`""` mistake described above would otherwise creep in.

## Example: Consumer-Based Walk

```java
var context = Context.from(connection);

context.forEachTable(null, null, "%", null, table -> {
    try {
        context.forEachColumn(
                table.getTableCat(),
                table.getTableSchem(),
                table.getTableName(),
                "%",
                column -> {
                    // consume each Column
                }
        );
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
});
```

## Example: Reading A Column By Label

`MetadataType.getValue(Class, String)` resolves a column label against the mapped fields first, then against the
unknown columns, so it works uniformly for specification columns and vendor extensions.

```java
var table = context.getTables(null, null, "MY_TABLE", null).get(0);

Optional<String> name    = table.getValue(String.class, Table.COLUMN_LABEL_TABLE_NAME);
Optional<String> vendor  = table.getValue(String.class, "SOME_VENDOR_COLUMN");
```

The optional is empty when no field or unknown column carries that label, or when the bound value is `null`.
A `ClassCastException` is thrown when the value is not assignable to the requested type. Label matching is exact and
case-sensitive; the binder stores both mapped and unknown labels upper-cased, so pass upper-case labels. The
`COLUMN_LABEL_*` constants on each type already have the right form.
