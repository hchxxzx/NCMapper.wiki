# AOT / NativeAOT Deployment

## Overview

NCMapper adopts a **dual-engine architecture** combining *source generators* and *runtime expression trees*. The source generator path **generates all mapping code at compile time** (zero reflection), enabling full deployment as a NativeAOT executable—this is the key distinction from libraries like AutoMapper, which rely on runtime reflection.

**Package-level compatibility declaration**: All four libraries (NCMapper, EF Core, FreeSql, and Dapper) declare both `<IsAotCompatible>true</IsAotCompatible>` and `<IsTrimmable>true</IsTrimmable>` in their project files. This prevents false positives during trim/AOT analysis due to missing annotations.

**Runnable reference**: `samples/NCMapper.AotSample` is the minimal AOT deployment example (`PublishAot=true`, targeting `net10.0`). All DTOs are annotated with `[MapFrom]`, routing mappings through the source generator path. After smoke-testing the five entry points—`Map`, `MapList`, `DeepCopy`, `Validate`, and `Compose`—the application can be fully published and run.

## Quick Start

```bash
cd samples/NCMapper.AotSample
dotnet run                                  # Smoke test (five-entry assertions)
dotnet publish -c Release -r win-x64 --self-contained   # NativeAOT publish
./bin/Release/net10.0/win-x64/publish/NCMapper.AotSample.exe
```

Core sample source (single-source-of-truth; runs and validates via `dotnet run`):

```csharp
internal static class Program
{
```

```csharp
    static void Main()
    {
        Console.WriteLine("=== NCMapper AOT Sample ===");

        // 1. Map (source-generator path)
        var entity = new UserEntity { Id = 1, Name = "AOT User", Email = "user@example.com" };
        // DTO carries [MapFrom], so runtime takes the source-generated path (AOT-safe); the IL warning is only the conservative signal from Mapper.Map's public UC annotations, known safe
#pragma warning disable IL2026, IL3050
        var dto = Mapper.Map<UserEntity, UserDto>(entity)!;
#pragma warning restore IL2026, IL3050
        Assert(dto.Id == 1 && dto.Name == "AOT User" && dto.Email == "user@example.com", "Map");
        Console.WriteLine("[OK] Map");

        // 2. MapList (source-generator path)
        var list = new List<UserEntity>
        {
            new() { Id = 1, Name = "A", Email = "a@x.com" },
            new() { Id = 2, Name = "B", Email = "b@x.com" },
        };
        // DTO carries [MapFrom], so runtime takes the source-generated path (AOT-safe); the IL warning is only the conservative signal from Mapper.MapList's public UC annotations, known safe
#pragma warning disable IL2026, IL3050
        var dtos = Mapper.MapList<UserEntity, UserDto>(list)!;
#pragma warning restore IL2026, IL3050
        Assert(dtos.Count == 2 && dtos[1].Name == "B", "MapList");
        Console.WriteLine("[OK] MapList");

        // 3. DeepCopy (source-generator path)
        // DTO carries [MapFrom], so runtime takes the source-generated path (AOT-safe); the IL warning is only the conservative signal from Mapper.DeepCopy's public UC annotations, known safe
#pragma warning disable IL2026, IL3050
        var copy = Mapper.DeepCopy(entity)!;
#pragma warning restore IL2026, IL3050
        copy.Name = "Modified";
        Assert(entity.Name == "AOT User", "DeepCopy 隔离");
        Console.WriteLine("[OK] DeepCopy");

        // 4. Validate (source-generator compile-time validation results, zero reflection)
        var results = Mapper.Validate();
        Assert(results.Count > 0, "Validate 非空");
        Console.WriteLine($"[OK] Validate（{results.Count} 条，源生成路径）");

        // 5. Compose (source-generated path -- RegisterGeneratedCompose)
        var order = new OrderEntity { OrderId = 100, Amount = 9.9m };
        var customer = new CustomerEntity { Name = "ZhangSan" };
        // DTO carries [MapFrom], so runtime takes the source-generated path (AOT-safe); the IL warning is only the conservative signal from Mapper.Compose's public UC annotations, known safe
#pragma warning disable IL2026, IL3050
        var detail = Mapper.Compose<OrderDetailDto>(order, customer)!;
#pragma warning restore IL2026, IL3050
        Assert(detail.OrderId == 100 && detail.Amount == 9.9m && detail.CustomerName == "ZhangSan", "Compose");
        Console.WriteLine("[OK] Compose");

        Console.WriteLine("=== 全部 AOT 示例验证通过 ===");
    }
```

