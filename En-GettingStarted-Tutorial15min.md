# 15-Minute Getting Started Tutorial

## Overview

This tutorial walks you through a complete mapping workflow: defining entities and DTOs, declaring mapping configurations, mapping single objects, mapping lists, projection, and validation. All examples are drawn from the `samples/NCMapper.Samples` project and are executable for verification.

This tutorial is ideal for readers encountering NCMapper for the first time. For installation and minimal usage, see [Quick Start](En-GettingStarted-Quickstart); this tutorial focuses on a full end-to-end walkthrough, with steps executed sequentially—each step includes verifiable outcomes.

> **Declarative Dual-Channel Support**: This tutorial uses the **Fluent channel** (chain-style declarations via `[MapperConfig]` configuration classes) as its primary path; the attribute channel (`[MapFrom]` annotations) is introduced in Step 1 as an equivalent alternative. Both channels generate *identical* mapping code. A complete list of Fluent entry points is available at [Fluent Basics](En-Fluent-Basics). All examples in this tutorial can be seamlessly translated between the two channels.

---

## 0. Prerequisites

### 0.1 Obtain the Sample Project

Clone the repository and navigate to the `samples/NCMapper.Samples` directory:

```bash
git clone <repository-url>
cd NCMapper
```

Run scenario 201 to confirm your environment is ready:

```bash
dotnet run --project samples/NCMapper.Samples -- --scenario 201
```

The output displays results for each sub-scenario of basic mapping (single-object mapping, list mapping, updating existing objects, extension methods). The `--scenario 201` flag corresponds one-to-one with the sample program number; verification for Steps 2 and 3 in this tutorial relies on scenario 201.

### 0.2 What You’ll Use

| Component | Purpose | Tutorial Steps |
|-----------|---------|----------------|
| NCMapper Core Package | Mapping capabilities (`Mapper.Map`, `MapList`, `Validate`) | 1/2/3/5 |
| NCMapper.FreeSql Extension Package | Projection (`AsDto` terminal operation) | 4 |
| `samples` Project | Single-source, runnable examples for verification | All |

If your project does not yet reference the NCMapper packages, add the `PackageReference` per [Quick Start §2.1](En-GettingStarted-Quickstart).

---

## 1. Define Entities and DTOs

First, define the source entity. This example uses `UserEntity`, which contains a nested object `Address`:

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
public int Age { get; set; }
```

```csharp
public string Email { get; set; } = "";
```

```csharp
public UserStatus Status { get; set; }
```

```csharp
public DateTime CreatedAt { get; set; }
```

```csharp
    public Address? Address { get; set; }
}
```

Next, define the target DTO. Under the Fluent channel, the DTO is a plain class with no attributes:

```csharp
public class UserDto
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Age { get; set; }
    public string Email { get; set; } = "";
}
```

**Declare Mapping (Fluent Configuration Class)**: Create a new configuration class annotated with `[MapperConfig]`. Inside it, declare a static method (name arbitrary, signature fixed) and use `cfg.For<Source, Target>()` to declare the type pair:

```csharp
[MapperConfig]
public class UserMapperConfig
{
    public static void Configure(FluentMappingConfig cfg)
        => cfg.For<UserEntity, UserDto>();   // Auto-matches properties by name and type; no per-property declaration needed
}
```

Once declared, the configuration class requires no manual registration: the source generator scans the body of the `Configure` method at compile time to generate mapping code, which is automatically registered into `Mapper` via a module initializer. Properties are matched automatically by naming convention: `Id` maps to `Id`, `Name` to `Name`, etc., provided types match. For fine-grained control—such as renaming, ignoring, or masking—append terminal methods to the `For(...)` chain. The full syntax is shown below (renaming via `Map`, nested path, `Ignore`, `Mask`, and `AfterMapping` chained together):

```csharp
[MapperConfig]
public class ChainOrderMapper
{
```

```csharp
public static void Configure(FluentMappingConfig cfg)
{
    cfg.For<ChainOrderEntity, ChainOrderDto>()
       .Member(d => d.OrderId).From(s => s.Id)
       .Member(d => d.CustomerName).From(s => s.Customer.Name)
       .Member(d => d.InternalNote).Ignore()
       .Member(d => d.CustomerPhone).Mask<MaskPhone>()
       .AfterMapping(ApplyComputedFields);
}
```

```csharp
    public static void ApplyComputedFields(ChainOrderEntity src, ChainOrderDto dst)
    {
        dst.TotalWeight = src.Items.Sum(i => i.Weight);
    }
}
```

**Equivalent Approach (Attribute Channel)**: If you prefer annotating directly on the DTO class, apply `[MapFrom(typeof(SourceType))]` to the DTO—no configuration class required. Both channels offer identical functionality, and the source generator produces *exactly the same* mapping code (the `UserDto` in `samples` uses this attribute-based form):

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
public int Age { get; set; }
```

