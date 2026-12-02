# Installation and Package Selection

> NuGet package matrix and selection guidance. For API style selection (Fluent vs. Attribute), see [overview](En-GettingStarted-Overview) and [api-comparison](https://github.com/hchxxzx/NCMapper/blob/main/docs/en-US/reference/api-comparison.md).

## Package Matrix

| Package | Purpose | When to Install |
| -- | ---- | -------- |
| `NCMapper` | Core library (runtime engine + expression trees + reflection fallback) + source generator (distributed as an Analyzer asset with the package) | Required (for all scenarios) |
| `NCMapper.FreeSql` | FreeSql integration (`AsDto<T>()` projection, pagination, tree construction) | When using FreeSql |
| `NCMapper.EFCore` | EF Core integration (`AsDto<T>()` projection, fallback detection) | When using EF Core |
| `NCMapper.Dapper` | Dapper integration (`AsDto` column name mapping, `ToPagedList`, `ToTreeList`) | When using Dapper |

```bash
dotnet add package NCMapper
dotnet add package NCMapper.FreeSql    # Optional
```

## Target Frameworks

Supports net8.0 / net9.0 / net10.0 / net11.0.

## Enabling the Source Generator

The source generator is built into the `NCMapper` package. Referencing the core package automatically enables it (distributed as an Analyzer asset); no separate installation is required. Verification: After annotating a DTO with `[MapFrom]`, compilation should generate `MapToXxxDto()` extension methods. To disable: `<NCMapperSourceGenEnabled>false</NCMapperSourceGenEnabled>`.

## Minimal Working Example

```csharp
using NCMapper.Attributes;

[MapFrom(typeof(UserEntity))]
public class UserDto
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}
```

```csharp
public static void GeneratedEntryTour(UserEntity src, UserDto existing, List<UserEntity> srcs)
{
    // Zero-delegate direct call (JIT-inlinable, hottest path)
    _ = src.MapToUserDto();
    // With Action callback
    _ = src.MapToUserDto((s, t) => t.Name = t.Name.ToUpper());
    // List mapping
    _ = srcs.MapToUserDtoList();
    // Update an existing target (void, zero allocation)
    src.MapToUserDto(existing);
}
```

Next steps: [Quick Start](En-GettingStarted-Quickstart), [15-Minute Tutorial](En-GettingStarted-Tutorial15min).
