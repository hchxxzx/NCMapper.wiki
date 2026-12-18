<!-- Source: NCMapper Main Technical Documentation §11.2 NCMapper.FreeSql Extension Package -->

### 11.2 NCMapper.FreeSql Extension Package

#### Installation and Reference

```xml
<PackageReference Include="NCMapper.FreeSql" />
```

#### Single-Table Queries

The following runnable examples assume `using NCMapper;` and the `NCMapper.FreeSql` extension are in scope, with conditions set according to sample data:

```csharp
public static List<UserDto> SingleTableAsDto(IFreeSql fsql)
    => fsql.Select<UserEntity>()
        .Where(u => u.Age > 20)
        .OrderBy(u => u.Age)
        .AsDto()
        .ToList<UserDto>();
```
```csharp
public static UserDto? SingleTableFirst(IFreeSql fsql)
    => fsql.Select<UserEntity>()
        .Where(u => u.Id == 1)
        .AsDto()
        .First<UserDto>();
```
```csharp
public static async Task<(List<UserDto> All, UserDto? First)> FreeSqlAsyncTerminals(IFreeSql fsql)
{
    // Async list terminal
    var all = await fsql.Select<UserEntity>()
        .Where(u => u.Age > 18)
        .AsDto()
        .ToListAsync<UserDto>();
    // Async first terminal (null when no rows)
    var first = await fsql.Select<UserEntity>()
        .Where(u => u.Id == 1)
        .AsDto()
        .FirstAsync<UserDto>();
    return (all, first);
}
```

#### Multi-Table Compose Queries

FreeSql’s multi-table interfaces — `ISelect<T1, T2>` and `ISelect<T1, T2, T3>` — also support `AsDto()`:

```csharp
// Two tables — cross-table fields declared via [MapProperty(typeof(CustomerEntity), ...)]
var dtos = fsql.Select<OrderEntity, CustomerEntity>()
    .AsDto()
    .ToList<OrderDetailDto>();

// Three tables
var dtos = fsql.Select<OrderEntity, CustomerEntity, ProductEntity>()
    .AsDto()
    .ToList<OrderFullDto>();
```

> The multi-table `AsDto` entry is currently capped at three tables — no SQL-side projection for four or more tables (JOINs beyond three tables can degrade query performance). For the two public paths beyond three tables (FreeSql native query + `Mapper.Compose` two-step composition / single-table navigation-nested projection), see [FreeSql Projection (II): Multi-Table Queries](En-Orm-FreesqlMultiTable).

By default, mapping proceeds via the **projection expression path**, where FreeSql translates the multi-table field mapping directly into SQL (e.g., `ISelect<T1,T2>.ToList(expr)`). A fallback occurs only when navigation properties cannot be translated to SQL: the query first retrieves `Tuple<T1, T2>` entities, then maps them in-memory using `Mapper.Compose<TTarget>(item1, item2)`.

#### Paginated Queries

```csharp
public static async Task<PagedList<UserDto>> FreeSqlPagedAsync(IFreeSql fsql)
{
    var page = await fsql.Select<UserEntity>()
        .Where(u => u.Age > 18)
        .AsDto()
        .ToPagedListAsync<UserDto>(1, 20);
    return page;
}
```

Pagination is performed entirely on the SQL side (both paths below apply): first, `Count()` retrieves the total count; then, `Page(page, pageSize)` executes the paginated query.

#### Available Terminal Methods

| Method                                              | Description                                                                 |
| --------------------------------------------------- | --------------------------------------------------------------------------- |
| `ToList<TTarget>()`                                 | Projects query results into a list of DTOs.                               |
| `ToListAsync<TTarget>(ct)`                          | Asynchronously projects query results into a list of DTOs.                  |
| `First<TTarget>()`                                  | Projects a single query result into a DTO.                                  |
| `FirstAsync<TTarget>(ct)`                           | Asynchronously projects a single query result into a DTO.                   |
| `ToPagedList<TTarget>(page, pageSize)`              | Performs paginated query and returns a `PagedList<TTarget>`.              |
| `ToPagedListAsync<TTarget>(page, pageSize, ct)`     | Asynchronously performs paginated query and returns a `PagedList<TTarget>`. |
| **`ToChunkDto<TTarget>(size, done)`**              | Chunked query + callback: each chunk is projected into DTOs (replaces `ToChunk`). |
| `ToTreeList<TTarget>()`                             | Tree-shaped DTO projection (self-referencing tree DTOs must declare a `List<TTarget>` child collection navigation property). |
| `ToTreeListAsync<TTarget>(ct)`                      | Asynchronously projects tree-shaped DTOs.                                   |
| `ToDictionary<TTarget>(keySelector)`                | Dictionary projection (`keySelector` is a `Func<>` executed in-memory; no SQL translation required). |
| `ToDictionaryAsync<TTarget>(keySelector, ct)`       | Asynchronously projects dictionary DTOs.                                    |

