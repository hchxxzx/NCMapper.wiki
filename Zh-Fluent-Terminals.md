# Fluent 四终端：MapWhen / MapCtorParam / MapSubclass

> Fluent 线高级终端专题（条件守卫、构造器形参绑定、多态子类型分派）。四终端的通道不对称权威口径与特性侧等价形态见 [api-comparison](https://github.com/hchxxzx/NCMapper/blob/main/docs/zh-CN/reference/api-comparison.md)；`MapCtorParam` 为 Fluent 独有（无特性侧形态）。

## MapWhen：条件守卫

`MapWhen` 是 Member 三段式配置段终端：为 `.Member` 锚定的目标字段声明**条件守卫**——仅当谓词求值返回 `true` 时执行该字段的映射赋值（真才映射，极性入名）。守卫可锚定两类映射载体：自动匹配的同名源属性与显式 `From` 声明；同字段段的 `Convert`/`Mask` 伴随终端同构（组合合法）。

**两个重载即两种谓词入参形态**（挂在 `MemberHead`/`MemberConfig` 字段段上）：

| 重载 | 谓词入参 | 形态 |
| --- | --- | --- |
| `MapWhen(Func<TProp, bool>)` | 源字段值（锚点字段映射的源值；TProp 已由 Member 锚定） | T1 字段值（最常见；**非泛型**——内联 lambda 直接可用） |
| `MapWhen<TInput>(Func<TInput, bool>)` | 整个源对象（`TInput` = TSource） | T2 整源（多字段判定；**须显式类型参**——内联 lambda 无推断位，写 `.MapWhen<源类型>(...)`；类型参既非 TProp 也非 TSource 报 `NCMAP_F71`） |

- **形态 A（命名静态方法组）**：`public/internal static bool M(T)`（与生成代码同程序集可见）——T1 位直给 `MapWhen(M)`（入参 == 源字段类型），T2 位 `MapWhen<TSource>(M)`（入参 == 源实体类型）；
- **形态 B（无捕获内联 lambda）**：表达式体 lambda，转录引擎按符号级限定名重写后转录进生成代码（无运行时委托，AOT 友好；T1 位可直写，T2 位须显式类型参）；
- **特性侧** `[MapWhen(nameof(HasContent))]`（属性级，`Inherited = true`，单实例）：谓词方法在**被标注属性的声明类型**上按名解析（单类型自足，与 `[Convert(string)]` 单参形态同规则）；表达力不对称：特性实参是编译期常量，仅命中形态 A，内联转录（形态 B）为 Fluent 独有。

**要点**：

- **链路次序 = 条件 → 转换 → 赋值**：条件看到转换前的源字段值；同字段段 `From` + `MapWhen` 组合合法，谓词读的是源字段值而非转换结果；
- **条件假跳过赋值**：新建路径保持初始化器值（无初始化器则 default）；`_Update` 路径保留 dst 既有值；构造器映射目标显式落 `default`；
- **单条件**：同一属性不得声明两次 MapWhen（F44）；负向过滤用谓词取反表达，多判据在单一谓词内组合。**IgnoreWhen 类负向入口永不立项**：取反谓词语义等价，API 不提供第二个入口，请在谓词内写取反；
- **反向映射不消费本声明**：守卫仅作用于正向（Entity→DTO）；
- **PATCH 惯用法**：`.Member(d => d.Name).MapWhen(DtoRules.NotNull)` 表达 null = 未提供 → 跳过赋值（守卫仅跳过映射，不区分"未提供"与"显式清空"，精确语义需调用方自行前置判断）；
- **FromSource 块**：块内 Member 链的 MapWhen 有真实发射落点（块内子映射真实赋值）；主链锚定"仅由跨源覆盖"的属性报 `NCMAP_F45`。

**诊断**（触发条件与处置）：

| 码 | 触发条件 | 处置 |
| --- | --- | --- |
| `NCMAP_F40` | 形态 A 方法组契约失败（不可解析/非静态/可见性不足/签名不符/缺隐式转换） | 谓词收敛为 `public/internal static bool M(T)`，T 为源字段类型或源实体类型 |
| `NCMAP_F41` | 形态 B 内联 lambda 捕获变量或访问私有成员（转录禁令） | 提取为命名静态方法，改形态 A |
| `NCMAP_F42` | 形态 B 内联 lambda 含语句体或白名单外节点（dynamic/unsafe/await/查询语法等；白名单含成员链/算术比较/条件访问/静态与实例调用/nameliteral） | 同上 |
| `NCMAP_F43` | 锚点字段无可守卫的映射（无自动匹配源且无显式 `From`，或被 `Ignore` 排除；守卫永不生效） | 修正锚点字段（多为拼写错误）或先声明映射再挂守卫 |
| `NCMAP_F44` | 同一属性重复声明 MapWhen（单条件） | 判据合并进单一谓词 |
| `NCMAP_F45` | 主链 MapWhen 锚点属性仅由 FromSource 跨源覆盖（主链 Compose 不展开逐属性赋值链，守卫无发射落点） | 将守卫声明在 FromSource 块内 |
| `NCMAP041` | 特性侧 `[MapWhen]` 谓词解析失败（方法不存在/多重载歧义/非静态/可见性不足/签名不符/入参类型既不等于源字段类型也不等于源实体类型） | 谓词声明于被标注属性所在类型，签名收敛到 T1/T2 二选一 |

**投影行为**：投影路径恒降级（守卫谓词为 CLR 委托路径，SQL 不可翻译；分类 `MapWhen`，与 `[Mask]`/`[Convert]` 同口径）。详见 [ORM 降级机制 §2.3](Zh-Explanation-OrmDegradation)。

**可运行示例**（`dotnet run --scenario 105` 实跑验证；命名方法组 / 内联转录 / 整源 / 同锚点组合四形态同链）：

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

特性侧属性级守卫（谓词方法声明于 DTO 自身，单类型自足）：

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

场景输出校验跳过值语义：全真全映射、新建条件假保持默认、`_Update` 条件假保留既有值而条件真照常更新、特性侧同构：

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

MapWhen 内联 lambda 转录的可运行演示（场景 108）：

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

## MapCtorParam：显式构造器形参绑定

`.MapCtorParam` 把源属性值显式绑定到目标类型公共构造器的指定**形参**。触发场景为**无公共无参构造器**的目标类型：纯构造器形参不对应任何目标属性（不可变带参构造类：无目标属性可锚定、`Member` 没有可写的 dest，自动同名也绑不上），绑定缺口经两点注入承接。

**两个形态**：

| 形态 | 签名 | 源锚定 |
| --- | --- | --- |
| 形态 1（主，推荐） | `MapCtorParam<TSrcProp>(string paramName, Expression<Func<TSource, TSrcProp>> sourceProp)` | 单段纯属性路径 lambda；`TSrcProp` 类型参数由 lambda 返回类型推断；多段链/方法调用等非纯路径沿用既有 lambda 诊断机制拒绝 |
| 形态 2（辅） | `MapCtorParam(string paramName, string sourcePropertyName)` | 源属性名字符串（适用于无类型上下文/动态场景）；名字拼错或无公共 getter 时生成期报 `NCMAP_F51`（fail-fast，不静默绑空） |

**要点（两点注入）**：

- **选器加权**：绑定形参名命中的候选公共构造器升权优先；多命中时维持"参数最多优先"的机械裁决；
- **参数匹配优先**：构造目标时，构造器实参先查显式绑定表，再走同名匹配；
- 形参名与目标参数集**忽略大小写**匹配；ByRef/指针形参不可绑定；
- **record 场景边界**：record 位置参数即同名 init 属性，既有 `.Member(d => d.X).From(...)` 声明即可喂构造器（匹配键 = 目标属性名）；MapCtorParam 是"免目标属性锚定"的便利性补充，不是 record 的必需项；
- **通道不对称（Fluent 独有）**：本终端无特性侧形态（声明式特性无法表达构造器形参的两点注入，PublicApi 无 `MapCtorParamAttribute`）。`[MapFrom]` 通道声明的 DTO 不能声明本终端；确需绑定时，将该对改在 Fluent 通道声明（同对双通道声明互斥，`NCMAP_F11`），或为目标设计同名属性走自动匹配。

**诊断**（触发条件与处置）：

| 码 | 触发条件 | 处置 |
| --- | --- | --- |
| `NCMAP_F51` | 绑定源属性不存在或无公共可读 getter（形态 2 字符串解析失败；形态 1 非纯路径同口径） | 传入单段 lambda（形态 1）或有效的公共属性名（形态 2） |
| `NCMAP_F52` | 目标类型没有任何公共构造器声明该名的可绑定形参（消息列出可用参数名） | 修正形参名（忽略大小写）；ByRef/指针形参不可绑定 |
| `NCMAP_F53` | 同一构造器形参重复绑定，或绑定与显式 `From` 条目指向同一形参（矛盾声明，fail-fast 不静默覆盖） | 移除其一；record 名不一致对的绑定用既有 `.Member(...).From(...)` 即可解决 |
| `NCMAP_F54` | 多个公共构造器参数数量并列第一（Info 提示：生成选器静默按参数数量裁决） | 声明 `.MapCtorParam` 绑定显式消解构造器选择 |

**投影行为**：本终端声明不进入不可翻译分类集（`ClassifyUntranslatableDeclaration` 无 MapCtorParam 类别），不触发投影降级：仅含纯绑定声明（其余为纯 `From` 来源声明 / `Ignore`）的对仍走 SQL 侧投影；同对含 `Mask`/`Convert`/`FromJson`/钩子/`MapWhen`/`FromSource` 声明时，由它们决定降级。

**可运行示例**（`dotnet run --scenario 106` 实跑验证；两形态 + record 经既有 `.Map` + `MapList` 元素级）：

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

## MapSubclass：多态子类型映射

`.MapSubclass<TSrcDerived, TTargetDerived>()` 为当前 (TSource, TTarget) **基类映射对**登记一对子类型映射：基类映射运行时按源实例的**实际类型**路由到子类专属映射体（isinst 分派链）。适用于"基类实体到基类 DTO、派生实体到派生 DTO（含派生专有字段）"的多态列表与多态字段场景。

**语法**（对级终端，作用于整对而非属性）：

| 声明侧 | 形态 | 锚定要求 |
| --- | --- | --- |
| Fluent | `cfg.For<TEntity, TBaseDto>().MapSubclass<TDerived, TDerivedDto>()`（可链式登记多对） | `cfg.For` 即锚定基类对；DTO 侧不得再标 `[MapFrom]`（同对双通道声明互斥 `NCMAP_F11`） |
| 特性 | `[MapFrom(typeof(TEntity))]` + `[MapSubclass(typeof(TDerived), typeof(TDerivedDto))]` 标注于基类 DTO（type-level 多实例，每实例登记一对） | 标注类须同时标注 `[MapFrom(typeof(基类源))]`，缺锚定报 `NCMAP_F49` |

**分派语义**（Map/_Update/MapList/MapListInto 四族一致）：

- **可赋值匹配**：`src is TSrcDerived` 命中即路由子类体；未登记的更深派生类型命中**最近登记祖先层**；
- **最派生优先**：多对登记同时命中时按（源侧继承距离，目标侧继承距离）字典序仲裁；部分重叠登记（同源异层/同源异目标）合法不报；
- **基类兜底**：未命中任何登记子类（含未登记的第三方派生）走基类体，子类专有字段保持默认；
- **双实例匹配**（`_Update`/`MapListInto`）：src 与 dst 同时 isinst 命中才路由子类体；dst 运行时类型非登记子类目标时回落基类体（子类专有字段不写入）；
- **反向映射**：子类对经反向注册臂自动产出反向映射与反向直调重载（登记非单向）；反向基类对不消费分派（反向目标是调用方已存在的实体实例），不对称由 `NCMAP_F50`（Info）提供可见性。

**继承约束与边界**：

- **两通道约束口径**：Fluent 侧泛型约束（`where TSrcDerived : TSource`）在调用点被编译器拦截（CS0311/CS0314）；特性侧 typeof 实参无编译期约束，继承关系不满足在提取期报 `NCMAP_F46`；
- `TTargetDerived == TTarget`（源侧多态、目标收敛）为合法用例；`TSrcDerived == TSource`（登记基类自身，分派自引用死循环）与完全同对重复登记报 `NCMAP_F47`；
- 子类目标无公共可映射面或不满足构造约束报 `NCMAP_F48`；
- `[MapSubclass]` 为 `Inherited = false`（派生 DTO 不继承父类的子类登记）、`AllowMultiple = true`（多实例多对登记）。

**诊断**（触发条件与处置）：

| 码 | 通道 | 触发条件 | 处置 |
| --- | --- | --- | --- |
| `NCMAP_F46` | 特性侧专码 | `[MapSubclass(typeof(S), typeof(T))]` 实参继承关系不满足（S 须派生自基类对源、T 须派生自基类对目标；特性形态无泛型约束，本校验在提取期执行） | 修正 typeof 实参；Fluent 侧同类错误由 CS0311/CS0314 在调用点拦截，不产生本码 |
| `NCMAP_F47` | 通用 | 完全相同 (TSrcDerived, TTargetDerived) 对重复登记（首条保留），或 `TSrcDerived == TSource` 登记基类自身（基类对分派到自身产生无限循环，已拒绝）；部分重叠登记合法，按最派生优先仲裁不报 | 移除重复登记或基类自身登记 |
| `NCMAP_F48` | 通用 | 登记的子类对无可映射产物：子类目标类型无公共可映射面或不满足构造约束（合成快照被跳过或零属性映射） | 为子类目标提供公共可映射属性与可构造形态 |
| `NCMAP_F49` | 特性侧专码 | `[MapSubclass]` 标注类无 `[MapFrom]` 锚定，基类映射对不存在，该登记未被任何分派面引用（孤儿登记） | 补 `[MapFrom(typeof(基类源))]`，或改用 Fluent 通道（`cfg.For` 即锚定） |
| `NCMAP_F50` | 通用（Info） | 登记 MapSubclass 的对存在静默面："reverse-asymmetry"（反向基类对已生成但永不分派，子类专有字段不填充）/"dual-instance-fallback"（双实例匹配回落基类体） | 既定语义提示，无需处置；需子类字段写入时检查 dst 运行时类型 |

**投影行为**：登记 MapSubclass 的基类映射对在 ORM 投影下**恒降级**（isinst 分派链 SQL 不可翻译，分类 SubclassDispatch；`[MapSubclass]` 实现 `IProjectionPolicy`，与 `[Mask]`/`[Convert]`/`[MapWhen]` 同口径）。

**双侧性口径**（两口径分别表述，勿混）：**功能双侧对称**，Fluent `.MapSubclass` 与特性 `[MapSubclass]` 为等价对，分派语义同源；**诊断码通道不对称**，`F46`/`F49` 为特性侧专码，Fluent 侧同类错误由泛型约束 CS0311/CS0314 在调用点被编译器拦截（生成器不可达），用户不应在 Fluent 侧寻找这两码。

**可运行示例**（`dotnet run --scenario 107` 实跑验证；四族分派 + 兜底 + 反向 + 特性侧）：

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

## From 终端族叠加与运行时元数据

`.Member(dest).From(...)` 终端族支持多段叠加与跨型绑定（跨型形态由生成代码内建转换承接）；Compose 跨源声明（速记 + 分组块）的明细在运行时可经 `RuntimeSnapshotStore.TryGetFluentDetailMeta` 读取（对应 `reference/architecture-map.md` §6 `RuntimeComposeMapping` 行）。三类叠加形态同链演示与 Compose 明细逐项断言见场景 109（`dotnet run --scenario 109`）：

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
