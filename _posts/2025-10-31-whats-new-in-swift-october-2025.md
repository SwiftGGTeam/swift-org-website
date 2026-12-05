---
layout: new-layouts/post
published: true
date: 2025-10-31 16:15:00
title: "Swift 新动态：2025 年 10 月刊"
author: [heckj, davelester]
category: "Digest"
---

*编者按：这是全新系列“Swift 新动态”（What’s new in Swift）的第一期。这是一份定期摘要，介绍 Swift 项目和生态系统中的新鲜事，并汇集来自 Swift 世界各方的见解与观点。本期 10 月刊涵盖了 Server Side Swift 大会的精彩内容、重要的软件包发布以及最新的 Swift Evolution 提案。*

*感谢 Joe Heck 作为我们的首位特邀撰稿人，分享他的参会经历和见解。*

## 特邀撰稿人精选 {#guest-contributor-highlights}

> 10 月初，我参加了 [Server Side Swift 大会](https://www.serversideswift.info/)，这是我第二年参会。我很喜欢它专注于在 Apple 设备上以及 Apple 设备之外使用 Swift。这让这个大会与社区中谈论的其他大会有些不同。
> 
> Ben Cohen 的[主题演讲](https://www.youtube.com/watch?v=jz3hCRSPrdo)谈到了语言性能，以及 Swift 语言在不断进步和持续投入之间所做的平衡，让你能够追求极高的代码性能。我自己过去也开发过服务端和基础设施应用，因此非常看重这样的组合：既能享受用 Swift 开发的便捷和令人印象深刻的安全保证，又能把代码性能推到“飞起”的程度。
> 
> 除了底层代码性能之外，大会上还有一场很棒的演讲 [Server-Side Swift 中的可观测性](https://www.youtube.com/watch?v=HSxIFLsoODc)，讲述了如何在一个更大的系统中关注你的服务的性能。我一直是分布式追踪的拥趸，而 [swift-otel](https://github.com/swift-otel/swift-otel) 1.0 版本的发布，让服务端应用能够使用 [OpenTelemetry](https://opentelemetry.io/) 标准向系统可观测性工具提供日志、指标和追踪。[async-http-client](https://github.com/swift-server/async-http-client) 的 1.29.0 版本让这一过程变得更加简单。另外顺便提一下，新的 [Valkey Swift 客户端](https://github.com/valkey-io/valkey-swift/)现在也完整支持分布式追踪了。
> 
> &mdash; Joe Heck


Joe 的参会经历展现了我们在整个 Swift 生态系统中看到的一些令人兴奋的进展。下面让我们深入了解一下本月 Swift 社区发生的更多事情。


## 2025 年 10 月动态 {#october-2025-updates}

### 精选社区项目 {#featured-community-projects}

* [Swift SDK for Android](https://forums.swift.org/t/announcing-the-swift-sdk-for-android/82845) - Android 工作组[在博客中宣布](/blog/nightly-swift-sdk-for-android/)推出支持 Android 的 SDK 预览版，并在论坛中设立了[专门的 Android 平台分类](https://forums.swift.org/c/platform/android/115)。
* [VS Code 的 Swift 扩展](https://docs.swift.org/vscode/documentation/userdocs/) - VS Code 的 Swift 扩展非常适合用 Swift 开发服务端应用，它正在快速演进，[刚刚发布了 v2.12.0，带来了 swiftly 集成以及面向首次使用者的全新引导教程](https://forums.swift.org/t/vs-code-swift-extension-2-12-0-release-now-available/82947)。
* [Swift 构建与打包工作组](/build-and-packaging-workgroup/) - [生态系统指导小组](/ecosystem-steering-group/)下的一个新工作组，专注于用于构建和打包 Swift 代码的工具。
* [Swift Package Manager 文档](https://docs.swiftgg.team/latest/documentation/packagemanagerdocs/) - 包管理器的文档已经焕然一新，并已发布在 docs.swift.org 上，其中包括 API 参考。


### 演讲与分享 {#talks-and-presentations}
10 月初在伦敦举办的 Server-Side Swift 大会的演讲视频正在陆续上线。以下是两场让我印象深刻的演讲，我想分享给你，鼓励你去看看 [Server-Side Swift 演讲播放列表](https://youtu.be/eqeDPIK2Msc)。

* [为 Swift 服务端开发解锁生成式 AI](https://www.youtube.com/watch?v=eDkbXNleMnA) - Mona 演示了如何使用她参与创建的一个库，在她的服务端代码中使用大语言模型。
* [使用 Span 和并发构建网络库](https://youtu.be/bVCY2m8ytXM) - Joannis 讲述了 Swift 并发如何为高并发数据流的网络库提供支持，以及如何利用 Swift 6.2 中新的 Span 特性高效地访问网络缓冲区。


### Swift 软件包生态 {#the-swift-package-ecosystem}

* [Swift OTel](https://github.com/swift-otel/swift-otel) - 近期更新 1.0.1：一个 Open Telemetry 导出器，供服务将日志、指标和追踪发布到 OTel 收集器。
* [Swift Configuration](https://github.com/apple/swift-configuration) - 新发布 0.2.0：一个新的软件包，采用与 swift-log 和 swift-metrics 相同的模式来加载配置，支持包括 JSON、YAML 和环境变量在内的多种加载器。
* [Swift Profile Recorder](https://github.com/apple/swift-profile-recorder) - 新发布 0.3.8：一个进程内性能分析器，帮助你捕获代码把时间花在了哪些地方，以便优化其性能。
* [Swift Collections](https://github.com/apple/swift-collections/) - 近期更新 1.3：除其他更新外，此版本在所提供的集合中新增了 UniqueArray——一种高性能的集合类型，它充分利用了 Swift 在 Span、InlineArray 以及不可复制类型方面的性能进步。
* [swiftly](https://github.com/swiftlang/swiftly/releases/tag/1.1.0) - 近期更新 1.1.0：此版本加入了更深入的集成，便于使用 VS Code 进行 Swift 开发。


### Swift Evolution {#swift-evolution}

Swift 项目通过 [Swift Evolution 流程](https://github.com/swiftlang/swift-evolution/blob/main/process.md)为语言添加新特性。以下是目前正在讨论中或最近被接受、将在未来 Swift 版本中推出的部分提案。

**正在积极审查中**：

* [SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md) 控制函数定义在客户端中的可见性 - Swift 中的 [@inlinable 特性](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0193-cross-module-inlining-and-specialization.md)允许函数定义对调用方可见，从而实现特化和内联等优化。本提案引入了显式控制，用于决定一个函数是否生成可调用的符号，以及是否将其定义提供给优化使用。

**最近完成**：

* [SE-0495](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0495-cdecl.md) C 兼容的函数和枚举（**已接受**）- 本提案引入了 @c 特性，分别用于将 Swift 函数标记为可在 C 中调用、将 Swift 枚举标记为可在 C 中表示。它旨在将实验性的 @_cdecl 特性正式化并加以扩展。
* [SE-0496](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0496-inline-always.md) @inline(always) 特性（**已接受**）- Swift 编译器通过内联将函数体展开到调用方中来优化代码，但出于代码体积方面的考虑，它并不总是会内联函数。@inline(always) 特性允许开发者强制内联特定的函数。


### 分享你正在做的项目 {#share-what-youre-working-on}
如果你发布了想要展示的作品，请在 [Swift 论坛的社区展示区](https://forums.swift.org/c/community-showcase/66)创建一个帖子。也欢迎你[提名你觉得有意思的软件包](https://forums.swift.org/t/nominations-for-the-packages-community-showcase-on-swift-org/68168)，它们有机会被收录到 [Swift.org](/) 上的[软件包精选展示](/packages/showcase.html)中
