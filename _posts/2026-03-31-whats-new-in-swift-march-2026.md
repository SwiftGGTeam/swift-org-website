---
layout: new-layouts/post
published: true
date: 2026-03-31 14:30:00
title: "Swift 新动态：2026 年 3 月刊"
author: [owen-voorhees, davelester]
category: "Digest"
---

欢迎阅读「Swift 新动态」，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、视频和讨论。

[Swift 6.3 已经发布](/blog/swift-6.3-released/)，它将 Swift 拓展到了新的领域，并改进了开发者的使用体验。这次发布的一大亮点是改进跨平台构建工具的工作。Owen Voorhees 分享了这项工作的最新进展：

> 你好！我是 Owen，Apple Core Build 团队的首席工程师。去年我们[分享了我们的目标](/blog/the-next-chapter-in-swift-build-technologies/)：将 Swift Build 引入 Swift Package Manager，以消除 Swift 生态系统中重复的构建技术，并在 Swift 支持的所有平台上提供一致的构建体验。
> 
> 自宣布以来，我们一直在公开开发，合入了数百个补丁，以改进 Swift Build 在 Linux 和 Windows 等多个平台上的支持，并将其深度集成到 Swift Package Manager 中。在 Swift 6.3 中，开发者可以[选择](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs/swiftbuildpreview/)启用这一集成，并在自己的包上进行试用。为了验证与之前构建系统的一致性，我们使用了 swiftpackageindex.com 上的包列表，用 Swift Build 测试了数千个开源包。
> 
> 最近，[Swift 的 main 分支已开始使用 Swift Build 作为默认构建系统](https://github.com/swiftlang/swift-package-manager/pull/9661)，这为 Swift Build 在未来的 Swift 版本中成为 Swift 开发者开箱即用的选项铺平了道路。
> 
> 在接下来的几个月里，我们将继续分享进展，并持续修复剩余的 bug，使该构建系统达到功能对等。我们鼓励你[试用一下](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs/swiftbuildpreview/)，并[提交你遇到的 bug](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs/swiftbuildpreview/#Reporting-issues)。我们对这些进展感到兴奋，并期待在所有平台和项目模型上构建未来的工具改进，让它们都能从这个构建系统中受益。

接下来是关于 Swift 的其他新闻：

## 值得一看的视频 {#videos-to-watch}
* 对用 Swift 进行系统编程感兴趣吗？在 SCaLE 上发表的演讲 [The -ization of Containerization](https://www.youtube.com/live/TRw0bsrtCjA?t=13975s) 介绍了 Containerization 项目以及他们采用 Swift 的经验。
* [Swift 社区聚会 #8](https://www.youtube.com/watch?v=wCdE8sPJwTo) 包含两场演讲：在 NVIDIA Jetson 上进行实时计算机视觉，以及用 Vapor 构建的生产级 AI 数据管道。
* Swift Academy 播客上[对 Matt Massicotte 的最新访谈](https://www.youtube.com/watch?v=cUu0M5ewpPM)深入探讨了 Swift 并发。

## 社区亮点 {#community-highlights}
* 如何在大版本发布之前逐步弃用 API？Point-Free 发表了博客文章 [Hard Deprecations and Soft Landings with SwiftPM Traits](https://www.pointfree.co/blog/posts/203-hard-deprecations-and-soft-landings-with-swiftpm-traits)，以一种巧妙的方法解决了一个常见的 API 弃用问题。
* Daniel Jilg 在 Swift 博客上分享了 [TelemetryDeck 的采用故事](/blog/building-privacy-first-analytics-with-swift/)，包括他们如何使用 Swift 和 Vapor 构建后端服务。
* 2026 年 3 月的 [Swift for Wasm 更新](https://forums.swift.org/t/swift-for-wasm-march-2026-updates/85725)已经发布，重点介绍了带有 BridgeJS 改进的 JavaScriptKit 新版本，以及 WasmKit 的持续工作。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是一些目前正在审查中或最近被接受、将进入未来 Swift 版本的提案。

**正在审查中：**
* [SE-0522](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0522-source-warning-control.md) 源码级别的编译器警告控制 - Swift 允许你使用编译器标志在模块级别配置警告行为，但这是一种要么全有要么全无的方式。该提案增加了细粒度的警告控制：一个 `@warn` 特性，让你可以在单个声明的作用域内覆盖特定诊断组的警告行为，支持将其升级为错误、降级为警告或完全抑制，而不影响模块的其余部分。

**最近被接受：**
* [SE-0509](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0509-swift-sboms-via-swiftpm.md) 为 Swift Package Manager 生成软件物料清单（SBOM）- SBOM 是一份项目中所有软件组件的标准化清单，在安全审计和法规合规中越来越多地被要求提供。该提案为 SwiftPM 添加了原生的 SBOM 生成功能，既可以通过 `swift build` 的 `--sbom-spec` 标志使用，也可以通过单独的 `swift package generate-sbom` 子命令使用，并支持 CycloneDX 和 SPDX 格式。
* [ST-0021](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0021-targeted-interoperability-swift-testing-and-xctest.md) Swift Testing 与 XCTest 之间的定向互操作 - 从 XCTest 迁移到 Swift Testing 时，在新的 Swift Testing 测试中调用现有的 XCTest 辅助函数是很常见的。目前，Swift Testing 测试中的 `XCTAssert` 失败会被静默忽略。该提案修复了这一问题：在 Swift Testing 中调用 XCTest API 时将按预期工作；而在 XCTest 中调用 Swift Testing API 时，如果 XCTest 已经提供了类似的功能，也将按预期工作。
* [SE-0515](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0515-noncopyable-reduce.md) 允许 `reduce` 产生不可复制的结果 - Swift 的 `reduce` 目前要求其初始值是可复制的，这使它无法与不可复制类型一起使用。该提案更新了 `reduce`，使其支持不可复制的初始值和结果，并将其改为消耗（consume）而不是借用（borrow）初始值，即使对于可复制类型也消除了一次不必要的复制。