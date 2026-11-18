# Fluent Four-Terminal Operators: `MapWhen`, `MapCtorParam`, `MapSubclass`

> Advanced Fluent terminal operators — conditional guarding, constructor parameter binding, and polymorphic subtype dispatch. For authoritative definitions of channel asymmetry and feature-side equivalence of the four terminals, see [api-comparison](https://github.com/hchxxzx/NCMapper/blob/main/docs/en-US/reference/api-comparison.md); `MapCtorParam` is Fluent-exclusive (no feature-side counterpart exists).

## `MapWhen`: Conditional Guard

`MapWhen` is a three-part configuration terminal for `.Member`: it declares a **conditional guard** on the target field anchored by `.Member`. The mapping assignment for that field executes *only* when the predicate evaluates to `true` ("true → map", hence the name’s polarity). Guards may anchor onto two kinds of source mapping carriers: auto-matched same-named source properties, or explicitly declared `From` sources. It composes legally with companion terminals (`Convert`, `Mask`) within the same member segment.

**Two overloads correspond to two predicate parameter shapes**, both attached to the `MemberHead`/`MemberConfig` member segment:

| Overload | Predicate Parameter | Shape |
| --- | --- | --- |
| `MapWhen(Func<TProp, bool>)` | Source field value (the source value mapped to the anchored field; `TProp` is already fixed by the `Member` anchor) | T1 — Field Value (most common; **non-generic** — inline lambdas work directly) |
| `MapWhen<TInput>(Func<TInput, bool>)` | Entire source object (`TInput` = `TSource`) | T2 — Full Source (multi-field evaluation; **explicit type argument required** — inline lambdas lack inference context; write `.MapWhen<SourceType>(...)`; supplying a type argument neither equal to `TProp` nor `TSource` triggers `NCMAP_F71`) |

- **Shape A (named static method group)**: `public/internal static bool M(T)` (visible from the same assembly as generated code) — use `MapWhen(M)` for T1 (parameter type = source field type), or `MapWhen<TSource>(M)` for T2 (parameter type = source entity type);  
- **Shape B (capture-free inline lambda)**: expression-bodied lambda; the transcription engine rewrites it using symbol-level fully qualified names and embeds it directly into generated code (no runtime delegate, AOT-friendly; T1 works directly, T2 requires explicit type argument);  
- **Feature-side**: `[MapWhen(nameof(HasContent))]` (property-level, `Inherited = true`, singleton instance): the predicate method is resolved *by name* on the **declaring type of the annotated property** (self-contained per-type resolution, consistent with the single-parameter form of `[Convert(string)]`); expressiveness is asymmetric: feature arguments must be compile-time constants, so only Shape A is supported; inline transcription (Shape B) is Fluent-exclusive.

**Key Points**:

- **Execution Order = Condition → Conversion → Assignment**: the condition sees the *pre-conversion* source field value; combining `From` + `MapWhen` in the same member segment is legal, and the predicate reads the raw source field value—not the converted result;  
- **False condition skips assignment**: newly constructed objects retain their initializer values (or `default` if none); `_Update` paths preserve existing destination values; constructor-mapped targets are explicitly assigned `default`;  
- **Single-condition constraint**: declaring `MapWhen` twice on the same property is disallowed (`F44`); use negated predicates for negative filtering, and combine multiple criteria inside a single predicate. **`IgnoreWhen`-style negative entry points are never implemented**: negation is semantically equivalent and handled entirely within the predicate — no second API surface is provided;  
- **Reverse mapping ignores this declaration**: guards apply *only* to forward mapping (Entity → DTO);  
- **PATCH idiom**: `.Member(d => d.Name).MapWhen(DtoRules.NotNull)` expresses “`null` = not provided” → skip assignment (guards skip mapping only; they do *not* distinguish “not provided” from “explicitly cleared”; precise semantics require caller-side pre-checking);  
- **`FromSource` blocks**: `MapWhen` on `Member` chains *inside* a `FromSource` block has real emission targets (sub-mappings inside the block perform actual assignments); `MapWhen` anchored on a property covered *only* via cross-source `FromSource` on the main chain triggers `NCMAP_F45`.

**Diagnostics** (Trigger Conditions & Remediation):

| Code | Trigger Condition | Remediation |
| --- | --- | --- |
| `NCMAP_F40` | Shape A method group contract violation (unresolvable / non-static / insufficient visibility / signature mismatch / missing implicit conversion) | Predicate must conform to `public/internal static bool M(T)`, where `T` is either the source field type or the source entity type |
| `NCMAP_F41` | Shape B inline lambda captures variables or accesses private members (transcription prohibition) | Extract into a named static method and switch to Shape A |
| `NCMAP_F42` | Shape B inline lambda contains statement bodies or disallowed AST nodes (e.g., `dynamic`, `unsafe`, `await`, query syntax; whitelist includes member chains, arithmetic/comparison, null-conditional access, static/instance invocations, nameliterals) | Same as above |
| `NCMAP_F43` | Anchored field has no mappable source (no auto-matched source and no explicit `From`, or excluded by `Ignore`; guard will never activate) | Fix field name (often a typo) or declare the mapping before attaching the guard |
| `NCMAP_F44` | Duplicate `MapWhen` declarations on the same property (single-condition rule) | Merge criteria into one predicate |
| `NCMAP_F45` | Main-chain `MapWhen` anchors a property covered *only* via cross-source `FromSource` (main-chain `Compose` does not expand per-property assignment chains; guard has no emission target) | Declare the guard *inside* the `FromSource` block |
| `NCMAP041` | Feature-side `[MapWhen]` predicate resolution failure (method not found / ambiguous overloads / non-static / insufficient visibility / signature mismatch / parameter type neither matches source field type nor source entity type) | Predicate must be declared on the type containing the annotated property; signature must match *exactly* one of the T1/T2 shapes |

**Projection Behavior**: Projection paths always degrade (guard predicates are CLR delegates and cannot be translated to SQL; classified under `MapWhen`, same category as `[Mask]`/`[Convert]`). See [ORM Degradation Mechanism §2.3](En-Explanation-OrmDegradation).

**Runnable Examples** (`dotnet run --scenario 105` for live validation; all four shapes — named method group, inline transcription, full-source, and same-anchor composition — coexist in one chain):

```csharp
[MapperConfig]
public class MapWhenFluentMapper
{
```

```csharp
    public static void Configure(FluentMappingConfig cfg)
    {
        cfg.For<MwItemEntity, MwItemDto>()
           .Member(d => d.Name).MapWhen(MwRules.HasContent)
           .Member(d => d.Score).MapWhen<MwItemEntity>(s => s.Score >= 90)
           .Member(d => d.KindTag).From(s => s.Kind)
           .Member(d => d.KindTag).MapWhen<MwItemEntity>(MwRules.IsKindA)
           .Member(d => d.BoundedScore).From(s => s.BoundedSource)
           .Member(d => d.BoundedScore).MapWhen<MwItemEntity>(s => s.BoundedSource > 0);
    }
}
```

Feature-side property-level guard (predicate method declared on the DTO itself — self-contained per-type):

```csharp
[MapFrom(typeof(MwItemEntity))]
public class MwAttrItemDto
{
```

```csharp
public int Id { get; set; }
```

```csharp
[MapWhen(nameof(HasContent))]
public string Name { get; set; } = "";
```

```csharp
public int Score { get; set; }
```

```csharp
    public static bool HasContent(string value) => !string.IsNullOrWhiteSpace(value);
}
```

Scenario output validates skip semantics: all-true → full mapping; false condition on new object → retains default; `_Update` with false condition → preserves existing value, true condition → updates normally; feature-side behavior is isomorphic:

```csharp
public static void Run()
{
    // 1. Fluent all-true: all four guards hit
    var item = new MwItemEntity { Id = 1, Name = "alpha", Score = 95, Kind = "A", BoundedSource = 7 };
    var dto = FluentSide(item);
    OutputHelper.Dump("105-mapwhen-all-true", item, dto);
    if (dto.Name != "alpha" || dto.Score != 95 || dto.KindTag != "A" || dto.BoundedScore != 7)
        OutputHelper.Error($"105-mapwhen-all-true: all-true scenario should map everything (Name={dto.Name}, Score={dto.Score}, KindTag={dto.KindTag}, BoundedScore={dto.BoundedScore})");

    // 2. Fluent all-false (new instance): false condition -- keep default / initializer values
    var item2 = new MwItemEntity { Id = 2, Name = "", Score = 10, Kind = "B", BoundedSource = 0 };
    var dto2 = FluentSide(item2);
    OutputHelper.Dump("105-mapwhen-all-false", item2, dto2);
    if (dto2.Name != "" || dto2.Score != 0 || dto2.KindTag != "" || dto2.BoundedScore != 0)
        OutputHelper.Error($"105-mapwhen-all-false: false condition should keep defaults (Name=\"{dto2.Name}\", Score={dto2.Score}, KindTag=\"{dto2.KindTag}\", BoundedScore={dto2.BoundedScore})");
    if (dto2.Id != 2)
        OutputHelper.Error($"105-mapwhen-all-false: unguarded property Id should map as usual (actual: {dto2.Id})");

    // 3. Fluent _Update: false condition -- keep dst existing values; true condition -- update
    var existing = new MwItemDto { Id = 3, Name = "keep-me", Score = 77, KindTag = "keep-tag", BoundedScore = 55 };
    var item3 = new MwItemEntity { Id = 4, Name = "", Score = 95, Kind = "B", BoundedSource = 3 };
    FluentUpdate(item3, existing);
    OutputHelper.Dump("105-mapwhen-update-keep", item3, existing);
    if (existing.Name != "keep-me")
        OutputHelper.Error($"105-mapwhen-update-keep: Name should keep existing value keep-me when condition is false (actual: {existing.Name})");
    if (existing.KindTag != "keep-tag")
        OutputHelper.Error($"105-mapwhen-update-keep: KindTag should keep existing value keep-tag when condition is false (actual: {existing.KindTag})");
    if (existing.Score != 95 || existing.BoundedScore != 3)
        OutputHelper.Error($"105-mapwhen-update-keep: true-condition properties should update (Score={existing.Score}, BoundedScore={existing.BoundedScore})");

    // 4. Attribute side [MapWhen]: property-level guard (predicate method declared on the DTO itself)
    var attrDto = AttributeSide(item);
    OutputHelper.Dump("105-mapwhen-attr", item, attrDto);
    if (attrDto.Name != "alpha")
        OutputHelper.Error($"105-mapwhen-attr: true predicate should map Name (actual: {attrDto.Name})");
    var attrDto2 = AttributeSide(item2);
    OutputHelper.Dump("105-mapwhen-attr-false", item2, attrDto2);
    if (attrDto2.Name != "")
        OutputHelper.Error($"105-mapwhen-attr-false: false predicate should keep default (actual: \"{attrDto2.Name}\")");
}
```

Runnable demonstration of `MapWhen` inline lambda transcription (Scenario 108):

```csharp
public static void InlinePassthrough()
{
    var pass = Mapper.Map<InlineScoreEntity, InlineScoreDto>(new InlineScoreEntity { Score = 85, Name = "pass" });
    var blocked = Mapper.Map<InlineScoreEntity, InlineScoreDto>(new InlineScoreEntity { Score = 40, Name = "blocked" });
    OutputHelper.Dump("108-inline-passthrough",
        "captureless inline predicate Score>=60: pass=85 / blocked=40", new[] { pass, blocked });
    // Assert: the true path applies the mapping while the false path is intercepted by the guard (demo is valid once guard semantics are observable;
    // Map returns a nullable, so `?.` turns a "null return" into an assert failure instead of a null-reference crash)
    if (pass?.Score != 85)
        OutputHelper.Error("108-inline-passthrough: mapping not applied when guard is true");
    if (blocked?.Score != 0)
        OutputHelper.Error("108-inline-passthrough: not blocked when guard is false (Score should stay at default 0)");
}
```

```csharp
public static void CapturedExtractedToStatic()
{
    // [X] compile-time rejected form (F41: captures outer state) -- cannot be embedded in a runnable project:
    //    var threshold = 60;
    //    cfg.For<S, T>().Member(d => d.Score).MapWhen<S>(s => s.Score >= threshold);  // F41 Error
    //
    // [OK] extracted to a static method group (the actual declaration of this scenario, see InlineThresholdMapper):

    var pass = Mapper.Map<InlineScoreEntity, InlineThresholdDto>(new InlineScoreEntity { Score = 72, Name = "static-pass" });
    var blocked = Mapper.Map<InlineScoreEntity, InlineThresholdDto>(new InlineScoreEntity { Score = 30, Name = "static-blocked" });
    OutputHelper.Dump("108-captured-extracted",
        "captured scenario extracted to static method group (threshold 60): pass=72 / blocked=30", new[] { pass, blocked });
    // Assert: the static method group predicate takes effect at runtime (threshold decision correct; `?.` as above, a null result lands as an assert failure)
    if (pass?.Score != 72 || blocked?.Score != 0)
        OutputHelper.Error("108-captured-extracted: static method group guard did not apply by threshold");
}
```

## `MapCtorParam`: Explicit Constructor Parameter Binding

`.MapCtorParam` explicitly binds a source property value to a specified **parameter** of a public constructor on the target type. It applies when the target type has **no public parameterless constructor**: pure constructor parameters correspond to no target properties (immutable parameterized classes — no writable destination for `.Member`, and auto-name matching fails), leaving a binding gap filled by two-point injection.

**Two Shapes**:

| Shape | Signature | Source Anchoring |
| --- | --- | --- |
| Shape 1 (Primary, Recommended) | `MapCtorParam<TSrcProp>(string paramName, Expression<Func<TSource, TSrcProp>> sourceProp)` | Single-segment pure property-path lambda; `TSrcProp` inferred from lambda return type; multi-segment chains/method calls (non-pure paths) are rejected per existing lambda diagnostics |
| Shape 2 (Secondary) | `MapCtorParam(string paramName, string sourcePropertyName)` | Source property name as string (suitable for dynamic/no-type-context scenarios); misspelled names or missing public getters trigger `NCMAP_F51` at generation time (fail-fast — no silent null binding) |

**Key Points (Two-Point Injection)**:

- **Constructor Selector Weighting**: candidate public constructors whose parameter names match the bound parameter name receive priority; ties are broken mechanically by “most parameters first”;  
- **Parameter Matching Priority**: during construction, constructor arguments are resolved first from the explicit binding table, then fall back to same-name matching;  
- Parameter name matching is **case-insensitive**; `ref`/pointer parameters are *not bindable*;  
- **`record` Boundary Case**: `record` positional parameters correspond to same-named `init` properties; existing `.Member(d => d.X).From(...)` declarations suffice to feed the constructor (matching key = target property name); `MapCtorParam` is a convenience supplement for “no-target-property anchoring”, *not* a requirement for `record`s;  
- **Channel Asymmetry (Fluent-Exclusive)**: no feature-side counterpart exists (declarative attributes cannot express two-point constructor parameter injection; `PublicApi` lacks `MapCtorParamAttribute`). DTOs declared via `[MapFrom]` channel *cannot* declare this terminal; if binding is needed, move the pair to Fluent-channel declaration (dual-channel declaration for the same pair is mutually exclusive, triggering `NCMAP_F11`), or add same-named properties to the target for auto-matching.

**Diagnostics** (Trigger Conditions & Remediation):

| Code | Trigger Condition | Remediation |
| --- | --- | --- |
| `NCMAP_F51` | Bound source property does not exist or lacks a public readable getter (Shape 2 string parsing failure; Shape 1 non-pure path rejection under same rules) | Pass a single-segment lambda (Shape 1) or a valid public property name (Shape 2) |
| `NCMAP_F52` | Target type declares no public constructor accepting a bindable parameter with the given name (message lists available parameter names) | Correct the parameter name (case-insensitive); `ref`/pointer parameters are not bindable |
| `NCMAP_F53` | Duplicate binding to the same constructor parameter, or conflict between binding and an explicit `From` entry targeting the same parameter (contradictory declarations — fail-fast, no silent override) | Remove one declaration; for `record` name-mismatch cases, existing `.Member(...).From(...)` suffices |
| `NCMAP_F54` | Multiple public constructors tie for maximum parameter count (Info-level hint: selector silently picks by parameter count) | Use `.MapCtorParam` bindings to resolve constructor selection explicitly |

**Projection Behavior**: This terminal is *not* included in the untranslatable classification set (`ClassifyUntranslatableDeclaration` has no `MapCtorParam` category) and does *not* trigger projection degradation: pairs containing only pure binding declarations (plus pure `From`/`Ignore`) still project on the SQL side; degradation is triggered only if the same pair also contains `Mask`/`Convert`/`FromJson`/hooks/`MapWhen`/`FromSource` declarations — those determine degradation.

**Runnable Examples** (`dotnet run --scenario 106` for live validation; both shapes + `record` boundary clarification, including element-level usage with `.MapList`):

```csharp
[MapperConfig]
public class CtorParamFluentMapper
{
```

```csharp
    public static void Configure(FluentMappingConfig cfg)
    {
        // Form 1 (primary, recommended): source-lambda symbol anchor (single-segment pure property path)
        cfg.For<CpPersonEntity, CpPersonView>()
           .MapCtorParam("name", p => p.FullName)
           .MapCtorParam("age", p => p.Age);

        // Form 2 (secondary): source property-name string (generation-time symbol resolution + typo diagnostic F51)
        cfg.For<CpOrderEntity, CpOrderView>()
           .MapCtorParam("orderNo", "OrderNo")
           .MapCtorParam("id", "Id");

        // record scenario: the existing .Map suffices (match key = target property name, ctor params receive it automatically)
        cfg.For<CpPersonEntity, CpRecordDto>()
           .Member(d => d.Name).From(s => s.FullName)
           .Member(d => d.Age).From(s => s.Age);
    }
}
```

## MapSubclass: Polymorphic Subtype Mapping

`.MapSubclass<TSrcDerived, TTargetDerived>()` registers a pair of subtype mappings for the current (TSource, TTarget) **base-class mapping pair**. At runtime, the base-class mapping routes to the dedicated subclass mapping body based on the source instance’s **actual type**, using an `isinst` dispatch chain. This feature is designed for polymorphic list and polymorphic field scenarios where base-class entities map to base-class DTOs, and derived entities map to derived DTOs (including derived-specific fields).

**Syntax** (class-level terminal—applies to the entire pair, not individual properties):

| Declaration Side | Form | Anchoring Requirement |
| --- | --- | --- |
| Fluent | `cfg.For<TEntity, TBaseDto>().MapSubclass<TDerived, TDerivedDto>()` (supports chaining multiple pairs) | `cfg.For` anchors the base-class pair; the DTO side must *not* be annotated with `[MapFrom]` (dual-channel declaration within the same pair is mutually exclusive — error `NCMAP_F11`) |
| Attribute | `[MapFrom(typeof(TEntity))]` + `[MapSubclass(typeof(TDerived), typeof(TDerivedDto))]` applied to the base-class DTO (type-level, multi-instance: each instance registers one pair) | The annotated class must also carry `[MapFrom(typeof(BaseSource))]`; missing anchoring triggers `NCMAP_F49` |

**Dispatch Semantics** (consistent across the four families: `Map`, `_Update`, `MapList`, `MapListInto`):

- **Assignable Match**: A match occurs when `src is TSrcDerived`; if no exact match is registered, the dispatch falls back to the **closest registered ancestor level**.
- **Most-Derived-First Priority**: When multiple registrations match simultaneously, arbitration proceeds lexicographically by *(source-side inheritance distance, target-side inheritance distance)*. Partially overlapping registrations (e.g., same source type at different inheritance levels, or same source with different target types) are legal and do not trigger diagnostics.
- **Base-Class Fallback**: If no registered subclass matches—including unregistered third-party derived types—the base-class mapping body executes; subclass-specific fields retain their default values.
- **Dual-Instance Matching** (`_Update`/`MapListInto`): The subclass body is invoked only if *both* `src` and `dst` satisfy `isinst` against their respective registered subclass types. If `dst`’s runtime type is *not* a registered subclass target, execution falls back to the base-class body (subclass-specific fields are *not* written).
- **Reverse Mapping**: Each subclass pair automatically generates reverse mappings and reverse direct-call overloads via the reverse-registration pipeline (registrations are *not* one-way). Reverse base-class mappings do *not* participate in dispatch (the reverse target is an existing entity instance supplied by the caller); asymmetry is surfaced via `NCMAP_F50` (Info-level diagnostic).

**Inheritance Constraints and Boundaries**:

- **Two-Channel Constraint Enforcement**:  
  - Fluent-side generic constraints (`where TSrcDerived : TSource`) are enforced by the C# compiler at the call site (errors `CS0311`/`CS0314`).  
  - Attribute-side `typeof` arguments have *no compile-time constraint*; invalid inheritance relationships trigger `NCMAP_F46` during configuration extraction.
- `TTargetDerived == TTarget` (polymorphic source, converged target) is a valid use case.  
  `TSrcDerived == TSource` (registering the base class itself) causes infinite self-referential dispatch and is rejected with `NCMAP_F47`, as is duplicate registration of the *exact same* `(TSrcDerived, TTargetDerived)` pair.
- Registration fails with `NCMAP_F48` if the subclass target type has no public mappable surface or violates construction constraints (e.g., synthesized snapshot is skipped or yields zero property mappings).
- `[MapSubclass]` has `Inherited = false` (derived DTOs do *not* inherit superclass’s subclass registrations) and `AllowMultiple = true` (supports multiple instances registering multiple pairs).

**Diagnostics** (Trigger Conditions & Remediation):

| Code | Channel | Trigger Condition | Remediation |
| --- | --- | --- | --- |
| `NCMAP_F46` | Attribute-only | `[MapSubclass(typeof(S), typeof(T))]` arguments violate inheritance requirements: `S` must derive from the base-pair source type, and `T` must derive from the base-pair target type. (No generic constraints exist for attributes; this check runs during configuration extraction.) | Correct the `typeof` arguments. Equivalent Fluent errors are caught by the compiler (`CS0311`/`CS0314`) at the call site and *do not* emit this code. |
| `NCMAP_F47` | Universal | Duplicate registration of the *identical* `(TSrcDerived, TTargetDerived)` pair (first registration retained), or registration of `TSrcDerived == TSource` (self-registration causing infinite dispatch, explicitly disallowed). Partial overlaps are legal and resolved silently via most-derived-first arbitration. | Remove the duplicate or self-registration. |
| `NCMAP_F48` | Universal | Registered subclass pair yields no mappable output: the subclass target type lacks a public mappable surface or violates construction constraints (synthesized snapshot skipped or zero-property mapping). | Expose public mappable properties and ensure the subclass target is constructible. |
| `NCMAP_F49` | Attribute-only | `[MapSubclass]` is applied to a class lacking the required anchoring `[MapFrom(typeof(BaseSource))]`, meaning the base-class mapping pair does not exist and this registration is orphaned (unreferenced by any dispatch surface). | Add `[MapFrom(typeof(BaseSource))]`, or switch to the Fluent channel (`cfg.For` provides implicit anchoring). |
| `NCMAP_F50` | Universal (Info) | A registered `MapSubclass` pair exhibits silent behavior: `"reverse-asymmetry"` (reverse base-class mapping is generated but never dispatched, so subclass-specific fields remain unfilled) or `"dual-instance-fallback"` (dual-instance matching fell back to the base-class body). | Expected semantic behavior—no action required. To populate subclass fields, verify the runtime type of `dst`. |

**Projection Behavior**: Base-class mapping pairs registered with `MapSubclass` **always degrade** under ORM projection (the `isinst` dispatch chain cannot be translated to SQL; classified as `SubclassDispatch`). `[MapSubclass]` implements `IProjectionPolicy`, aligning its projection semantics with `[Mask]`, `[Convert]`, and `[MapWhen]`.

**Dual-Channel Consistency** (two distinct perspectives—do *not* conflate):  
- **Functional Symmetry**: Fluent `.MapSubclass` and attribute `[MapSubclass]` are semantically equivalent; both share identical dispatch logic.  
- **Diagnostic Asymmetry**: Error codes `F46` and `F49` are *attribute-only*. Equivalent Fluent errors are caught by the C# compiler (`CS0311`/`CS0314`) at the call site—these diagnostics are unreachable by the generator, and users should *never* expect to see `F46` or `F49` in Fluent usage.

**Runnable Example** (`dotnet run --scenario 107` for live validation; covers all four dispatch families, fallback, reverse mapping, and attribute-side registration):

```csharp
[MapFrom(typeof(ScAnimalEntity))]
[MapSubclass(typeof(ScDogEntity), typeof(ScAttrDogDto))]
[MapSubclass(typeof(ScCatEntity), typeof(ScAttrCatDto))]
public class ScAttrAnimalDto
{
```

```csharp
public string Name { get; set; } = "";
```

```csharp
    public double Weight { get; set; }
}
```

```csharp
public class ScAttrDogDto : ScAttrAnimalDto
{
```

```csharp
    public string Breed { get; set; } = "";
}
```

```csharp
public class ScAttrCatDto : ScAttrAnimalDto
{
```

```csharp
    public bool Indoor { get; set; }
}
```

```csharp
[MapperConfig]
public class SubclassFluentMapper
{
```

```csharp
    public static void Configure(FluentMappingConfig cfg)
    {
        // Pair-level terminal: register two subtype pairs (generic constraints CS0311/CS0314 intercepted at the call site -- a wrong inheritance relation fails to compile)
        cfg.For<ScAnimalEntity, ScAnimalDto>()
           .MapSubclass<ScDogEntity, ScDogDto>()
           .MapSubclass<ScCatEntity, ScCatDto>();
    }
}
```

```csharp
// 1. Fluent Map dispatch: Dog -> DogDto (subclass body, dedicated fields filled)
var dog = new ScDogEntity { Name = "Rex", Weight = 12.5, Breed = "Labrador" };
var dogDto = FluentSide(dog);
OutputHelper.Dump("107-subclass-map-dog", dog, dogDto);
var asDog = dogDto as ScDogDto;
if (asDog is null)
    OutputHelper.Error($"107-subclass-map-dog: DogEntity should dispatch to DogDto (actual: {dogDto.GetType().Name})");
else if (asDog.Breed != "Labrador" || asDog.Name != "Rex")
    OutputHelper.Error($"107-subclass-map-dog: subclass body should map dedicated fields (Breed={asDog.Breed}, Name={asDog.Name})");

// 2. Fluent Map dispatch: Cat -> CatDto
var cat = new ScCatEntity { Name = "Mia", Weight = 4.2, Indoor = true };
var catDto = FluentSide(cat);
OutputHelper.Dump("107-subclass-map-cat", cat, catDto);
var asCat = catDto as ScCatDto;
if (asCat is null)
    OutputHelper.Error($"107-subclass-map-cat: CatEntity should dispatch to CatDto (actual: {catDto.GetType().Name})");
else if (!asCat.Indoor)
    OutputHelper.Error($"107-subclass-map-cat: subclass field Indoor should be true");

// 3. Unregistered derived type falls back to the base catch-all body: Bird goes through the AnimalDto base body (subclass-dedicated fields have no source)
var bird = new ScBirdEntity { Name = "Kiwi", Weight = 0.9, Wingspan = 0.4 };
var birdDto = FluentSide(bird);
OutputHelper.Dump("107-subclass-fallback-bird", bird, birdDto);
if (birdDto.GetType() != typeof(ScAnimalDto))
    OutputHelper.Error($"107-subclass-fallback-bird: unregistered derived type should fall back to base body AnimalDto (actual: {birdDto.GetType().Name})");
if (birdDto.Name != "Kiwi" || birdDto.Weight != 0.9)
    OutputHelper.Error($"107-subclass-fallback-bird: fallback body should map base fields as usual (Name={birdDto.Name}, Weight={birdDto.Weight})");

// 4. MapList mixed list: per-element dispatch by runtime type + fallback
var zoo = new List<ScAnimalEntity> { dog, cat, bird };
var zooDtos = Mapper.MapList<ScAnimalEntity, ScAnimalDto>(zoo);
OutputHelper.Dump("107-subclass-maplist", zoo, zooDtos);
if (zooDtos is null || zooDtos.Count != 3)
    OutputHelper.Error("107-subclass-maplist: 3 elements should produce 3 DTOs");
else if (zooDtos[0] is not ScDogDto || zooDtos[1] is not ScCatDto || zooDtos[2] is not ScAnimalDto)
    OutputHelper.Error($"107-subclass-maplist: elements should dispatch one by one (actual: {zooDtos[0].GetType().Name}/{zooDtos[1].GetType().Name}/{zooDtos[2].GetType().Name})");

// 5. _Update dual-instance match: dst runtime type DogDto -- route to subclass body; dst runtime type base class -- fall back to base body (F50 dual-instance-fallback)
var dogExisting = new ScDogDto { Name = "old", Weight = 0, Breed = "keep-breed" };
FluentUpdate(dog, dogExisting);
OutputHelper.Dump("107-subclass-update-dispatch", dog, dogExisting);
if (dogExisting.Breed != "Labrador" || dogExisting.Name != "Rex")
    OutputHelper.Error($"107-subclass-update-dispatch: dual-instance match should route to subclass body (Name={dogExisting.Name}, Breed={dogExisting.Breed})");

var baseExisting = new ScAnimalDto { Name = "old", Weight = 0 };
FluentUpdate(dog, baseExisting);
OutputHelper.Dump("107-subclass-update-fallback", dog, baseExisting);
if (baseExisting.Name != "Rex" || baseExisting.Weight != 12.5)
    OutputHelper.Error($"107-subclass-update-fallback: non-subclass dst should fall back to base body and update common fields (Name={baseExisting.Name}, Weight={baseExisting.Weight})");

// 6. Reverse subclass pair (registration is not one-way; the reverse registration arm is produced automatically): DogDto -> DogEntity
var reverseSrc = new ScDogDto { Name = "Back", Weight = 9.9, Breed = "Corgi" };
var reverseEntity = Mapper.Map<ScDogDto, ScDogEntity>(reverseSrc);
OutputHelper.Dump("107-subclass-reverse", reverseSrc, reverseEntity);
if (reverseEntity is null || reverseEntity.Breed != "Corgi" || reverseEntity.Name != "Back")
    OutputHelper.Error($"107-subclass-reverse: reverse subclass pair should be auto-generated and map dedicated fields (Breed={reverseEntity?.Breed}, Name={reverseEntity?.Name})");
```

## `From` Terminal Family Composition and Runtime Metadata

The `.Member(dest).From(...)` terminal family supports multi-segment composition and cross-type binding (cross-type conversions are handled internally by generated code). Details of `Compose`-style cross-source declarations (shorthand + grouped blocks) are available at runtime via `RuntimeSnapshotStore.TryGetFluentDetailMeta` (corresponding to `reference/architecture-map.md` §6 `RuntimeComposeMapping`). All three composition forms—including detailed `Compose` metadata—are demonstrated and individually asserted in scenario 109 (`dotnet run --scenario 109`):

```csharp
[MapperConfig]
public class RcComposeMapper
{
```

```csharp
    public static void Configure(FluentMappingConfig cfg)
    {
        cfg.For<RcOrderEntity, RcOrderDto>()
           // cross-type From: int source -> string target (a type pair with no viable conversion reports NCMAP027 at generation time)
           .Member(d => d.ScoreText).From(s => s.Score)
           // From + Format + Mask (FormatThenMask: format first, then mask)
           // From + Format + Mask + ConvertBack written as one chained segment (FormatThenMask forward; ConvertBack closes the round-trip and clears NCMAP_F67)
           .Member(d => d.CreatedAt).From(s => s.CreatedAt).Format("yyyy-MM-dd").Mask<RcYearMask>()
           .Member(d => d.CreatedAt).ConvertBack((Func<string, DateTime>)RcParsers.ParseDate)
           // From + Mask + MapWhen (triple stacking: condition -> mask -> assign; the condition looks at the source field value before conversion)
           .Member(d => d.CardMasked).From(s => s.CardNo).Mask<MaskBankCard>().MapWhen(v => !string.IsNullOrWhiteSpace(v))
           // Compose shorthand: bind a single field to a sub-source
           .Member(d => d.CustomerName).FromSource<RcCustomerSub>(s => s.Name)
           // Compose group block: multiple fields on the same sub-source (From + Mask / From + Format + Mask inside the block)
           .FromSource<RcCustomerSub>(c =>
           {
               c.Member(d => d.CustomerPhone).From(s => s.Phone).Mask<MaskPhone>();
               c.Member(d => d.JoinedAt).From(s => s.MemberSince).Format("yyyy-MM-dd").Mask<RcYearMask>();
           });
    }
}
```

```csharp
public static void Run()
{
    var order = NewOrder();
    var customer = NewCustomer();

    // 1. Primary face: Mapper.Map (FromSource fields keep defaults; all main-chain stacking forms take full effect)
    var primary = Mapper.Map<RcOrderEntity, RcOrderDto>(order)!;
    OutputHelper.Dump("109-compose-primary-face",
        new { order, customer },
        new { primary.ScoreText, primary.CreatedAt, primary.CardMasked, primary.CustomerName, primary.CustomerPhone, primary.JoinedAt });

    if (primary.ScoreText != "42")
        OutputHelper.Error($"109-compose-primary-face: cross-type From (int -> string) output mismatch (actual: \"{primary.ScoreText}\")");
    if (primary.CreatedAt != "2026-**-**")
        OutputHelper.Error($"109-compose-primary-face: FormatThenMask (From+Format+Mask) output mismatch (actual: \"{primary.CreatedAt}\")");
    if (primary.CardMasked != "6222****0123")
        OutputHelper.Error($"109-compose-primary-face: From+Mask+MapWhen output mismatch (actual: \"{primary.CardMasked}\")");
    if (primary.CustomerName != "" || primary.CustomerPhone != "" || primary.JoinedAt != "")
        OutputHelper.Error("109-compose-primary-face: FromSource fields should keep defaults on primary face (materialized split)");

    // 2. MapWhen false condition: blank card number -- skip assignment, CardMasked keeps default
    var blankCard = NewOrder();
    blankCard.CardNo = "   ";
    var blankMapped = Mapper.Map<RcOrderEntity, RcOrderDto>(blankCard)!;
    OutputHelper.Dump("109-compose-mapwhen-false", new { blankCard.CardNo }, new { blankMapped.CardMasked });
    if (blankMapped.CardMasked != "")
        OutputHelper.Error($"109-compose-mapwhen-false: false guard should skip assignment (actual: \"{blankMapped.CardMasked}\")");

    // 3. Compose face: main chain + sub-source composed in one pass (fields carried by Compose details take values here)
    var composed = Mapper.Compose<RcOrderDto>(order, customer)!;
    OutputHelper.Dump("109-compose-composed-face",
        new { order, customer },
        new { composed.CustomerName, composed.CustomerPhone, composed.JoinedAt, composed.ScoreText, composed.CreatedAt });

    if (composed.CustomerName != "ZhaoLiu")
        OutputHelper.Error($"109-compose-composed-face: shorthand FromSource binding mismatch (actual: \"{composed.CustomerName}\")");
    if (composed.CustomerPhone != "137****2222")
        OutputHelper.Error($"109-compose-composed-face: in-block From+Mask output mismatch (actual: \"{composed.CustomerPhone}\")");
    if (composed.JoinedAt != "2024-**-**")
        OutputHelper.Error($"109-compose-composed-face: in-block Format output mismatch (actual: \"{composed.JoinedAt}\")");

    // 4. Runtime metadata: ComposeMappings non-empty and key fields aligned item by item (RuntimeComposeMapping consumer face)
    var (hit, composeMappings) = ReadComposeMetadata(typeof(RcOrderDto));
    OutputHelper.Dump("109-runtime-compose-meta", new
    {
        dto = typeof(RcOrderDto).Name,
        hit,
        count = composeMappings.Length,
        mappings = Array.ConvertAll(composeMappings, c => new
        {
            c.TargetPropertyName,
            c.SubSourceTypeName,
            c.SourcePathNames,
            c.HasMask,
            c.MaskTypeName,
            c.HasConverter,
            c.IsFromJson,
            c.HasIndex,
            c.FormatString,
        }),
    });

    if (!hit)
    {
        OutputHelper.Error("109-runtime-compose-meta: TryGetFluentDetailMeta should hit the on-state Fluent detail entry for RcOrderDto");
        return;
    }
    if (composeMappings.Length != 3)
        OutputHelper.Error($"109-runtime-compose-meta: ComposeMappings should carry 3 rows (CustomerName/CustomerPhone/JoinedAt), actual: {composeMappings.Length}");

    // 4a. Shorthand binding: target property name / sub-source type / source path segments
    var nameCm = FindByTarget(composeMappings, "CustomerName");
    if (nameCm is null)
        OutputHelper.Error("109-runtime-compose-meta: ComposeMappings missing row for TargetPropertyName=\"CustomerName\"");
    else
    {
        if (nameCm.SubSourceTypeRef != typeof(RcCustomerSub))
            OutputHelper.Error($"109-runtime-compose-meta: CustomerName SubSourceTypeRef mismatch (actual: {nameCm.SubSourceTypeRef?.Name ?? "<null>"})");
        if (nameCm.SubSourceTypeName != typeof(RcCustomerSub).FullName)
            OutputHelper.Error($"109-runtime-compose-meta: CustomerName SubSourceTypeName mismatch (actual: \"{nameCm.SubSourceTypeName}\")");
        if (nameCm.SourcePathNames is not { Length: 1 } || nameCm.SourcePathNames[0] != "Name")
            OutputHelper.Error($"109-runtime-compose-meta: CustomerName SourcePathNames should be [\"Name\"] (actual: [{string.Join(",", nameCm.SourcePathNames)}])");
        if (nameCm.HasMask || nameCm.HasConverter || nameCm.IsFromJson || nameCm.HasIndex || nameCm.FormatString != null)
            OutputHelper.Error("109-runtime-compose-meta: CustomerName should carry no transform slot (HasMask/HasConverter/IsFromJson/HasIndex/FormatString all clear)");
    }

    // 4b. In-block From+Mask: the mask carrier lands on the Compose detail
    var phoneCm = FindByTarget(composeMappings, "CustomerPhone");
    if (phoneCm is null)
        OutputHelper.Error("109-runtime-compose-meta: ComposeMappings missing row for TargetPropertyName=\"CustomerPhone\"");
    else
    {
        if (phoneCm.SourcePathNames is not { Length: 1 } || phoneCm.SourcePathNames[0] != "Phone")
            OutputHelper.Error($"109-runtime-compose-meta: CustomerPhone SourcePathNames should be [\"Phone\"] (actual: [{string.Join(",", phoneCm.SourcePathNames)}])");
        if (!phoneCm.HasMask || phoneCm.MaskTypeName != typeof(MaskPhone).FullName)
            OutputHelper.Error($"109-runtime-compose-meta: CustomerPhone HasMask/MaskTypeName mismatch (HasMask={phoneCm.HasMask}, MaskTypeName=\"{phoneCm.MaskTypeName}\")");
    }

    // 4c. In-block From+Format+Mask: FormatString and Mask carried together (FormatThenMask on the Compose side)
    var joinedCm = FindByTarget(composeMappings, "JoinedAt");
    if (joinedCm is null)
        OutputHelper.Error("109-runtime-compose-meta: ComposeMappings missing row for TargetPropertyName=\"JoinedAt\"");
    else
    {
        if (joinedCm.SourcePathNames is not { Length: 1 } || joinedCm.SourcePathNames[0] != "MemberSince")
            OutputHelper.Error($"109-runtime-compose-meta: JoinedAt SourcePathNames should be [\"MemberSince\"] (actual: [{string.Join(",", joinedCm.SourcePathNames)}])");
        if (!joinedCm.HasMask || joinedCm.MaskTypeName != typeof(RcYearMask).FullName)
            OutputHelper.Error($"109-runtime-compose-meta: JoinedAt HasMask/MaskTypeName mismatch (HasMask={joinedCm.HasMask}, MaskTypeName=\"{joinedCm.MaskTypeName}\")");
        if (joinedCm.FormatString != "yyyy-MM-dd")
            OutputHelper.Error($"109-runtime-compose-meta: JoinedAt FormatString should be \"yyyy-MM-dd\" (actual: \"{joinedCm.FormatString}\")");
    }

    // 4d. Negative probe: undeclared target properties are unreachable in the details (guards against tautological asserts of the "index always hits" kind)
    if (FindByTarget(composeMappings, "NoSuchProperty") is not null)
        OutputHelper.Error("109-runtime-compose-meta: FindByTarget should miss for undeclared target property \"NoSuchProperty\"");

    // 5. Read-facade semantics for non-Compose DTOs: unregistered type -- false (conservative degradation path on the consumer side)
    if (RuntimeSnapshotStore.TryGetFluentDetailMeta(typeof(string), out _))
        OutputHelper.Error("109-runtime-compose-meta: TryGetFluentDetailMeta should return false for unregistered type System.String");
}
```
