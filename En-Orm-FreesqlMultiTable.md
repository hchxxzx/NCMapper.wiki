# FreeSql Projection (II): Multi-Table Queries

## Overview

NCMapper supports `AsDto` projection for FreeSql multi-table queries via `ISelect<T1, T2>` or `ISelect<T1, T2, T3>`. Fields in the DTO are annotated with `[MapProperty(typeof(Tx), ...)]` to declare their source table(s). Multi-table projection performs JOINs and column pruning on the SQL side, avoiding full-entity loading.

Core API: `fsql.Select<T1, T2>().LeftJoin(...).AsDto().ToList<TDto>()`

> **Related API**: `NCMapperFreeSqlExtensions.ThrowOnIncludeApplicationFailure` — A global toggle (`public static bool` field, default `false`) controlling whether exceptions from partial automatic `Include` failures are re-thrown to callers. When `false`, degradation is preserved and a trace log is emitted; when `true`, failures become explicitly visible to callers. (Source anchor: NCMapperFreeSqlExtensions.Support.cs:368)

---

## 1. Two-Table Query

### Usage

```csharp
public static List<ProductCatalogDto> TwoTableJoin(IFreeSql fsql)
{
    var dtos = fsql.Select<CatalogProductEntity, CatalogEntity>()
        .LeftJoin((p, c) => p.CatalogId == c.Id)
        .AsDto()
        .ToList<ProductCatalogDto>();

    OutputHelper.Dump("503-two-table-join", "Product LEFT JOIN Catalog (SQL-side JOIN + column pruning)", dtos);
    // Assert: row count after JOIN = product count, and cross-table fields are non-empty (failure -> Error Summary -> exit code 1)
    if (dtos.Count != 4)
        OutputHelper.Error("503-two-table-join: JOIN projection should return 4 rows (one per product)");
    if (dtos.Any(d => d.CatalogName.Length == 0))
        OutputHelper.Error("503-two-table-join: cross-table field CatalogName got no value (JOIN or MapProperty declaration failed)");
    return dtos;
}
```

DTO definition (fields sourced from two tables):

```csharp
[MapFrom(typeof(OrderEntity))]  // Primary table
public class OrderDetailDto
{
    // Fields from primary table
    [MapProperty(typeof(OrderEntity), nameof(OrderEntity.OrderNo))]
    public string OrderNumber { get; set; } = "";

    [MapProperty(typeof(OrderEntity), nameof(OrderEntity.Amount))]
    public decimal Amount { get; set; }

    // Fields from secondary table
    [MapProperty(typeof(CustomerEntity), nameof(CustomerEntity.Name))]
    public string CustomerName { get; set; } = "";

    [MapProperty(typeof(CustomerEntity), nameof(CustomerEntity.Phone))]
    public string CustomerPhone { get; set; } = "";
}
```

Generated SQL:

```sql
SELECT a.OrderNo, a.Amount, b.Name, b.Phone
FROM Orders a
LEFT JOIN Customers b ON a.UserId = b.Id
```

**Key points**:

- `[MapFrom]` annotates the primary table type; `[MapProperty]` declares the source table for cross-table fields.
- Supports three JOIN types: `LeftJoin`, `InnerJoin`, and `RightJoin`.
- Each `[MapProperty]` in the DTO precisely declares which table supplies that field.
- JOIN and column pruning occur on the SQL side—no extraneous columns are transmitted.

### JOIN Types

```csharp
// LeftJoin (left outer join)
fsql.Select<OrderEntity, CustomerEntity>()
    .LeftJoin((o, c) => o.UserId == c.Id)

// InnerJoin (inner join)
fsql.Select<OrderEntity, CustomerEntity>()
    .InnerJoin((o, c) => o.UserId == c.Id)

// RightJoin (right outer join)
fsql.Select<OrderEntity, CustomerEntity>()
    .RightJoin((o, c) => o.UserId == c.Id)
```

---

## 2. Three-Table Query

### Usage

```csharp
public static List<WikiOrderFullDto> MultiTableThreeWay(IFreeSql fsql)
    => fsql.Select<WikiOrder, WikiCustomer, WikiOrderDetail>()
        .LeftJoin((o, c, od) => o.CustomerId == c.Id)
        .LeftJoin((o, c, od) => o.Id == od.OrderId)
        .AsDto()
        .ToList<WikiOrderFullDto>();
```

