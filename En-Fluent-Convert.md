# Fluent Convert / ConvertBack: Bidirectional Custom Conversion

> Fluent value-level transformation topic (four conversion forms — forward/reverse custom conversion + FromJson). For foundational chaining concepts, see [basics](En-Fluent-Basics); for engine-level semantics of conversion (conversion chains, “reverse direction does not consume” rule), see the shared semantic layer [direction-semantics](https://github.com/hchxxzx/NCMapper/blob/main/docs/en-US/explanation/semantics/direction-semantics.md).

## Convert: Forward Custom Conversion

`Convert` is a terminal segment in the Member three-part configuration syntax, providing forward custom conversion capability for Fluent pipelines. Its semantics are a **1:1 mirror** of the attribute-based channel `[Convert]` (fully aligned in capabilities). The anchor is the target field declared at the start of the `.Member` segment (on the `TTarget` side; `TProp` disappears from the signature due to anchoring). Source-side resolution order matches the attribute-based channel: **property-by-name → automatic flattening → reverse lookup via `[MapProperty]`**. Explicit source paths declared via preceding `From` segments take precedence (regardless of chain order). `Convert` and `From` (which declares expression-tree-based sources) can **coexist without conflict** at the same anchor point (method-group resolution occurs at compile time vs. expression-tree evaluation at runtime — distinct mechanisms). Transformations apply to explicitly sourced values (supporting combinations like “custom source + conversion”).

**The four overloads correspond directly to the four conversion forms**, matching the `[Convert]` template (where `TProp` = the type of the target field anchored by `.Member`):

| Overload converter form | Conversion form | Typical scenario |
|-------------------------|-----------------|------------------|
| `Convert(Func<TProp>)` (`static TProp M()`) | T0 Constant | Writing a fixed value (source-side property of same name must exist, but its value is not read) |
| `Convert<TSrcProp>(Func<TSrcProp, TProp>)` (`static TProp M(TField)`) | T1 Field value | DateTime → string formatting (most common) |
| `Convert(Func<TSource, TProp>)` (`static TProp M(TSource)`) | T2 Full source | Multi-field composition (reads entire source object; method groups can be used directly — `TSource` is class-level fixed and inferable) |
| `Convert<TSrcProp>(Func<TSource, TSrcProp, TProp>)` (`static TProp M(TSource, TField)`) | T3 Composition | Full source + field value as dual parameters |

> Single-parameter delegates are classified as T2 (full source) if the parameter type matches `TSource`; otherwise, they are classified as T1 (field value) (determined during extraction phase, consistent with Q3 priority ordering in the attribute-based channel). When the source-side property is `Nullable<T>` and the converter parameter is non-nullable, an automatic `HasValue` ternary guard is generated (`null` bypasses invocation; target retains `default`).  

Runnable example (`dotnet run --scenario 102` for live validation):

```csharp
// Pair A1: four Convert forms (T0 constant / T1 field value / T2 whole source / T3 composite) -- forward demo
cfg.For<CvConvEntity, CvConvDto>()
   .Member(d => d.FullSummary).Convert(CvConverters.BuildSummary)                      // T2 whole source (method group used directly)
   .Member(d => d.BatchNo).Convert(CvConverters.BatchNo)                               // T0 constant (method group used directly)
   .Member(d => d.AgeBand).Convert<int>(CvConverters.ToBand)                   // T1 field value (explicit type arg -- inference guidance)
   .Member(d => d.ModifiedText).Convert<DateTime>(CvConverters.FormatModified); // T3 composite (explicit type arg)
```

**Method group inference guidance (important)**: C# type inference **does not infer generic type arguments from method groups for delegate input positions**. For T1 (field value) and T3 (composition) overloads, `TSrcProp` appears in the delegate’s parameter position (no inference site), so direct use of method groups requires explicit generic type arguments: `.Convert<TSrcProp>(M)`. Otherwise, the compiler emits `CS1503`. Three valid approaches:

Three valid usage examples (T1 with explicit type argument shown in the Four-form Convert example; delegate conversion shown in the ConvertBack disambiguation example):

```csharp
// Pair A1: four Convert forms (T0 constant / T1 field value / T2 whole source / T3 composite) -- forward demo
cfg.For<CvConvEntity, CvConvDto>()
   .Member(d => d.FullSummary).Convert(CvConverters.BuildSummary)                      // T2 whole source (method group used directly)
   .Member(d => d.BatchNo).Convert(CvConverters.BatchNo)                               // T0 constant (method group used directly)
   .Member(d => d.AgeBand).Convert<int>(CvConverters.ToBand)                   // T1 field value (explicit type arg -- inference guidance)
   .Member(d => d.ModifiedText).Convert<DateTime>(CvConverters.FormatModified); // T3 composite (explicit type arg)
```

Method groups for T0 (no parameters) and T2 (full source, where `TSource` is class-level fixed) overloads can be used directly. If a method group itself has multiple overloads (e.g., both `M(string)` and `M(Foo)` exist), `CS0121` may occur; disambiguation uses the same techniques (explicit delegate conversion).

**Visibility contract**: Converters must be either **statically resolvable method groups** or **capturing-free inline lambdas** (transcribed into generated code). `private`/`protected` members trigger `NCMAP_F25`; **closures** (capturing outer state), local functions, or instance-bound methods trigger `NCMAP_F26` (a residual restriction from transcription prohibition); signatures mismatching any of the four forms trigger `NCMAP_F27`; anchors that are get-only or lack a public/init setter trigger `NCMAP_F28` (Warning); when no source path is reachable on the source side (by name, flattening, or reverse lookup), `NCMAP_F24` (Error) is reported; declaring both `Ignore` and `Convert` on the same field segment triggers `NCMAP_F23` (Error). Note: `F26` is the existing diagnostic code for `Convert` (narrowed to closures only); `MapWhen` inline transcription prohibitions use `F41`/`F42` (a separate family) — do not mix them.

## ConvertBack: Reverse Custom Conversion

`ConvertBack` is a terminal segment in the Member three-part configuration syntax, providing reverse custom conversion capability for Fluent pipelines. Its semantics are a **1:1 mirror** of the attribute-based channel `[ConvertBack]` (fully aligned in capabilities). The anchor is the target field declared at the start of the `.Member` segment (on the DTO side, oriented consistently with other terminal methods in the chain; `TProp` disappears from the signature due to anchoring, while the entity-side write-back point is resolved by name). Entity-side write-back points are resolved by **property-by-name**; this declaration is **not consumed during forward mapping** (forward mapping follows standard type-conversion paths); it pairs independently and optionally with forward conversion declarations on the same field.

**The four overloads correspond directly to the four conversion forms**, selected automatically by delegate arity, matching the `[ConvertBack]` template (where `TProp` = the type of the DTO-side field anchored by `.Member`):

| Overload converter form | Conversion form | Typical scenario |
|-------------------------|-----------------|------------------|
| `ConvertBack<TEntityProp>(Func<TEntityProp>)` (`static TEntityProp M()`) | T0 Constant | Writing a fixed value in reverse direction |
| `ConvertBack<TEntityProp>(Func<TProp, TEntityProp>)` (`static TEntityProp M(TField)`) | T1 Single value | string → DateTime parsing (most common) |
| `ConvertBack<TEntityProp>(Func<TTarget, TEntityProp>)` (`static TEntityProp M(TDto)`) | T2 Full source | Multi-field composition (reads entire DTO) |
| `ConvertBack<TEntityProp>(Func<TTarget, TProp, TEntityProp>)` (`static TEntityProp M(TDto, TField)`) | T3 Composition | Full DTO + field value as dual parameters |

Runnable example (`dotnet run --scenario 102` for live validation; includes all four forms plus pairing on the same anchor within one chain):

```csharp
// Pair A2: four ConvertBack forms + same-anchor pairing (reverse demo; write-back point resolves by the entity-side same name)
cfg.For<CvPairEntity, CvPairDto>()
   .Member(d => d.AuditTag).ConvertBack<string>(CvConverters.AuditTagConst)                    // CB T0 constant
   .Member(d => d.CreatedText).ConvertBack((Func<string, DateTime>)CvConverters.ParseCreated)          // CB T1 single value (no inference at input position -- explicit delegate)
   .Member(d => d.ChangeNote).ConvertBack(CvConverters.BuildChangeNote)                // CB T2 whole DTO (TTarget fixed at class level -- used directly)
   .Member(d => d.CompositeKey).ConvertBack((Func<CvPairDto, string, string>)CvConverters.BuildCompositeKey) // CB T3 composite (explicit delegate)
   .Member(d => d.CreatedText).Convert<DateTime>(CvConverters.FormatCreated);  // paired forward direction (coexists with CB T1 on the same anchor)
```

**Visibility contract**: Converters must be either **statically resolvable method groups** or **capturing-free inline lambdas** (transcribed into generated code, sharing the transcription engine with `MapWhen` inline forms); `private`/`protected` members trigger `NCMAP_F19`; **closures** (capturing outer state), local functions, or instance-bound methods trigger `NCMAP_F20` (a residual restriction from transcription prohibition); signatures mismatching any of the four forms trigger `NCMAP_F21`; anchors that are get-only or lack a public/init setter trigger `NCMAP_F22` (Warning — the declaration will be ignored during materialization; prefer public/init setters or the entity-side `[ConvertBack]` attribute); declaring both `Ignore` and `ConvertBack` on the same field segment triggers `NCMAP_F17` (Error). Note: `F20` is the existing diagnostic code for `ConvertBack` (narrowed to closures only); `MapWhen` inline transcription prohibitions use `F41`/`F42` (a separate family) — do not mix them.

**Overload disambiguation**: When `TProp == TTarget` (self-referential DTO) or the converter method group itself has multiple overloads (e.g., a utility class contains both `M(string)` and `M(OrderDto)`), the compiler may emit `CS0121`. **Explicit generic type arguments cannot resolve this ambiguity**. Disambiguation requires explicit delegate conversion on the converter argument:

Disambiguation example (explicit delegate conversion for T1/T3 input positions; runnable via `dotnet run --scenario 102`):

```csharp
// Pair A2: four ConvertBack forms + same-anchor pairing (reverse demo; write-back point resolves by the entity-side same name)
cfg.For<CvPairEntity, CvPairDto>()
   .Member(d => d.AuditTag).ConvertBack<string>(CvConverters.AuditTagConst)                    // CB T0 constant
   .Member(d => d.CreatedText).ConvertBack((Func<string, DateTime>)CvConverters.ParseCreated)          // CB T1 single value (no inference at input position -- explicit delegate)
   .Member(d => d.ChangeNote).ConvertBack(CvConverters.BuildChangeNote)                // CB T2 whole DTO (TTarget fixed at class level -- used directly)
   .Member(d => d.CompositeKey).ConvertBack((Func<CvPairDto, string, string>)CvConverters.BuildCompositeKey) // CB T3 composite (explicit delegate)
   .Member(d => d.CreatedText).Convert<DateTime>(CvConverters.FormatCreated);  // paired forward direction (coexists with CB T1 on the same anchor)
```

**Nullable semantics**: When the anchored property is `Nullable<T>`, the converter parameter should also be `Nullable<T>` to receive `null` directly (handling `null` is left to the converter). Guard variants using non-nullable `T` (e.g., `HasValue` ternary short-circuit) are structurally unreachable via method-group APIs (delegates lack value-type contravariance); Fluent pipelines recommend that converters accept `Nullable<T>` directly and handle nullability explicitly.

**ReverseOnly scenario guidance**: For T1/T3 forms where no source entry exists (e.g., top-level `NoAutoMatch` allowlist or auto-matching failure), the field argument is passed as the `default` literal (matching the attribute-based channel’s no-source-entry behavior). When field-value arguments are required, prefer T0/T2 forms, or pair the anchored field with a forward declaration (`From` / name-matched auto-match).

## FromJson: JSON String Expansion

The configuration-terminal `FromJson()` (attached to a Member field segment) is semantically equivalent to `[MapProperty(IsFromJson = true)]`: a source-side **string** property is deserialized via `JsonConverter` into a target **complex-type** property (forward: string → object; reverse: serialization back to string). Both source and target must be `string` or reference types (value types cause the declaration to be silently discarded, consistent with the attribute-based channel). When `From` is omitted, the source property is automatically matched by name to the target field.

Runnable example (`dotnet run --scenario 102` for live validation):

```csharp
// Pair C: directional ignore (T-side anchor) + FromJson + ConvertBack reverse
cfg.For<CvSideEntity, CvSideDto>()
   .Member(d => d.SecretCode).Ignore()                                 // both directions: no forward mapping, reverse write-back skipped (matching pair: T-side equivalent)
   .Member(d => d.LegacyNote).Ignore(Direction.ToDto)                // ignore forward direction only
   .Member(d => d.Payload).FromJson()                                  // source-side same-name string -> complex type
   .Member(d => d.CreatedAt).ConvertBack((Func<string, DateTime>)CvConverters.ParseCreatedAt); // reverse parsing (T-side anchor -- string -> DateTime)
// SyncStamp reverse write-back migrated to the action overload (call-site level explicit -- see FluentConvertScenarios.ConvertBackProbe).
```

**Enum target fields**: the default `System.Text.Json` configuration only supports **numeric** enum deserialization—`"[1,2]"` works out of the box, while `'["Active","Inactive"]'` (member-name strings) fails. Supporting enum member names requires replacing `JsonSerializerBase.Current` with a serializer that registers `JsonStringEnumConverter` (full example: [declarative basics §2.3 "Enums and JSON Strings"](En-Declarative-Basics)). When deserialization fails, the error message carries the underlying cause inline; if the target type contains an enum, it also includes a hint about this configuration.

## Property-level [Convert] semantics (属性级 [Convert] 语义)

Property-level `[Convert]` on auto-matched targets takes effect as of `REQ-20261207-10` (behavior change; see CHANGELOG.md in the repository root):

- **Old behavior (before the change) = silently ineffective**: `[Convert]` annotated on target properties hit by Fluent same-name auto-matching or automatic flattening was not collected; the conversion declaration was silently ignored and mapping followed the default type-conversion path.
- **New behavior = effective**: auto-match construction collects property-level `[Convert]` on both the direct-match and flattening product paths, with the same semantics as the attribute-based channel (diagnostics `NCMAP035/036/037` consistent).
- **Precedence**: chained `.Convert` explicit declarations take precedence over property-level `[Convert]` — explicitly declared properties do not go through auto-matching, so the two never overlap.
- **`[ConvertBack]`**: no new collection added; the existing effective paths are unchanged (attribute-channel entity-side `[ConvertBack]` and Fluent `ConvertBack` declarations).
- **Other property-level attributes** (`[Mask]`, `[MapProperty]`, etc.) remain ineffective (except `[MapIgnore]`, which is already effective).

## Related pages

- Full diagnostic index: [basics diagnostics table](En-Fluent-Basics)  
- Equivalent attribute-based forms: [api-comparison](https://github.com/hchxxzx/NCMapper/blob/main/docs/en-US/reference/api-comparison.md)