```csharp
    public string Email { get; set; } = "";
}
```

Note: For any given type pair, only *one* declaration is allowed across both channels (choose one). Declaring on both sides triggers compile-time diagnostic `NCMAP_F11`.

NCMapper is a dual-engine component:

- **Source Generator Engine**: At compile time, generates static mapping code for every declared type pair (via Fluent configuration classes or `[MapFrom]` attributes), delivering zero first-call latency and compile-time diagnostics.
- **Runtime Expression Tree Engine**: For undeclared type pairs, compiles and caches expression trees on first invocation.

You do not need to choose an engine—the `Mapper.Map` API automatically uses pre-generated code when available, falling back to expression trees otherwise.

---

## 2. Single-Object Mapping

Call `Mapper.Map<TSource, TTarget>(src)` to perform a single mapping. Entry points are channel-agnostic; the following example uses the attribute-channel variant from `samples`:

```csharp
public static UserDto SimpleNameMatch(UserEntity src)
    => Mapper.Map<UserEntity, UserDto>(src)!;
```

Result: `dto.Id = 1`, `dto.Name = "Zhang San"`, and all matching-name-and-type properties are copied. The target object is newly instantiated by `Mapper.Map`; the source object remains unmodified.

Key points:

- Mapping copies properties between objects—it is *not* type conversion (`[Convert]`). Matching-name-and-type properties are assigned directly. When names or types differ, explicit declarations are required: use `.Member(d => d.Target).From(s => s.Source)` in Fluent mode, or `[MapProperty]` in attribute mode—or implement custom conversions (see [Mapping Rules (Semantics)](https://github.com/hchxxzx/NCMapper/blob/main/docs/en-US/explanation/semantics/mapping-rules.md) and [declarative/basics](En-Declarative-Basics)).
- To perform post-mapping logic (e.g., formatting fields), use the overload accepting an `Action<TTarget>` callback:

```csharp
public static UserDto MapWithAction(UserEntity src)
    => Mapper.Map<UserEntity, UserDto>(src, (s, t) => t.Name = $"[VIP] {s.Name}")!;
```

The callback executes *after* mapping completes, receiving the target object as its parameter—allowing direct mutation.

To update an existing object (without creating a new instance), use `Map(src, target)`:

```csharp
public static void UpdateExisting(UserEntity src, UserDto target)
    => Mapper.Map(src, target);
```

The source generator also emits extension methods for each declared type pair—offering more concise syntax (requires `using NCMapper.Generated;`):

```csharp
public static UserDto SourceGenExtension(UserEntity src)
    => src.MapToUserDto()!;
```

```csharp
public static UserDto SourceGenWithAction(UserEntity src)
    => src.MapToUserDto((s, t) => t.Name = $"[VIP] {s.Name}")!;
```

```csharp
public static void SourceGenUpdateExisting(UserEntity src, UserDto target)
    => src.MapToUserDto(target);
```

```csharp
public static List<UserDto> SourceGenList(List<UserEntity> srcs)
    => srcs.MapToUserDtoList()!;
```

These extension methods rely on the same generated code as `Mapper.Map`; choose based on syntactic preference.

---

## 3. List Mapping

Use `Mapper.MapList<TSource, TTarget>(srcs)` to map collections in bulk:

```csharp
public static List<UserDto> ListMap(List<UserEntity> srcs)
    => Mapper.MapList<UserEntity, UserDto>(srcs)!;
```

`MapList` applies the same mapping logic to each element in the collection, instantiating a distinct target object per element—no shared references. If the source list is `null`, `MapList` returns `null` without throwing.

List mapping suits bulk query result transformations (list pages, exports, API responses) and shares the *exact same* mapping configuration as single-object mapping—no separate rules exist.

Verify execution:

```bash
dotnet run --project samples/NCMapper.Samples -- --scenario 201
```

In scenario 201’s output, the list-mapping sub-scenario reflects the `MapList` result.

---

## 4. Simple Projection

Projection refers to ORM-side SQL operations that directly project entities into DTOs (`AsDto`)—performing both query and mapping in a single SQL statement. Projection requires an ORM extension package (`NCMapper.FreeSql`, `NCMapper.EFCore`, or `NCMapper.Dapper`; pick one). The core package contains *no* ORM dependencies.

FreeSql single-table projection example:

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

`AsDto()` trims columns and maps to the DTO *at the SQL level*, while supporting database-side filtering (`Where`), sorting (`OrderBy`), and pagination (`ToPagedList`). When encountering features SQL cannot translate (e.g., `[Convert]`, `[Mask]`), projection automatically degrades to a two-step in-memory mapping—yielding identical results but requiring one additional query ([FreeSql Single Table](En-Orm-FreesqlSingleTable)).

Degradation is transparent: projection and in-memory mapping share the *same* mapping configuration. Translation proceeds at the SQL level where possible; unsupported features trigger automatic fallback—requiring *no changes* to calling code.

Verify execution:

```bash
dotnet run --project samples/NCMapper.Samples -- --scenario 501
```

The projection scenarios in `samples` use FreeSql’s in-memory mode with preloaded data—enabling offline execution.

## 5. Validation

Mapping configuration errors (e.g., incompatible property types) surface at runtime. Use `Mapper.Validate()` to detect them early during development:

```csharp
public static class ValidationScenarios
{
```

```csharp
public static List<MapValidationResult> ValidateAll()
    => Mapper.Validate();
```

```csharp
public static MapValidationResult ValidateMapping()
    => MapValidator.ValidateMapping(typeof(UserEntity), typeof(UserDto));
```

```csharp
public static string? ValidateOrThrowDemo()
{
    try
    {
        Mapper.ValidateOrThrow();
        return null;
    }
    catch (MapException ex)
    {
        return $"{ex.GetType().Name}: {ex.Message}";
    }
}
```

```csharp
public static List<MapValidationResult> ValidateAssembly()
    => Mapper.Validate(typeof(UserEntity).Assembly);
```

```csharp
public static UserDto? MapNullSource()
    => Mapper.Map<UserEntity, UserDto>(null!);
```

```csharp
public static UserDto TraceMapping(UserEntity src)
{
    MapTracer.GloballyEnabled = true;
    var result = Mapper.Map<UserEntity, UserDto>(src)!;
    MapTracer.GloballyEnabled = false;
    return result;
}
```

```csharp
public static int TraceToWriter(UserEntity src)
{
    var sw = new StringWriter();
    Mapper.TraceEnabled = true;
    Mapper.TraceOutput = sw;
    Mapper.Map<UserEntity, UserDto>(src);
    Mapper.TraceEnabled = false;
    return sw.ToString().Split('\n').Length;
}
```

```csharp
public static int TraceLogCallback(UserEntity src)
{
    var messages = new List<string>();
    MapTracer.LogCallback = msg => messages.Add(msg);
    try
    {
        Mapper.TraceEnabled = true;
        Mapper.Map<UserEntity, UserDto>(src);
        return messages.Count;
    }
    finally
    {
        MapTracer.LogCallback = null;
        Mapper.TraceEnabled = false;
    }
}
```

```csharp
public static bool TraceOptionsFactory()
{
    var opts = MapTraceOptions.Enable();
    return opts.Enabled;
}
```

```csharp
public static (int OffCount, int OnCount) ToggleValidationSwitch()
{
    Mapper.ValidationEnabled = false;
    int off;
    try { off = ValidateAll().Count; }
    finally { Mapper.ValidationEnabled = true; }
    return (off, ValidateAll().Count);
}
```

```csharp
public static (string Filtered, string Full) PrintReportToWriters()
{
    var reportResults = new List<MapValidationResult>
    {
        new() { SourceType = typeof(UserEntity), TargetType = typeof(UserDto),
                Level = MapValidationLevel.OK, MappedCount = 5, TotalCount = 5 },
        new() { SourceType = typeof(UserEntity), TargetType = typeof(BadDto),
                Level = MapValidationLevel.Warn, MappedCount = 0, TotalCount = 1,
                UnmappedProperties = new List<string> { "Id" } },
    };
    var swFiltered = new StringWriter();
    MapValidator.PrintReport(reportResults, swFiltered);
    var swFull = new StringWriter();
    MapValidator.PrintReport(reportResults, swFull, showOk: true);
    return (swFiltered.ToString(), swFull.ToString());
}
```

```csharp
public static string? DiagnoseError()
{
    try
    {
        var entity = new UserEntity { Id = 1, Name = "Test" };
        Mapper.Map<UserEntity, BadDto>(entity);
        return null;
    }
    catch (MapException ex)
    {
        return $"{ex.GetType().Name}: {ex.Message}";
    }
}
```

```csharp

    // ===== Scenario registration entry =====
    public static void Run()
    {
        var results = ValidationScenarios.ValidateAll();
        OutputHelper.Dump("602-validate-all", $"Count: {results.Count}", results.Select(r => new { r.Level, r.Message }).ToList());
        // hardening (expected-value source: "scan all type pairs annotated with [MapFrom]" semantics)
        if (results.Count <= 0 || !results.Any(r => r.TargetType == typeof(UserDto)))
            OutputHelper.Error($"602-validate-all: Validate() should scan [MapFrom] pairs including UserEntity→UserDto (actual: {results.Count} results)");

        var single = ValidationScenarios.ValidateMapping();
        OutputHelper.Dump("602-validate-single", "UserEntity→UserDto", new { single.Level, single.Message });
        // hardening (source: MapValidationResult field contract -- MappedCount/TotalCount structural consistency)
        if (single.MappedCount <= 0 || single.TotalCount < single.MappedCount)
            OutputHelper.Error($"602-validate-single: UserEntity→UserDto should map ≥1 property with TotalCount ≥ MappedCount (actual: {single.MappedCount}/{single.TotalCount})");

        var validateThrow = ValidationScenarios.ValidateOrThrowDemo();
        OutputHelper.DumpExpectedFailure("602-validate-or-throw", "ValidateOrThrow", validateThrow ?? "PASS");
        // hardening (source: "throw MapConfigurationException when Error-level results exist" -- must throw when the assembly contains an Error-level pair)
        if (validateThrow == null || !validateThrow.Contains("Exception"))
            OutputHelper.Error($"602-validate-or-throw: Error-level results should throw a NCMapper exception (actual: {validateThrow ?? "no exception"})");

        var assemblyResults = ValidationScenarios.ValidateAssembly();
        OutputHelper.Dump("602-validate-assembly", $"Assembly results: {assemblyResults.Count}", "");
        // hardening (expected-value source: Validate(assembly) assembly-specific overload -- results include type pairs inside that assembly)
        if (!assemblyResults.Any(r => r.TargetType == typeof(UserDto)))
            OutputHelper.Error("602-validate-assembly: assembly-scoped Validate should include UserEntity→UserDto pair");

        var nullResult = ValidationScenarios.MapNullSource();
        OutputHelper.Dump("602-map-null", "Map(null)", nullResult == null ? "null ✓" : "unexpected");
        // hardening (expected-value source: NCMapper null semantics "what comes in goes out unchanged" -- mapping a null source returns null)
        if (nullResult != null)
            OutputHelper.Error("602-map-null: Map(null) should return null (null passes through)");

        var src = new UserEntity { Id = 1, Name = "Trace", Age = 25, Email = "trace@test.com" };
        var traceLines = ValidationScenarios.TraceToWriter(src);
        OutputHelper.Dump("602-trace-writer", $"StringWriter lines", traceLines);
        // hardening (expected-value source: Trace output-channel contract -- StringWriter captures at least 1 line)
        if (traceLines < 1)
            OutputHelper.Error($"602-trace-writer: Trace output should capture at least 1 line (actual: {traceLines})");

        var logCount = ValidationScenarios.TraceLogCallback(src);
        OutputHelper.Dump("602-trace-logcallback", $"LogCallback messages", logCount);
        // hardening (expected-value source: LogCallback integration contract)
        if (logCount < 1)
            OutputHelper.Error($"602-trace-logcallback: LogCallback should capture at least 1 message (actual: {logCount})");

        var traced = ValidationScenarios.TraceMapping(src);
        OutputHelper.Dump("602-trace-mapping", src, traced);
        // hardening (structural: the Trace switch does not affect mapping results -- output fields stay complete)
        if (traced.Name != "Trace" || traced.Email != "trace@test.com")
            OutputHelper.Error($"602-trace-mapping: tracing should not alter mapping output (actual: {traced.Name}/{traced.Email})");

        var errorDiag = ValidationScenarios.DiagnoseError();
        OutputHelper.Dump("602-error-diagnostics", "int→string built-in conversion (no exception path)", errorDiag ?? "no exception (converted)");
        // hardening (measured correction: int->string goes through the built-in conversion without throwing -- the original DumpExpectedFailure label vs. the actual behavior
        // contradiction was adjudicated into a compatible-conversion demo (boss approved option B); the MapException runtime-trigger demo is carried by f9 empty-string enumeration / depth-limit overflow)
        if (errorDiag != null && !errorDiag.Contains("Exception"))
            OutputHelper.Error($"602-error-diagnostics: thrown exception should be a NCMapper exception type (actual: {errorDiag})");

        // supplemental demo (ValidationEnabled switch dual-state; expected-value source: ValidationEnabled contract -- when !ValidationEnabled
        // Validate() always returns an empty list; after restoring true it is non-empty -- the [MapFrom] pairs sharing the same source as 602-validate-all do exist)
        var (offCount, onCount) = ValidationScenarios.ToggleValidationSwitch();
        OutputHelper.Dump("602-validation-toggle", $"Off={offCount}, Restored={onCount}", "");
        if (offCount != 0 || onCount <= 0)
            OutputHelper.Error($"602-validation-toggle: ValidationEnabled=false should yield 0 results, restored should be >0 (actual: {offCount}/{onCount})");

        // supplemental demo (PrintReport overload dual-state; expected-value source: MapValidator showOk parameter contract -- showOk=false skips the OK row
        // (report rows contain TargetType.Name while title/statistics rows contain no type name; "UserDto" is not a substring of "UserEntity"/"BadDto", so no collision);
        // :388 titles in both languages contain NCMapper (ErrorMessages.cs:945-948); :406 tail is a hardcoded separator line of 42 "=" characters)
        var (reportFiltered, reportFull) = ValidationScenarios.PrintReportToWriters();
        OutputHelper.Dump("602-print-report", $"Filtered lines: {reportFiltered.Split('\n').Length}, Full lines: {reportFull.Split('\n').Length}", "");
        if (!reportFiltered.Contains("BadDto") || reportFiltered.Contains("UserDto"))
            OutputHelper.Error("602-print-report: default showOk=false should drop the OK row (UserDto) and keep the Warn row (BadDto)");
        if (!reportFull.Contains("UserDto") || !reportFull.Contains("NCMapper")
            || !reportFull.Contains("=========================================="))
            OutputHelper.Error("602-print-report: showOk=true should print all rows with title and 42-equals trailing separator");
    }
}
```

`Validate()` scans all declared mapping type pairs in the assembly and returns a result categorized as OK / Warn / Error. An Error-level configuration means the mapping will fail at runtime and must be corrected before release; a Warn-level report indicates improvement opportunities (e.g., nonstandard attribute placement).

In production, perform full validation at startup using `ValidateOrThrow()`, which throws an exception immediately upon encountering any Error-level configuration ([Validation and Diagnostics](En-Infrastructure-Validation)):

```csharp
public static class ValidationScenarios
{
```

```csharp
public static List<MapValidationResult> ValidateAll()
    => Mapper.Validate();
```

```csharp
public static MapValidationResult ValidateMapping()
    => MapValidator.ValidateMapping(typeof(UserEntity), typeof(UserDto));
```

```csharp
public static string? ValidateOrThrowDemo()
{
    try
    {
        Mapper.ValidateOrThrow();
        return null;
    }
    catch (MapException ex)
    {
        return $"{ex.GetType().Name}: {ex.Message}";
    }
}
```

```csharp
public static List<MapValidationResult> ValidateAssembly()
    => Mapper.Validate(typeof(UserEntity).Assembly);
```

```csharp
public static UserDto? MapNullSource()
    => Mapper.Map<UserEntity, UserDto>(null!);
```

```csharp
public static UserDto TraceMapping(UserEntity src)
{
    MapTracer.GloballyEnabled = true;
    var result = Mapper.Map<UserEntity, UserDto>(src)!;
    MapTracer.GloballyEnabled = false;
    return result;
}
```

```csharp
public static int TraceToWriter(UserEntity src)
{
    var sw = new StringWriter();
    Mapper.TraceEnabled = true;
    Mapper.TraceOutput = sw;
    Mapper.Map<UserEntity, UserDto>(src);
    Mapper.TraceEnabled = false;
    return sw.ToString().Split('\n').Length;
}
```

```csharp
public static int TraceLogCallback(UserEntity src)
{
    var messages = new List<string>();
    MapTracer.LogCallback = msg => messages.Add(msg);
    try
    {
        Mapper.TraceEnabled = true;
        Mapper.Map<UserEntity, UserDto>(src);
        return messages.Count;
    }
    finally
    {
        MapTracer.LogCallback = null;
        Mapper.TraceEnabled = false;
    }
}
```

```csharp
public static bool TraceOptionsFactory()
{
    var opts = MapTraceOptions.Enable();
    return opts.Enabled;
}
```

```csharp
public static (int OffCount, int OnCount) ToggleValidationSwitch()
{
    Mapper.ValidationEnabled = false;
    int off;
    try { off = ValidateAll().Count; }
    finally { Mapper.ValidationEnabled = true; }
    return (off, ValidateAll().Count);
}
```

```csharp
public static (string Filtered, string Full) PrintReportToWriters()
{
    var reportResults = new List<MapValidationResult>
    {
        new() { SourceType = typeof(UserEntity), TargetType = typeof(UserDto),
                Level = MapValidationLevel.OK, MappedCount = 5, TotalCount = 5 },
        new() { SourceType = typeof(UserEntity), TargetType = typeof(BadDto),
                Level = MapValidationLevel.Warn, MappedCount = 0, TotalCount = 1,
                UnmappedProperties = new List<string> { "Id" } },
    };
    var swFiltered = new StringWriter();
    MapValidator.PrintReport(reportResults, swFiltered);
    var swFull = new StringWriter();
    MapValidator.PrintReport(reportResults, swFull, showOk: true);
    return (swFiltered.ToString(), swFull.ToString());
}
```

```csharp
public static string? DiagnoseError()
{
    try
    {
        var entity = new UserEntity { Id = 1, Name = "Test" };
        Mapper.Map<UserEntity, BadDto>(entity);
        return null;
    }
    catch (MapException ex)
    {
        return $"{ex.GetType().Name}: {ex.Message}";
    }
}
```

```csharp

    // ===== Scenario registration entry =====
    public static void Run()
    {
        var results = ValidationScenarios.ValidateAll();
        OutputHelper.Dump("602-validate-all", $"Count: {results.Count}", results.Select(r => new { r.Level, r.Message }).ToList());
        // hardening (expected-value source: "scan all type pairs annotated with [MapFrom]" semantics)
        if (results.Count <= 0 || !results.Any(r => r.TargetType == typeof(UserDto)))
            OutputHelper.Error($"602-validate-all: Validate() should scan [MapFrom] pairs including UserEntity→UserDto (actual: {results.Count} results)");

        var single = ValidationScenarios.ValidateMapping();
        OutputHelper.Dump("602-validate-single", "UserEntity→UserDto", new { single.Level, single.Message });
        // hardening (source: MapValidationResult field contract -- MappedCount/TotalCount structural consistency)
        if (single.MappedCount <= 0 || single.TotalCount < single.MappedCount)
            OutputHelper.Error($"602-validate-single: UserEntity→UserDto should map ≥1 property with TotalCount ≥ MappedCount (actual: {single.MappedCount}/{single.TotalCount})");

        var validateThrow = ValidationScenarios.ValidateOrThrowDemo();
        OutputHelper.DumpExpectedFailure("602-validate-or-throw", "ValidateOrThrow", validateThrow ?? "PASS");
        // hardening (source: "throw MapConfigurationException when Error-level results exist" -- must throw when the assembly contains an Error-level pair)
        if (validateThrow == null || !validateThrow.Contains("Exception"))
            OutputHelper.Error($"602-validate-or-throw: Error-level results should throw a NCMapper exception (actual: {validateThrow ?? "no exception"})");

        var assemblyResults = ValidationScenarios.ValidateAssembly();
        OutputHelper.Dump("602-validate-assembly", $"Assembly results: {assemblyResults.Count}", "");
        // hardening (expected-value source: Validate(assembly) assembly-specific overload -- results include type pairs inside that assembly)
        if (!assemblyResults.Any(r => r.TargetType == typeof(UserDto)))
            OutputHelper.Error("602-validate-assembly: assembly-scoped Validate should include UserEntity→UserDto pair");

        var nullResult = ValidationScenarios.MapNullSource();
        OutputHelper.Dump("602-map-null", "Map(null)", nullResult == null ? "null ✓" : "unexpected");
        // hardening (expected-value source: NCMapper null semantics "what comes in goes out unchanged" -- mapping a null source returns null)
        if (nullResult != null)
            OutputHelper.Error("602-map-null: Map(null) should return null (null passes through)");

        var src = new UserEntity { Id = 1, Name = "Trace", Age = 25, Email = "trace@test.com" };
        var traceLines = ValidationScenarios.TraceToWriter(src);
        OutputHelper.Dump("602-trace-writer", $"StringWriter lines", traceLines);
        // hardening (expected-value source: Trace output-channel contract -- StringWriter captures at least 1 line)
        if (traceLines < 1)
            OutputHelper.Error($"602-trace-writer: Trace output should capture at least 1 line (actual: {traceLines})");

        var logCount = ValidationScenarios.TraceLogCallback(src);
        OutputHelper.Dump("602-trace-logcallback", $"LogCallback messages", logCount);
        // hardening (expected-value source: LogCallback integration contract)
        if (logCount < 1)
            OutputHelper.Error($"602-trace-logcallback: LogCallback should capture at least 1 message (actual: {logCount})");

        var traced = ValidationScenarios.TraceMapping(src);
        OutputHelper.Dump("602-trace-mapping", src, traced);
        // hardening (structural: the Trace switch does not affect mapping results -- output fields stay complete)
        if (traced.Name != "Trace" || traced.Email != "trace@test.com")
            OutputHelper.Error($"602-trace-mapping: tracing should not alter mapping output (actual: {traced.Name}/{traced.Email})");

        var errorDiag = ValidationScenarios.DiagnoseError();
        OutputHelper.Dump("602-error-diagnostics", "int→string built-in conversion (no exception path)", errorDiag ?? "no exception (converted)");
        // hardening (measured correction: int->string goes through the built-in conversion without throwing -- the original DumpExpectedFailure label vs. the actual behavior
        // contradiction was adjudicated into a compatible-conversion demo (boss approved option B); the MapException runtime-trigger demo is carried by f9 empty-string enumeration / depth-limit overflow)
        if (errorDiag != null && !errorDiag.Contains("Exception"))
            OutputHelper.Error($"602-error-diagnostics: thrown exception should be a NCMapper exception type (actual: {errorDiag})");

        // supplemental demo (ValidationEnabled switch dual-state; expected-value source: ValidationEnabled contract -- when !ValidationEnabled
        // Validate() always returns an empty list; after restoring true it is non-empty -- the [MapFrom] pairs sharing the same source as 602-validate-all do exist)
        var (offCount, onCount) = ValidationScenarios.ToggleValidationSwitch();
        OutputHelper.Dump("602-validation-toggle", $"Off={offCount}, Restored={onCount}", "");
        if (offCount != 0 || onCount <= 0)
            OutputHelper.Error($"602-validation-toggle: ValidationEnabled=false should yield 0 results, restored should be >0 (actual: {offCount}/{onCount})");

        // supplemental demo (PrintReport overload dual-state; expected-value source: MapValidator showOk parameter contract -- showOk=false skips the OK row
        // (report rows contain TargetType.Name while title/statistics rows contain no type name; "UserDto" is not a substring of "UserEntity"/"BadDto", so no collision);
        // :388 titles in both languages contain NCMapper (ErrorMessages.cs:945-948); :406 tail is a hardcoded separator line of 42 "=" characters)
        var (reportFiltered, reportFull) = ValidationScenarios.PrintReportToWriters();
        OutputHelper.Dump("602-print-report", $"Filtered lines: {reportFiltered.Split('\n').Length}, Full lines: {reportFull.Split('\n').Length}", "");
        if (!reportFiltered.Contains("BadDto") || reportFiltered.Contains("UserDto"))
            OutputHelper.Error("602-print-report: default showOk=false should drop the OK row (UserDto) and keep the Warn row (BadDto)");
        if (!reportFull.Contains("UserDto") || !reportFull.Contains("NCMapper")
            || !reportFull.Contains("=========================================="))
            OutputHelper.Error("602-print-report: showOk=true should print all rows with title and 42-equals trailing separator");
    }
}
```

Run validation:

```bash
dotnet run --project samples/NCMapper.Samples -- --scenario 602
```

---

## 6. Next Steps

- **Scenario walkthroughs**: Multi-source composition (`Compose`), ORM projection, deep cloning — see the `tutorials` directory  
- **How-to guides**: Search by specific problem — see the `how-to` directory (basic mapping, type conversion, collections, deep cloning, etc.)  
- **Conceptual explanations**: Dual-engine architecture rationale, ORM fallback mechanism, reverse-mapping semantics — see the `explanation` directory  

---

## Common Misuses

| Misuse | Symptom | Fix |
|--------|---------|-----|
| Calling `Mapper.Map` without declaring a mapping for the target type (no configuration class nor `[MapFrom]`) | Falls back to expression trees: functionality remains but compile-time diagnostics and generated code are lost | Declare with `cfg.For<TSource, TTarget>()`, or annotate the DTO with `[MapFrom(typeof(SourceType))]` |
| Inconsistent property names without explicit declaration | Target properties retain default values (mapping is silently omitted), with no warning | Use Fluent syntax `.Member(d => d.Target).From(s => s.Source)`; or use the `[MapProperty]` attribute |
| Confusing *mapping* with *conversion* | Expecting format transformation, but only getting raw value copying | Use *mapping* for property copying; use `[Convert]` or Fluent `.Convert` for type/format transformations |

---

## Quick Reference Table

| Step | API | Description |
|------|-----|-------------|
| Fluent mapping declaration | `[MapperConfig]` + `cfg.For<TSource, TTarget>()` | Configuration-class-based declaration; generates mapping code at compile time |
| Attribute-based mapping declaration (equivalent) | `[MapFrom(typeof(T))]` | Annotate DTOs; generates mapping code at compile time |
| Single-object mapping | `Mapper.Map<TSource, TTarget>(src)` | Creates a new target object |
| Post-mapping processing | `Mapper.Map(src, (s, t) => ...)` | Action callback to modify the target object |
| Updating an existing object | `Mapper.Map(src, target)` | Reuses the provided target instance (no new allocation) |
| List mapping | `Mapper.MapList<TSource, TTarget>(srcs)` | Batch-maps a collection |
| Extension methods | `src.MapToXxxDto()` | Direct source-generator invocation; requires `using NCMapper.Generated` |
| Projection | `fsql.Select<T>().AsDto().ToList<TDto>()` | SQL-side projection (ORM extension package) |
| Validation | `Mapper.Validate()` | Scans the assembly to validate mapping configurations |

---

## Related Documentation

- [Quick Start](En-GettingStarted-Quickstart): Installation and minimal usage  
- [Fluent Entry Point](En-Fluent-Basics): Chain-based declaration of all endpoints  
- [Basic Mapping](En-Declarative-Basics): Detailed explanation of mapping rules  
- [Custom Reverse Conversions](En-Declarative-Basics): Using `[Convert]`/`[ConvertBack]` for type conversions  
- [Explanation: Dual Engine](En-Explanation-SourceGenerator): Principles behind source generators and expression trees
