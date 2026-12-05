---
layout: new-layouts/post
published: true
date: 2023-04-26 10:30:00
title: "Foundation 包预览版现已推出"
author: [parkera]
category: "Developer Tools"
---

我很高兴地宣布，[Foundation 的未来](/blog/future-of-foundation/)的预览版现已在 [GitHub](https://github.com/swiftlang/swift-foundation) 上推出！

这个预览版提供了一个用 Swift 编写的统一 Foundation 实现，它更快、更安全，对新贡献者也更加友好。

一个新的 Foundation 工作组将负责审查所提议的 Foundation API，并协调 Swift 社区与 Apple 工程团队之间的需求。

虽然新包尚未完成，但它提供了我们统一的 Swift 实现的第一批基础组件，我迫切希望把它提供给 Swift 社区进行早期测试和贡献。

## 当前状态 {#current-state}

预览包中提供了以下类型，后续还会有更多类型加入。其中许多类型，包括 `JSONEncoder`、`Calendar`、`TimeZone` 和 `Locale`，都是全新的 Swift 实现。`FormatStyle` 和 `ParseStyle` 也首次以开源形式提供。

* **FoundationEssentials**
    * `AttributedString`
    * `Data`
    * `Date`
    * `DateInterval`
    * `JSONEncoder`
    * `JSONDecoder`
    * `Predicate`
    * `String` 扩展
    * `UUID`
* **国际化**
    * `Calendar`
    * `TimeZone`
    * `Locale`
    * `DateComponents`
    * `FormatStyle`
    * `ParseStrategy`

为了在非 Darwin 平台上支持国际化，我们创建了一个名为 *[FoundationICU](https://github.com/swiftlang/swift-foundation-icu)* 的独立包。这个仓库包含了来自上游 [Apple OSS Distribution ICU](https://github.com/apple-oss-distributions/ICU) 的必要 ICU 实现和数据。使用统一版本的 ICU，将使日期、时间和数字的格式化结果更加可靠和一致。

> 注意：Foundation 预览包依赖于正在开发中的 [Swift 5.9 工具链](/download)。

## 性能 {#performance}

由于使用 Swift 编写，这个新实现相比之前的 C 和 Objective-C 版本带来了一些重大优势。

`Locale`、`TimeZone` 和 `Calendar` 不再需要从 Objective-C 桥接。对于 Swift 客户端来说，获取固定 `Locale` 等常见任务的速度提升了一个数量级。`Calendar` 计算重要日期的功能可以更好地利用 Swift 的值语义来避免中间分配，在某些基准测试中带来了超过 20% 的提升。使用 `FormatStyle` 进行日期格式化也有一些重大的性能提升，在使用标准日期和时间模板进行格式化的基准测试中，性能提升高达 150%。

更令人兴奋的是新包对 JSON 解码的改进。Foundation 为 `JSONDecoder` 和 `JSONEncoder` 提供了全新的 Swift 实现，消除了与 Objective-C 集合类型之间来回转换的高昂开销。在 Swift 中解析 JSON 并初始化 `Codable` 类型的紧密集成也提升了性能。在解析[测试数据](https://www.boost.org/doc/libs/master/libs/json/doc/html/json/benchmarks.html)的基准测试中，解码时间的提升幅度从 200% 到近 500% 不等。

## 治理 {#governance}

Swift 语言的成功是一个很好的例子，展示了当一个社区因共同的兴趣而凝聚在一起时能够取得怎样的成就。

对于 Foundation，我们的目标是打造最好的基础数据类型和国际化功能，并让各地的 Swift 开发者都能使用它们。它将在语言新特性加入时及时加以利用，并让库和应用的作者能够放心地构建更高层次的 API。

推动 Foundation 走向这样的未来，不仅需要改进实现，还需要改进在 Apple 平台之外使用它的流程。因此，Foundation 现在为社区提供了一条添加新 API 的途径，从而惠及每个平台上的 Swift 开发者。

Foundation 包是一个处于早期孵化阶段的独立项目。受 Swift 项目中各工作组的启发，它将设立一个工作组，负责（a）监督[社区 API 提案](https://github.com/swiftlang/swift-foundation/blob/main/Evolution.md)，以及（b）与 Swift 项目和 Apple 平台上的开发工作密切协调。未来，我们将探讨如何逐步淘汰现有的 [swift-corelibs-foundation](https://github.com/swiftlang/swift-corelibs-foundation)，并迁移到使用本项目创建的新版 Foundation。

工作组将定期开会，审查提案，关注 Swift 生态系统中的新兴趋势，并讨论这个库如何演进才能最好地实现我们的共同目标。工作组的首批成员将在未来几周内公布。

## 下一步 {#next-steps}

质量和性能是这个项目最重要的两个目标。因此，2023 年上半年的计划是继续完善核心 API，扩充我们的单元测试和性能测试套件，并在可能的情况下利用 [swift-corelibs-foundation](https://github.com/swiftlang/swift-corelibs-foundation) 中最相关的代码，扩展到其他平台。

作为次要目标，项目征集社区提案，以添加范围明确的新 API，来完善 Foundation 中现有的 API 功能。这将为随着项目推进探索如何添加重要的新 API 铺平道路。在 2023 年，我们的目标是接受少量附带相应 Swift 实现的提案。审查和接受这些新 API 的经验将有助于完善 API 提案流程，并为将来扩大 API 贡献的规模提供便利。

今年晚些时候，移植工作将继续进行，为更多 Foundation API 提供高质量的 Swift 实现，例如 `URL`、`Bundle`、`FileManager`、`FileHandle`、`Process`、`SortDescriptor`、`SortComparator` 等。

## 贡献 {#contributions}

Foundation 欢迎社区的贡献。该项目使用 [Swift 论坛进行讨论](https://forums.swift.org/c/related-projects/foundation/99)，并使用 [GitHub Issues](https://github.com/swiftlang/swift-foundation/issues) 跟踪 bug、功能请求和其他工作。更多信息请参阅 [CONTRIBUTING](https://github.com/swiftlang/swift-foundation/blob/main/CONTRIBUTING.md) 文档，其中包括接受社区为 Foundation 贡献新 API 的流程。

我很高兴能开启 Foundation 开发的这一新篇章。