```csharp
    static void Assert(bool condition, string name)
    {
        if (!condition)
            throw new InvalidOperationException($"验证失败: {name}");
    }
}
```

```csharp
public class UserEntity
{
```

```csharp
public int Id { get; set; }
```

```csharp
public string Name { get; set; } = "";
```

```csharp
    public string Email { get; set; } = "";
}
```

```csharp
[MapFrom(typeof(UserEntity))]
public class UserDto
{
```

```csharp
public int Id { get; set; }
```

```csharp
public string Name { get; set; } = "";
```

```csharp
    public string Email { get; set; } = "";
}
```

```csharp
public class OrderEntity
{
```

```csharp
public int OrderId { get; set; }
```

```csharp
    public decimal Amount { get; set; }
}
```

```csharp
public class CustomerEntity
{
```

```csharp
    public string Name { get; set; } = "";
}
```

```csharp
[MapFrom(typeof(OrderEntity))]
public class OrderDetailDto
{
```

```csharp
[MapProperty(typeof(OrderEntity), nameof(OrderEntity.OrderId))]
public int OrderId { get; set; }
```

```csharp
[MapProperty(typeof(OrderEntity), nameof(OrderEntity.Amount))]
public decimal Amount { get; set; }
```

```csharp
[MapProperty(typeof(CustomerEntity), nameof(CustomerEntity.Name))]
public string CustomerName { get; set; } = "";
```

Publication requires meeting NativeAOT prerequisites (e.g., Windows SDK + MSVC or Linux + clang). See the official .NET NativeAOT documentation for details.

## Three Principles of AOT Deployment

1. **Annotate all DTOs with `[MapFrom]`**: Ensures mappings use the source generator path (full code generation at compile time)—this is the foundation of AOT compatibility.
2. **Avoid unannotated fallback paths**: Unannotated type pairs fall back to runtime reflection/expression-tree compilation, which is unavailable under NativeAOT (IL warnings issued at compile time).
3. **ORM extension considerations**: Projection paths (e.g., `AsDto` → `ToList`) are unavailable under AOT (no source-generator alternative exists); however, *in-memory fallback paths* become conditionally usable when types are annotated with `[MapFrom]`. **Fluent DTOs are similarly conditionally usable**: Fluent type pairs are carried by the `RuntimeSnapshot` registry (`NCMapperEmitRuntimeSnapshot` is enabled by default); registry hits bypass reflection-based attribute reading. When disabled, fallback to reflection occurs—and fails under AOT.

## API Capability Matrix