DTO definition (fields sourced from three tables):

```csharp
[MapFrom(typeof(OrderEntity))]  // Primary table
public class ReportDto
{
    [MapProperty(typeof(OrderEntity), nameof(OrderEntity.OrderNo))]
    public string OrderNumber { get; set; } = "";

    [MapProperty(typeof(CustomerEntity), nameof(CustomerEntity.Name))]
    public string CustomerName { get; set; } = "";

    [MapProperty(typeof(ProductEntity), nameof(ProductEntity.Name))]
    public string ProductName { get; set; } = "";

    [MapProperty(typeof(ProductEntity), nameof(ProductEntity.Price))]
    public decimal ProductPrice { get; set; }
}
```

**Key points**:

- The multi-table `AsDto` entry currently supports up to three tables (`ISelect<T1, T2, T3>`) — this is an entry-point ceiling, not a ceiling on projection/composition capability; see "What the three-table limit means" below.
- Parameter order in each `LeftJoin` lambda matches the generic arguments of `Select<T1, T2, T3>`.
- The `From<T2>` lambda parameter implements `ISelectFromExpression<T1>`.

### What the three-table limit means

The three-table limit applies **only to the multi-table `AsDto` entry on this page** (`Select<T1,T2,T3>().AsDto()`): SQL-side projection for four or more tables is not provided for now — JOINs beyond three tables can degrade query performance, so the entry is capped at three tables. The projection builder is an internal API, so callers cannot extend the entry themselves. `AsDto` is a projection terminal shared by both the FreeSql and EF Core extensions — EF Core's `AsDto` is a single-source entry that reaches across tables via automatic navigation `Include`, so no such multi-table entry ceiling applies there (see [EF Core Projection](En-Orm-EfcoreProjection)). **This is not a ceiling on NCMapper's projection or composition capability**:

| Scenario | Table/source count |
|---|---|
| Multi-table `AsDto` entry (this page) | Up to 3 tables |
| EF Core `AsDto` (single-source entry) | No multi-table entry ceiling — cross-table retrieval via automatic navigation `Include` (depth limit: 8 levels) |
| Multi-source composition `Mapper.Compose<TTarget>(params object[] sources)` | **No ceiling on source count** (the primary source is identified by its `[MapFrom]` type, regardless of position) |
| Single-table `AsDto` + nested DTO navigation properties | Cross-table retrieval via automatic LEFT JOIN; nesting depth limit is 3 levels for FreeSql / 8 levels for EF Core (see [Limitations](En-Explanation-Limitations)) |

**Two public paths when more than three tables are needed**:

1. **Two-step composition**: Use FreeSql's native multi-table query (FreeSql itself supports up to 16 tables) to retrieve each source entity, then compose in memory with `Mapper.Compose<TTarget>(source1, source2, …)` — no ceiling on source count; the trade-off is two steps instead of a single SQL projection.
2. **Navigation projection**: If the tables are connected by navigation properties, use single-table `AsDto` + nested DTOs (automatic LEFT JOIN, single SQL).

---

## 3. Multi-Table Compose Degradation

When multi-table projection cannot be fully expressed in SQL (e.g., due to runtime computation, `Convert`, etc.), NCMapper automatically degrades to in-memory Compose:

```
ISelect<T1, T2>.AsDto().ToList<TDto>()
    → Detects non-projectable fields
    → Degrades: SQL fetches all required columns (full load)
    → In-memory calls Mapper.Compose to assemble the DTO
```

### Degradation Path Behavior

| Behavior | Projection Path | Degradation Path |
|---|---|---|
| Automatic `Include` | ✅ Applied | ✅ Applied |
| `PostMap` callbacks | ✅ Invoked | ✅ Invoked |
| `GlobalFilter` propagation | ✅ Propagated | ✅ Propagated |
| Column pruning | ✅ SQL-side | ❌ Full column load |

> **`Include` behavior in degradation path**: Navigation properties are still automatically included (via FreeSql’s `IncludeByPropertyName` or EF Core’s navigation collector), without requiring manual `.Include()`. Use `[MapNoAutoInclude]` to exclude specific navigation properties.

