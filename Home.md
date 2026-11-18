# NCMapper Wiki

> Object mapping for .NET with a **dual engine** (compile-time source generator + runtime expression trees)
> and **dual authoring channels** (fluent chains + attributes).
> Declare once — the same rules drive in-memory mapping, ORM projection, deep copy and multi-source composition.
> Apache-2.0, free forever. Native AOT friendly.

**Repo**: [github.com/hchxxzx/NCMapper](https://github.com/hchxxzx/NCMapper) · **NuGet**: [NCMapper](https://www.nuget.org/packages/NCMapper) · **Docs**: [English](https://github.com/hchxxzx/NCMapper/tree/main/docs/en-US) / [中文](https://github.com/hchxxzx/NCMapper/tree/main/docs/zh-CN)

```bash
dotnet add package NCMapper --prerelease
```

> 📖 中文文档见 [docs/zh-CN](https://github.com/hchxxzx/NCMapper/tree/main/docs/zh-CN)。
> 本 Wiki 以英文为主；中文 Wiki 页待多语言机制落地后提供。

## Three lines to get going

```csharp
[MapperConfig]
public class UserMapperConfig
{
    public static void Configure(FluentMappingConfig cfg)
        => cfg.For<UserEntity, UserDto>();   // same-name auto-matching — that's the whole declaration
}

var dto = Mapper.Map<UserEntity, UserDto>(user);   // code generated at compile time, zero runtime setup
```

## Start here

| Goal | Entry point |
| --- | --- |
| Get it running | [Quickstart](GettingStarted/quickstart) · [Installation](GettingStarted/installation) · [15-minute tutorial](GettingStarted/tutorial-15min) |
| Understand the design | [Overview](GettingStarted/overview) |
| Migrating from AutoMapper | [Migration guide](GettingStarted/migrating-from-other-mappers) |
| Hands-on scenarios | "How-to Guides" in the sidebar: fluent declarations / ORM projection / deep copy / masking / AOT / DI |
| Follow a tutorial | [Mapping](Tutorials/mapping-tutorial) · [Fluent modeling](Tutorials/fluent-modeling-tutorial) · [ORM projection](Tutorials/orm-projection-tutorial) · [Web integration](Tutorials/web-integration-tutorial) |
| Understand the mechanics | [Dual engine](Explanation/dual-engine) · [Dual channel](Explanation/dual-channel) · [Adaptive routing](Explanation/adaptive-routing) · [Projection degradation](Explanation/orm-degradation) |
| Troubleshooting | [FAQ](faq) · [Pitfalls](pitfalls) · [Known limitations](Explanation/limitations) |

## What it gives you

- **Compile-time first** — declared type pairs are turned into mapping code by a source generator; anything undeclared falls back to runtime expression trees, with identical semantics on both paths.
- **Projection for three ORMs** — dedicated packages for EF Core, FreeSql and Dapper. A single `AsDto()` terminal drives a straight SQL-to-DTO query, with automatic two-step fallback when a rule can't be translated.
- **Deep copy** — three strategies; the source-generated path runs at roughly 179 ns.
- **Data masking** — nine built-in rules plus custom `IMask` implementations.
- **Multi-source composition** — `Compose()` assembles an aggregate DTO from several sources.
- **Compile-time diagnostics** — 68 `NCMAP0xx` / `NCMAP_Fxx` rules across Error / Warn / Info levels.

## Target frameworks

net8.0 / net9.0 / net10.0

---

## How-to Guides

<!-- wiki-sync:generated -->
<!-- 由 docs/en-US/how-to 域结构自动同步；请勿直接编辑本页 -->

The full page index is in the sidebar. Those pages are synced automatically from
`docs/en-US` in the repository — **please don't edit them directly in the Wiki**;
send a PR to the [docs directory](https://github.com/hchxxzx/NCMapper/tree/main/docs/en-US) instead.

| Domain | What's in it |
| --- | --- |
| Aot | Trimming and Native AOT deployment |
| Fluent | Chain declarations: basics / conversion / formatting / read-from-source / hooks / terminals |
| Declarative | Attribute-based mapping: basics / advanced / map formats |
| Orm | EF Core / FreeSql / Dapper projection and paging |
| DeepCopy | Deep-copy strategies |
| Compose | Multi-source composition |
| Infrastructure | DI / global config / masking / performance / pipeline / validation |
| Mapping | Dot paths and mapping lists into a parent object |
| Other | FAQ, pitfalls and other standalone how-to pages |