| API | AOT Availability | Notes |
|-----|------------------|-------|
| `Mapper.Map` / `MapList` | ✅ Available | DTOs annotated with `[MapFrom]` use source-generated delegates. |
| `Mapper.Map` (Fluent DTO) | ✅ Available | Fluent type pairs are carried by the `RuntimeSnapshot` registry (snapshot enabled by default; disabled → reflection fallback → not AOT-compatible). |
| `Mapper.DeepCopy` | ✅ Available (source-generated path only) | Runtime expression-tree provider path is unavailable (marked with `[RequiresDynamicCode]`). |
| `Mapper.Validate()` (parameterless) | ✅ Available | Uses compile-time validation results from the source generator—zero reflection. `[Experimental("NCMapper001")]` indicates API stability warning—not an AOT restriction. |
| `Mapper.Compose` | ✅ Conditionally available | Available only when `RegisterGeneratedCompose` delegate is registered by the source generator; fallback to runtime `MakeGenericType` path is unavailable. |
| `Mapper.Validate(Assembly[])` | ❌ Unavailable | Relies on reflection-based assembly scanning, marked with `[RequiresDynamicCode]` and `[RequiresUnreferencedCode]`. |
| ORM projections (`AsDto` → `ToList`/`ToChunkDto`, etc.) | ❌ Unavailable | `BuildProjection` uses `MakeGenericMethod` to construct SQL projection expression trees—no source-generator alternative exists (`RegisterGenerated*` APIs cover seven scenarios but exclude Projection). |
| ORM in-memory fallback (mapping) | ✅ Conditionally available | Annotated types (`[MapFrom]`) use source-generated delegates; depends on the ORM’s own AOT compatibility. |
| ORM in-memory fallback (Fluent DTO) | ✅ Conditionally available | Carried by `RuntimeSnapshot` registry (same as above)—purely declarative projection/fallback logic reads registry details; disabled state conservatively falls back to reflection. |
| Dapper `Query` delegates | ❌ Unavailable | Delegate compilation uses `Expression.Compile()`; mapping portions annotated with `[MapFrom]` *are* AOT-safe (source-generated). |

> Full boundaries are documented in [Limitations and Considerations §18.4](En-Explanation-Limitations).

## Runtime Fallback Behavior

Unannotated mapping pairs silently fall back to runtime reflection/expression-tree paths during *regular execution*. Under AOT publishing, however, those paths are trimmed or non-executable, triggering `IL2026` / `IL3050` warnings at compile time. The source generator applies precise `#pragma warning disable IL2026, IL3050` directives—including explanatory comments—at all seven known safe fallback call sites (Compose pipeline list downgrade, nested mapping fallback, init-only fallback, parameterless constructor fallback, collection element fallback, `DeepCopy` cycle-reference fallback, and `DeepCopy` compilation-failure fallback). As a result, `AotSample` builds with zero warnings.

## Trimming and Safeguards

- **Trimming declaration**: All four libraries declare both `<IsTrimmable>true</IsTrimmable>` and `<IsAotCompatible>true</IsAotCompatible>`—a complete, unambiguous package-level compatibility declaration.
- **AOT reflection guard**: `tools/AotReflectionGuard` scans the public method bodies (IL) of the three ORM extension packages during CI builds using dual channels—`MetadataLoadContext` and `PEReader`. If it detects *reflection calls without corresponding `Requires*` attributes*, the CI build fails—ensuring AOT reflection constraints (24 items) never break silently.
- **Test safeguards**: `test/NCMapper.AotTests` (validates AOT compilation compatibility, included in the same solution) plus the CI `samples` job’s `AotSample` build (`--warnaserror`, zero-warning gate) and smoke-run verification provide dual protection.

## Diagnostic Rules

| Diagnostic | Severity | Trigger Condition |
|------------|----------|-------------------|
| `IL2026` / `IL3050` | Warning | Mapping pair lacks `[MapFrom]`, falling back to runtime path—or an AOT-incompatible API is invoked (exposed at compile time during AOT publishing). |
| NCMAP019 | Info | Suggests adding `[MapFrom]` when a DTO follows naming convention (type name ends in `Dto` or `DTO`) but lacks the annotation—under AOT/trimmed scenarios, runtime mapping will fall back to reflection. |

## Related Resources

- Runnable example: [samples/NCMapper.AotSample](https://github.com/hchxxzx/NCMapper/blob/main/docs/en-US/how-to/aot/~/samples/NCMapper.AotSample/README.md)  
- Full-featured demo (non-AOT surface): [samples/NCMapper.Samples](https://github.com/hchxxzx/NCMapper/blob/main/docs/en-US/how-to/aot/~/samples/NCMapper.Samples/README.md)  
- [Limitations and Considerations §18.4](En-Explanation-Limitations)  
- Test project: `test/NCMapper.AotTests`