### Row Preservation: Which Rows Survive

The degradation path applies two rules to JOIN results, keeping its row count aligned with the projection path:

| Case | Handling | Reason |
|---|---|---|
| Primary source (`T1`) is `null` | **Dropped** | Compose cannot create a DTO without the primary source (it would throw `MapConfigurationException`) |
| Additional source (`T2` / `T3`) is `null` | **Kept** | The DTO is still created; fields sourced from that entity fall back to defaults — the inherent semantics of a Left Join with no match |

Consequently, under `LeftJoin` / `InnerJoin` the primary source is never `null`, so the degradation path returns the same row count as the projection path and as `TotalCount`. `RightJoin` (or an equivalent custom JOIN) can produce rows whose primary source is `null`; those rows are dropped, and `TotalCount` may then still exceed the rows actually returned.

All terminals agree on the same query condition:

| Terminal | Row with `null` additional source |
|---|---|
| `ToList` / `ToListAsync` | Kept, produces a DTO |
| `ToPagedList` / `ToPagedListAsync` | Kept, counted in `Items` |
| `ToChunkDto` / `ToChunkDtoAsync` | Kept, delivered with its batch |
| `First` / `FirstAsync` | Kept, produces a DTO (returns it even when the first row's additional source is `null`, rather than falling back to `null`) |

> Diagnostics: with `MapTracer.GloballyEnabled = true`, the degradation path emits both “dropped N rows whose primary source is null” and “kept N rows whose additional source is null”; the two counts reconcile against the JOIN row count.

---

## 4. Multi-Table `WithSql`

For complex SQL (subqueries, CTEs, etc.), use `WithSql` to supply custom SQL:

```csharp
public static List<WikiOrderCustomerDto> TwoTableWithSql(IFreeSql fsql)
    => fsql.Select<WikiOrder, WikiCustomer>()
        .WithSql(
            "SELECT * FROM WikiOrder WHERE Amount > 1000",
            "SELECT * FROM WikiCustomer")
        .LeftJoin((o, c) => o.CustomerId == c.Id)
        .AsDto()
        .ToList<WikiOrderCustomerDto>();
```

**Key points**:

- For multi-table `WithSql`: the `sqlT2` parameter is mandatory (specifies SQL for the second table).
- Signature: `WithSql(sqlT1, sqlT2, param)` — two SQL strings correspond to two tables.
- After `WithSql`, you may still chain `LeftJoin`, etc.

---

## 5. `GlobalFilter` Propagation

FreeSql’s `GlobalFilter` (e.g., soft-delete, tenant isolation) is automatically propagated to both projection and degradation paths in multi-table queries:

```csharp
fsql.GlobalFilter.Apply<ISoftDelete>("SoftDelete", e => e.IsDeleted == false);

// Multi-table query automatically appends WHERE conditions
var dtos = fsql.Select<OrderEntity, CustomerEntity>()
    .LeftJoin((o, c) => o.UserId == c.Id)
    .AsDto()
    .ToList<OrderDetailDto>();
// SQL: ... FROM Orders a LEFT JOIN Customers b ON ...
//      WHERE a.IsDeleted = false AND b.IsDeleted = false
```

**Key points**:

- `GlobalFilter` applies in both projection and degradation paths.
- For multi-table queries, `WHERE` conditions are appended to *all* joined tables implementing the filter interface.

---

## Common Misuses

### Misuse 1: Cross-Table Fields Missing `[MapProperty]` Source Annotation

```csharp
// ❌ Misuse: Cross-table field lacks [MapProperty(typeof(T2), ...)]
// Unannotated cross-table field retains its default value
[MapFrom(typeof(OrderEntity))]
public class OrderDetailDto
{
    public string CustomerName { get; set; } = "";  // No [MapProperty] → defaults
}

// ✅ Correct: Cross-table fields must explicitly declare source type
[MapFrom(typeof(OrderEntity))]
public class OrderDetailDto
{
    [MapProperty(typeof(CustomerEntity), nameof(CustomerEntity.Name))]
    public string CustomerName { get; set; } = "";
}
```

### Misuse 2: Missing `sqlT2` in Multi-Table `WithSql`

```csharp
// ❌ Misuse: Two-table WithSql supplied with only one SQL
var dtos = fsql.Select<OrderEntity, CustomerEntity>()
    .WithSql("SELECT * FROM Orders WHERE Amount > 1000")  // Missing sqlT2
    .LeftJoin((o, c) => o.UserId == c.Id)
    .AsDto()
    .ToList<OrderDetailDto>();
// Runtime exception: CustomerEntity has no data source

// ✅ Correct: Two-table WithSql requires two SQL strings
var dtos = fsql.Select<OrderEntity, CustomerEntity>()
    .WithSql("SELECT * FROM Orders WHERE Amount > 1000",
             "SELECT * FROM Customers")
    .LeftJoin((o, c) => o.UserId == c.Id)
    .AsDto()
    .ToList<OrderDetailDto>();
```

### Dot-Path Capabilities

Multi-table Compose projection supports **dot-path notation** and **inferred flattening**, consistent with single-table behavior (shared reuse of `BuildCompose`/`BuildCompose3` segment chains and loops):

```csharp
// Dot-path: Explicitly declare nested field (supported uniformly across all four engines since 2026-08)
[MapProperty(typeof(CustomerEntity), "Address.City")]
public string CustomerCity { get; set; } = "";

// Inferred flattening: Property name auto-resolves (AddressCity → Address.City)
public string? AddressCity { get; set; }

// Both work under JOIN or degradation paths; failures emit Trace output (no longer silently skipped)
```

---

## Summary

| Capability | API | Feature |
|---|---|---|
| Two-table query | `Select<T1,T2>().LeftJoin(...).AsDto()` | JOIN performed on SQL side |
| Three-table query | `Select<T1,T2,T3>().LeftJoin(...)` | Entry-point ceiling: 3 tables (see §2) |
| JOIN types | `LeftJoin` / `InnerJoin` / `RightJoin` | All three standard JOIN types |
| Degradation path | Automatically triggered | Full SQL load → in-memory Compose |
| `WithSql` | `WithSql(sqlT1, sqlT2, param)` | Custom SQL; `sqlT2` is mandatory for two-table scenarios |
| `GlobalFilter` | Automatically propagated | Applies to both projection and degradation paths |

## Fluent DTO Support Status

In multi-table scenarios, **Fluent-channel** declarations for cross-table fields (`FromSource`) are *forced to degrade* at the composition surface: `FromSource` declarations lack per-property projection details (`HasComposeMappings` carries them), so Compose synthesis proceeds via in-memory multi-source composition — matching the degradation-path behavior of attribute-based cross-table fields (`[MapProperty(FromSource)]`). Purely translatable declarations on the main chain still benefit from projection acceleration (see FreeSql Single-Table guide).

---

Runnable demo on this page (Scenario 503, FreeSql in-memory mode):

```csharp
public static List<ProductCatalogDto> TwoTableJoin(IFreeSql fsql)
{
    var dtos = fsql.Select<CatalogProductEntity, CatalogEntity>()
        .LeftJoin((p, c) => p.CatalogId == c.Id)
        .AsDto()
        .ToList<ProductCatalogDto>();

    OutputHelper.Dump("503-two-table-join", "Product LEFT JOIN Catalog (SQL-side JOIN + column pruning)", dtos);
    // Assert: row count after JOIN = product count, and cross-table fields are non-empty (failure -> Error Summary -> exit code 1)
    if (dtos.Count != 4)
        OutputHelper.Error("503-two-table-join: JOIN projection should return 4 rows (one per product)");
    if (dtos.Any(d => d.CatalogName.Length == 0))
        OutputHelper.Error("503-two-table-join: cross-table field CatalogName got no value (JOIN or MapProperty declaration failed)");
    return dtos;
}
```

```csharp
public static List<CatalogDto> IncludeManyNavigation(IFreeSql fsql)
{
    var catalogs = fsql.Select<CatalogEntity>()
        .IncludeMany(c => c.Products)
        .AsDto()
        .ToList<CatalogDto>();

    OutputHelper.Dump("503-include-many-navigation", "Catalog + IncludeMany(Products) (one-to-many navigation collection projection)", catalogs);
    // Assert: nested collections non-empty with correct content (Electronics catalog 3 items, Books catalog 1 item)
    var electronics = catalogs.FirstOrDefault(c => c.Name == "电子产品");
    if (electronics == null || electronics.Products.Count != 3)
        OutputHelper.Error("503-include-many-navigation: Electronics catalog should have 3 products after navigation collection projection");
    if (catalogs.Any(c => c.Products.Any(p => p.Title.Length == 0)))
        OutputHelper.Error("503-include-many-navigation: nested element mapping has an empty title (CatalogProductEntity → CatalogProductDto failed)");
    return catalogs;
}
```

```csharp
public static List<CatalogFluentDto> FluentProjection(IFreeSql fsql)
{
    var dtos = fsql.Select<CatalogEntity>()
        .AsDto()
        .ToList<CatalogFluentDto>();

    OutputHelper.Dump("503-fluent-projection", "Fluent DTO ([MapperConfig] declaration) AsDto projection", dtos);
    // Assert: the Fluent DTO projection output is isomorphic with the attribute-channel one
    if (dtos.Count != 2 || dtos.Any(d => d.Name.Length == 0))
        OutputHelper.Error("503-fluent-projection: Fluent DTO projection should return 2 catalogs with non-empty names");
    return dtos;
}
```

> Projection consumption contract (snapshot-first): Cross-table declarations (attribute `[MapProperty(FromSource)]` / Fluent `FromSource`) are carried by runtime snapshot `ComposeMappings` details. In single-table `AsDto`, cross-table field projection is inferred from primary-source navigation properties. Unregistered cases fall back to attribute resolution, preserving existing behavior.

### Fluent Compose Unlocking

Fluent-channel multi-source `FromSource` declarations in ORM projection have shifted from “always-degrade-to-in-memory-mapping” to **fine-grained translatability evaluation**:

| Declaration Form | Projection Behavior |
| --- | --- |
| Direct secondary-source field access / dot-path / index segment (no masking/conversion/formatting/JSON/conditional guards) | **Translatable** — projects on SQL side (single-table navigation inference + dual-table Compose facade both apply; cross-table fields become truly mappable for the first time) |
| Any `cm`-level `Mask` / `Convert` / `Format` / `FromJson` / `When` | Remains degraded (reason tagged with specific category) |
| Class-level `AfterMapping` / `BeforeMapping` / `MapSubclass` | Remains degraded |
| Declaration present but no output produced (`NCMAP_F29` family) | Conservatively remains degraded |

**Troubleshooting entry point**: When degradation occurs, enable `MapTracer.GloballyEnabled = true`; the logged `reason` (e.g., `Contains non-translatable declaration (Mask)`) identifies the non-translatable element — removing it enables SQL-side projection.

**To retain current two-step pattern**: Non-translatable forms automatically degrade (no action needed); for translatable forms, if you prefer explicit two-step queries + in-memory mapping pipeline (`Mapper.MapList`), do so manually — the framework provides no global fallback switch. Note: in the **manual two-step** pattern, cross-table fields are not fed through Compose and the secondary source is not loaded, so it does *not* populate secondary-source fields (cross-table fields remain `default`). This differs from the **multi-table Compose degraded path** — the degraded Compose path produces secondary source fields: cross-table declarations (`[MapProperty(FromSource)]`) point directly at a field on the other Compose source, and the mapper reads the value from that secondary source — so even when the query degrades to in-memory mapping, the secondary source still arrives with Compose.

## Companion Examples

```bash
cd samples/NCMapper.Samples
dotnet run --scenario 503
```

The corresponding code is located in the `TwoTableJoin`, `IncludeManyNavigation`, and `FluentProjection` methods within `samples/NCMapper.Samples/05-Orm/FreeSqlMultiTableScenarios.cs`. Scenario 501 additionally includes a demonstration of multi-table Compose via attribute-based configuration (`MultiTableTwoWay` / `MultiTableThreeWay` in `05-Orm/FreeSqlScenarios.cs`).

---


## Further Reading

- [FreeSql (I): Single-Table Operations](En-Orm-FreesqlSingleTable) · [FreeSql (III): Advanced Terminal Methods](En-Orm-FreesqlAdvanced)
- Technical Documentation: [NCMapper.FreeSql Extension Package](En-Explanation-OrmFreesql) §11.2
- Extension Source Code: `src/NCMapper.FreeSql/NCMapperFreeSqlExtensions.cs`
