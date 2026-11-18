# NCMapper Wiki

> .NET 对象映射库：**双引擎**（编译期源生成器 + 运行时表达式树）、**双通道**（Fluent 链式 + 特性标注）。
> 一次声明，规则在内存映射、ORM 投影、深拷贝、多源合成之间复用。
> Apache-2.0 永久免费，NativeAOT 友好。

**仓库**：[github.com/hchxxzx/NCMapper](https://github.com/hchxxzx/NCMapper) · **NuGet**：[NCMapper](https://www.nuget.org/packages/NCMapper) · **文档站**：[中文](https://github.com/hchxxzx/NCMapper/tree/main/docs/zh-CN) / [English](https://github.com/hchxxzx/NCMapper/tree/main/docs/en-US)

```bash
dotnet add package NCMapper --prerelease
```

## 三行上手

```csharp
[MapperConfig]
public class UserMapperConfig
{
    public static void Configure(FluentMappingConfig cfg)
        => cfg.For<UserEntity, UserDto>();   // 同名自动匹配，全部声明就这一行
}

var dto = Mapper.Map<UserEntity, UserDto>(user);   // 编译期生成代码，运行时零配置
```

## 从这里开始

| 目标 | 入口 |
| --- | --- |
| 先跑起来 | [快速开始](GettingStarted/quickstart) · [安装](GettingStarted/installation) · [15 分钟教程](GettingStarted/tutorial-15min) |
| 了解整体设计 | [总览](GettingStarted/overview) |
| 从 AutoMapper 迁移 | [迁移指南](GettingStarted/migrating-from-other-mappers) |
| 动手场景 | 左侧「操作指南」：Fluent 声明 / ORM 投影 / 深拷贝 / 脱敏 / AOT / DI |
| 跟着教程做 | [映射](Tutorials/mapping-tutorial) · [Fluent 建模](Tutorials/fluent-modeling-tutorial) · [ORM 投影](Tutorials/orm-projection-tutorial) · [Web 集成](Tutorials/web-integration-tutorial) |
| 理解原理 | [双引擎](Explanation/dual-engine) · [双通道](Explanation/dual-channel) · [自适应选路](Explanation/adaptive-routing) · [投影降级](Explanation/orm-degradation) |
| 排错 | [FAQ](faq) · [常见陷阱](pitfalls) · [已知限制](Explanation/limitations) |

## 核心能力

- **编译期优先** —— 声明过的类型对由源生成器直接产出映射代码，未声明的运行时表达式树兜底，两条路径语义一致
- **三 ORM 投影** —— EF Core / FreeSql / Dapper 各有独立包，`AsDto()` 一条 SQL 直出 DTO；无法翻译时自动降级为两步映射
- **深拷贝** —— 三级策略，源生成器路径约 179 ns
- **数据脱敏** —— 9 种内置规则 + 自定义 `IMask`
- **多源合成** —— `Compose()` 从多个源装配聚合 DTO
- **编译期诊断** —— `NCMAP0xx` / `NCMAP_Fxx` 共 68 条规则，Error / Warn / Info 三级

## 目标框架

net8.0 / net9.0 / net10.0

---

## 操作指南（自动生成）

<!-- wiki-sync 自动生成：docs/zh-CN/how-to 域结构 → wiki 扁平页（<Domain>-<Page>） -->

完整目录见左侧侧边栏。以下页面由仓库 `docs/zh-CN` 自动同步，**请勿直接在 Wiki 编辑**；
修改请提 PR 到 [仓库文档目录](https://github.com/hchxxzx/NCMapper/tree/main/docs/zh-CN)。

| 域 | 内容 |
| --- | --- |
| Aot | 裁剪与 NativeAOT 部署 |
| Fluent | 链式声明：基础 / 类型转换 / 格式化 / 从源读值 / 钩子 / 终结算子 |
| Declarative | 特性标注：基础 / 进阶 / 映射形态 |
| Orm | EF Core / FreeSql / Dapper 投影与分页 |
| DeepCopy | 深拷贝策略 |
| Compose | 多源合成 |
| Infrastructure | DI / 全局配置 / 脱敏 / 性能 / 管道 / 校验 |
| Mapping | 点号路径 / 列表映射到父对象 |