**Chunked Query with `ToChunkDto`**:

```csharp
public static List<UserDto> ToChunkDto(IFreeSql fsql)
{
    var all = new List<UserDto>();
    fsql.Select<UserEntity>()
        .OrderBy(u => u.Id)
        .AsDto()
        .ToChunkDto<UserDto>(2, chunk => all.AddRange(chunk));
    return all;
}
```

#### Supported Query Patterns and Boundaries

`AsDto()` fundamentally performs **entity-to-DTO property-name mapping**: NCMapper generates an `Expression<Func<TSource, TTarget>>` projection expression based on mapping declarations (attribute-side `[MapFrom]` / `[MapProperty]`; Fluent-channel declarations are equally supported—see the Fluent DTO support section in [freesql-single-table](En-Orm-FreesqlSingleTable)), which FreeSql then translates into a SQL `SELECT`. Therefore, any FreeSql query chain that ultimately returns a full entity via `ISelect<TSource>` can freely compose before `.AsDto()`.

**Compatible Query Patterns** (arbitrary chaining before `AsDto()`):

The first four patterns (with runnable examples):

```csharp
public static List<UserDto> WhereIfFilter(IFreeSql fsql, int? minAge)
    => fsql.Select<UserEntity>()
        .WhereIf(minAge.HasValue, u => u.Age >= minAge!.Value)
        .AsDto()
        .ToList<UserDto>();
```
```csharp
public static List<UserDto> WithSqlAsDto(IFreeSql fsql)
    => fsql.Select<UserEntity>()
        .WithSql("SELECT * FROM UserEntity WHERE Age > 0")
        .AsDto()
        .ToList<UserDto>();
```
```csharp
public static List<WikiCategoryDto> AnySubquery(IFreeSql fsql)
    => fsql.Select<WikiCategory>()
        .Where(cat => fsql.Select<WikiCategory>().Any(sub => sub.ParentId == cat.Id))
        .AsDto()
        .ToList<WikiCategoryDto>();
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

Other native FreeSql chain forms (NCMapper consumes `AsDto()` only *after* these):

```csharp
// Manual pagination: Count(out total) + Page
fsql.Select<UserEntity>()
    .Where(u => u.IsActive)
    .Count(out var total)
    .Page(pageIndex, pageSize)
    .AsDto().ToList<UserDto>();

// Ordering
fsql.Select<UserEntity>()
    .OrderByDescending(u => u.CreatedAt)
    .AsDto().ToList<UserDto>();

// WhereCascade — Broadcast condition across joins
fsql.Select<OrderEntity>()
    .LeftJoin(o => o.Customer.Id == o.CustomerId)
    .WhereCascade(x => x.IsDeleted == false)
    .AsDto().ToList<OrderDto>();

// Navigation-property-based joins (automatically translated to LEFT JOIN)
fsql.Select<OrderEntity>()
    .LeftJoin(o => o.Customer.Id == o.CustomerId)
    .AsDto().ToList<OrderDto>();
```

**Incompatible Scenarios and Alternatives**:

| Scenario                     | Reason                                                                                                                                 | Alternative                                                                 |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `GroupBy` Aggregation         | **Compilation error** (`[Obsolete(error:true)]`) — `GroupBy` returns `ISelectGrouping`, whose result is not an entity but aggregated values. | **Recommended**: Use FreeSql’s native aggregation projection (SQL-side `GROUP BY`). <br> **Not recommended**: Call `.AsDto().ToList()` first, then group in-memory (full materialization → severe performance penalty). |
| `ToChunk` Streaming           | `ToChunk` returns `void`; no return value for chaining `AsDto()`.                                                                      | Use `.AsDto().ToChunkDto(size, done)`.                                      |
| `ToTreeList` Tree Projection  | **Supported**: `AsDto().ToTreeList<TTarget>()` / `ToTreeListAsync<TTarget>()` directly produce tree-shaped DTO projections (self-referencing DTOs require `List<TTarget>` child collection navigation property). | See [freesql-advanced tree projection](En-Orm-FreesqlAdvanced). |
| FreeSql-native `ToList<Dto>()` | FreeSql’s built-in DTO mapping (name-based matching only; no NCMapper attribute support).                                               | Use `AsDto()` when attributes or advanced mapping logic are needed; simple name-matching works with either. |

**`GroupBy` Example (Compilation Error + Alternatives)**:

```csharp
// ✗ Compilation error — [Obsolete(error:true)] blocks compilation
// fsql.Select<OrderEntity>().GroupBy(a => a.Status).AsDto().ToList<OrderStatsDto>();
// Error message: "AsDto() is not allowed after FreeSql GroupBy. Alternatives: ① Call .AsDto().ToList() then group in-memory; ② Use FreeSql's native SELECT aggregation syntax."
// Note: Items ① and ② in the error message are listed in parallel — they do not imply priority. Prefer ② (native aggregation) in practice.

// ✓ Recommended — FreeSql native aggregation projection (GROUP BY executed in SQL)
var stats = fsql.Select<OrderEntity>()
    .GroupBy(a => a.Status)
    .ToList(a => new OrderStatsDto
    {
        Status = a.Key,
        Count  = a.Count(),
        Total  = a.Sum(b => b.Amount)
    });

// ⚠ Not recommended — In-memory grouping after full materialization (only use when SQL aggregation is impossible)
// Requires loading full (or filtered) detail records into memory, losing SQL-side GROUP BY pushdown and index acceleration.
var dtos = fsql.Select<OrderEntity>().AsDto().ToList<OrderDto>();
var grouped = dtos.GroupBy(d => d.Status);
```

> **Design Principle**: `AsDto()` solves the “entity → DTO automatic mapping” problem (property matching, type conversion, nested navigation, data masking, custom converters). Aggregation projection solves the “expression → column” problem, requiring explicit specification of aggregate functions and target columns. NCMapper provides no automation here. These responsibilities are distinct and non-interchangeable.

#### Tree-Shaped Projection (`ToTreeList`)

`ToTreeList<TTarget>()` / `ToTreeListAsync<TTarget>()` directly project hierarchical DTOs — no need to fetch an entity tree first and recursively call `Mapper.Map`:

```csharp
// Self-referencing tree DTO: must declare a child collection navigation property whose element type is itself
[MapFrom(typeof(MenuEntity))]
public class MenuDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public List<MenuDto> Children { get; set; }   // Self-referencing child collection (required for trees)
}
```

Runnable tree-projection example (same fluent chain pattern; demo types correspond to Wiki hierarchy):

```csharp
public static List<WikiTreeNodeDto> ToTreeList(IFreeSql fsql)
    => fsql.Select<WikiTreeNode>()
        .AsDto()
        .ToTreeList<WikiTreeNodeDto>();
```

Constraints and Compatibility:

- The DTO **must declare a self-referencing collection property** (element type = `TTarget`); otherwise, entry validation `ValidateTreeDtoTarget` throws an error.
- Compatible with `Include` / `AsTreeCte`; `ApplyFreeSqlIncludes` can auto-populate navigations.
- Cross-table `[MapProperty]` declarations remain usable in tree nodes after being populated via `Include`.

#### Dictionary Projection (`ToDictionary`)

`ToDictionary<TTarget>(keySelector)` / `ToDictionaryAsync<TTarget>(keySelector, ct)` assemble projection results into a dictionary. `keySelector` is a `Func<>` executed in-memory (no SQL translation required):

```csharp
public static Dictionary<int, UserDto> ToDictionary(IFreeSql fsql)
    => fsql.Select<UserEntity>()
        .AsDto()
        .ToDictionary<int, UserDto>(u => u.Id);
```

#### AsDto with Mapping Transfer

When a DTO is annotated with `[MapFrom]` (carrying complete mapping configuration), the terminal methods of `AsDto` follow the **"native terminal method + Map / MapList" transfer path**: they directly invoke the ORM's native terminal methods (e.g., FreeSql’s `ToList`, EF Core’s `ToListAsync`) to retrieve entities, then perform in-memory mapping to DTOs using NCMapper. **This path bypasses the `NeedsDegradation` check**, making it a deterministic high-performance path (degradation occurs only when the projection expression cannot be translated—whereas mapping-based transfer is fixed and guaranteed). All terminal methods—including `ToList`, `First`, `ToPagedList`, and `ToChunkDto`—support this mode.
